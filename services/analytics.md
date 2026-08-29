# Analytics Service — Detailed Design

> **Source of truth:** `test` @ `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница сверена с текущими models/service/repository/migrations и runtime wiring.


## Source layout

Основные source-of-truth файлы этого bounded context:

```text
Analytics_Service/
├── models/                 domain structures, enums, input/result DTO
├── src/core/service/       business/application logic
├── src/core/repository/    persistence queries and transactional operations
├── src/core/handler/       gRPC transport mapping (если выделен отдельной папкой)
├── src/cmd/server/         bootstrap, dependencies, workers/consumers
└── scheme/                 SQL/ClickHouse migrations
```

При расхождении старого README с реализацией приоритет имеют `models`, `src/core/service`, runtime wiring в `src/cmd/server` и `scheme`.

## 1. Responsibility

Analytics Service — **event-driven analytical read model**, не source of truth для operational writes.

```text
Transactional services
      |
      v
    Kafka
      |
      v
 Analytics
      |
      v
 ClickHouse
```

Он нужен, чтобы dashboards/reports не выполняли тяжёлые aggregation queries по production PostgreSQL databases каждого bounded context.

## 2. Why ClickHouse

Workload Analytics:
- append-heavy event ingestion;
- scans по time range;
- GROUP BY dimensions;
- ratios/averages/time series;
- large historical window.

Это columnar workload, поэтому ClickHouse подходит лучше OLTP PostgreSQL.

## 3. Data model

```entity-relationship-diagram
notation crows-feet
typeface clean
domain_events [icon: bar-chart-3, color: blue] {
  topic LowCardinality_String
  event_id String
  event_type LowCardinality_String
  entity_id String
  ticket_id String
  department_id String
  category_id String
  brigade_id String
  user_id String
  priority LowCardinality_String
  status LowCardinality_String
  latitude Nullable_Float64
  longitude Nullable_Float64
  payload String
  occurred_at DateTime64
  ingested_at DateTime64
  version UInt64
}
```


### `analytics.domain_events`

Унифицированный event fact table в ClickHouse.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `topic` | `LowCardinality(String)` | NOT NULL by ClickHouse semantics | Source domain stream; LowCardinality экономит память на повторяющихся строках. |
| `event_id` | `String` | ORDER BY part | Стабильный ID event. |
| `event_type` | `LowCardinality(String)` |  | Тип event для фильтрации/агрегации. |
| `entity_id` | `String` |  | Общий affected entity ID. |
| `ticket_id` | `String` |  | Denormalized ticket dimension. |
| `department_id` | `String` |  | Department dimension. |
| `category_id` | `String` |  | Category dimension. |
| `brigade_id` | `String` |  | Brigade dimension. |
| `user_id` | `String` |  | User dimension. |
| `priority` | `LowCardinality(String)` |  | Ticket priority/event dimension. |
| `status` | `LowCardinality(String)` |  | Lifecycle status/event dimension. |
| `latitude` | `Nullable(Float64)` | NULL | Optional geo dimension. |
| `longitude` | `Nullable(Float64)` | NULL |  |
| `payload` | `String` |  | Raw/normalized JSON payload for dimensions not promoted to columns. |
| `occurred_at` | `DateTime64(3,'UTC')` | partition key month | Source event time. |
| `ingested_at` | `DateTime64(3,'UTC')` | default now64(3) | Analytics ingestion time. |
| `version` | `UInt64` |  | ReplacingMergeTree version used for replacement/dedup semantics. |

**Индексы и query patterns**

- `ENGINE = ReplacingMergeTree(version)` — newer version can replace same sorting-key event.
- `PARTITION BY toYYYYMM(occurred_at)` — time partition pruning.
- `ORDER BY (topic,event_id)` — event identity locality.
- `TTL occurred_at + INTERVAL 5 YEAR DELETE` — built-in retention.


## 4. Denormalized dimensions

Поля `ticket_id/department_id/category_id/brigade_id/...` сознательно materialized в fact table.

Если бы Analytics на каждый dashboard делал:
```text
ClickHouse event
 -> gRPC Ticket
 -> gRPC Department
 -> gRPC Brigade
```
то analytical read model потерял бы смысл.

Event consumer поэтому извлекает commonly queried dimensions при ingest.

## 5. Service methods

| Метод | Что считает |
| --- | --- |
| `Consume` | Преобразует Kafka event в ClickHouse fact row. |
| `Overview` | Created/completed/canceled/active tickets, completion rate, avg response/resolution. |
| `SLA` | Warnings/breaches/completed и breach rate. |
| `Breakdown` | Grouped count/percent по выбранному dimension. |
| `Daily` | Daily created/completed/canceled/SLA breach series. |
| `AssetSummary` | Asset created/incidents/repeated/repairs/inspections/critical + breakdowns. |


## 6. Ingestion and query flow

```sequence-diagram
typeface clean
autoNumber on
Kafka [icon: kafka] --> Analytics [icon: bar-chart-3]: domain event
Analytics > Analytics: normalize dimensions from payload
Analytics > ClickHouse [icon: clickhouse]: INSERT domain_events(version)
ClickHouse > Analytics: accepted
Admin [icon: user] > Gateway [icon: gateway]: analytics query
Gateway > Analytics: Overview/SLA/Breakdown/Daily
Analytics > ClickHouse: aggregate SQL with filters
ClickHouse > Analytics: aggregate rows
Analytics > Gateway: read model
```


## 7. Replaying events

README прямо указывает, что analytical model можно перестроить через новый Kafka consumer group.

Это важное свойство:
- ClickHouse — derived state;
- source events находятся в Kafka в пределах retention;
- новая версия projection может replay history.

Для полного rebuild beyond Kafka retention понадобится durable archive/raw events policy.

## 8. ReplacingMergeTree semantics

Sorting key:
```text
(topic,event_id)
```

Version:
```text
UInt64
```

`ReplacingMergeTree(version)` позволяет newer representation одного event вытеснить old при background merge.

Но это **eventual physical deduplication**. Query, требующий немедленно collapse duplicates, должен учитывать ClickHouse semantics (`FINAL` или aggregation strategy), иначе кратковременно могут существовать multiple versions до merge.

## 9. Query filters

`models.Filter`:
- `From/To`;
- `DepartmentID`;
- `CategoryID`;
- `Priority`.

Это соответствует promoted dimensions table и позволяет partition/time + dimension pruning.

## 10. Asset analytics

Asset events также проецируются в generic domain table. `AssetSummary` строит:
- created;
- incidents;
- repeated failures;
- repairs;
- inspections;
- critical count;
- by type/district breakdown.

То есть Analytics не ограничен Ticket domain.

## 11. Current HA status

Current Kubernetes base содержит single ClickHouse workload.

README рекомендует для production-grade HA при подтверждённой нагрузке:
- ClickHouse Keeper;
- replicated local tables;
- Distributed tables;
- минимум 2 shards × 2 replicas.

Это **recommended target**, а не текущая implemented topology.

## 12. Failure modes

**ClickHouse down**  
Kafka consumer lag растёт; transactional services продолжают работать.

**Consumer bug / bad projection**  
Создать new consumer group + rebuild fixed read model.

**Duplicate/reordered events**  
Version + event identity должны нормализовать representation; business aggregate reconstruction требует event-specific ordering logic.

**Analytics unavailable**  
Operational Ticket/Dispatch path не должен зависеть от него. Report generation временно не работает, но core workflow продолжает работать.

## 13. Related

- [Report Service](report.md)
- [Asset Service](asset.md)
- [SLA Service](sla.md)
- [Kafka Architecture](../architecture/kafka-event-architecture.md)
- [Observability](../observability/README.md)


---

## Diagram source files

Эти же диаграммы сохранены отдельно в `.eraserdiagram`, чтобы их можно было редактировать как diagram-as-code:

- [`analytics-erd.eraserdiagram`](../diagrams/analytics-erd.eraserdiagram)
- [`analytics-sequence.eraserdiagram`](../diagrams/analytics-sequence.eraserdiagram)

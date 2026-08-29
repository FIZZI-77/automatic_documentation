# Analytics Service — Подробное устройство

> **Источник истины:** `test` @ `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница сверена с текущими моделями, сервисной логикой, репозиториями данных, миграциями и фактической конфигурацией зависимостей при запуске.


## Структура исходного кода

Основные файлы, определяющие реализацию этого доменного контекста:

```text
Analytics_Service/
├── models/                 доменные структуры, enum и входные/выходные DTO
├── src/core/service/       бизнес- и прикладная логика
├── src/core/repository/    запросы к хранилищу и транзакционные операции
├── src/core/handler/       преобразование gRPC-транспорта (если выделен отдельной папкой)
├── src/cmd/server/         инициализация, зависимости, фоновые обработчики/потребители
└── scheme/                 SQL/ClickHouse migrations
```

Если старый README расходится с реализацией, приоритет имеют `models`, `src/core/service`, фактическое подключение зависимостей при запуске в `src/cmd/server` и `scheme`.

## 1. Назначение и зона ответственности

Analytics Service — **событийный Аналитическая модель для чтения**, не Источник истины для operational writes.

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

Он нужен, чтобы dashboards/reports не выполняли тяжёлые aggregation queries по production PostgreSQL databases каждого доменный контекст.

## 2. Зачем используется ClickHouse

Workload Analytics:
- append-heavy event ingestion;
- scans по time range;
- GROUP BY dimensions;
- ratios/averages/time series;
- large historical window.

Это columnar workload, поэтому ClickHouse подходит лучше OLTP PostgreSQL.

## 3. Модель данных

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
| `status` | `LowCardinality(String)` |  | жизненный цикл status/event dimension. |
| `latitude` | `Nullable(Float64)` | NULL | Optional geo dimension. |
| `longitude` | `Nullable(Float64)` | NULL |  |
| `payload` | `String` |  | Raw/normalized JSON payload for dimensions not promoted to columns. |
| `occurred_at` | `DateTime64(3,'UTC')` | partition key month | Source event time. |
| `ingested_at` | `DateTime64(3,'UTC')` | default now64(3) | Analytics ingestion time. |
| `version` | `UInt64` |  | ReplacingMergeTree version used for replacement/dedup semantics. |

**Индексы и типовые запросы**

- `ENGINE = ReplacingMergeTree(version)` — newer version can replace same sorting-key event.
- `PARTITION BY toYYYYMM(occurred_at)` — time partition pruning.
- `ORDER BY (topic,event_id)` — event identity locality.
- `TTL occurred_at + INTERVAL 5 YEAR DELETE` — built-in retention.


## 4. Денормализованные измерения

Поля `ticket_id/department_id/category_id/brigade_id/...` сознательно materialized в fact table.

Если бы Analytics на каждый dashboard делал:
```text
ClickHouse event
 -> gRPC Ticket
 -> gRPC Department
 -> gRPC Brigade
```
то Аналитическая модель для чтения потерял бы смысл.

Event потребитель поэтому извлекает commonly queried dimensions при ingest.

## 5. Методы сервиса

| Метод | Что считает |
| --- | --- |
| `Consume` | Преобразует событие Kafka в ClickHouse fact row. |
| `Overview` | Created/completed/canceled/active tickets, completion rate, avg response/resolution. |
| `SLA` | Warnings/breaches/completed и breach rate. |
| `Breakdown` | Grouped count/percent по выбранному dimension. |
| `Daily` | Daily created/completed/canceled/SLA breach series. |
| `AssetSummary` | Asset created/incidents/repeated/repairs/inspections/critical + breakdowns. |


## 6. Поток загрузки и запросов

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


## 7. Повторное проигрывание событий

README прямо указывает, что analytical model можно перестроить через новый Потребитель Kafka group.

Это важное свойство:
- ClickHouse — derived state;
- source events находятся в Kafka в пределах retention;
- новая версия проекция может replay history.

Для полного rebuild beyond Kafka retention понадобится durable archive/raw events policy.

## 8. Семантика ReplacingMergeTree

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

## 9. Фильтры запросов

`models.Filter`:
- `From/To`;
- `DepartmentID`;
- `CategoryID`;
- `Priority`.

Это соответствует promoted dimensions table и позволяет partition/time + dimension pruning.

## 10. Аналитика Asset

Asset events также проецируются в generic domain table. `AssetSummary` строит:
- created;
- incidents;
- repeated failures;
- repairs;
- inspections;
- critical count;
- by type/district breakdown.

То есть Analytics не ограничен Ticket domain.

## 11. Текущее состояние HA

Current Kubernetes base содержит single ClickHouse workload.

README рекомендует для production-grade HA при подтверждённой нагрузке:
- ClickHouse Keeper;
- replicated local tables;
- Distributed tables;
- минимум 2 shards × 2 replicas.

Это **recommended target**, а не текущая implemented topology.

## Полная бизнес-логика и инварианты

Analytics Service строит производную модель чтения в ClickHouse. Она оптимизирована для агрегатов и отчётов, но не является transactional source of truth.

### Ingestion

`Consume` получает Kafka event и сохраняет нормализованную аналитическую строку через writer port. ClickHouse использует `ReplacingMergeTree(version)`, поэтому повторные версии одного logical event могут схлопываться при merge.

### Денормализация

В read model копируются Department, category, priority, status, timestamps, SLA и Asset dimensions. Это сознательная денормализация: аналитический запрос не должен выполнять distributed joins по operational PostgreSQL разных сервисов.

### Методы чтения

- `Overview` — объём и жизненный цикл Ticket;
- `SLA` — response/resolution и breach summary;
- `Breakdown` — группировка по измерению;
- `Daily` — временной ряд;
- `AssetSummary` — агрегаты инфраструктурных объектов и risk.

Service methods read-only и логируют duration/ошибки.

```sequence-diagram
typeface clean
autoNumber on
DomainServices [icon: server] > Kafka [icon: kafka]: events
Kafka > Analytics [icon: chart]: Consume
Analytics > ClickHouse [icon: database]: analytical projection
Report [icon: file-text] > Analytics: aggregate query
Analytics > ClickHouse: GROUP BY / time series
Analytics > Report: dataset
```

### Replay

Новый Kafka consumer group может прочитать event history заново и перестроить ClickHouse. Поэтому consumer logic должна переносить duplicates и быть детерминированной относительно event content.

### Eventual consistency

Допустима задержка между source service и ClickHouse. Поэтому Analytics нельзя использовать для write-critical решения вроде «можно ли сейчас назначить Brigade» — такие проверки идут к владельцу домена.

### Ключевые инварианты

- Analytics не пишет в operational databases;
- задержка read model допустима;
- duplicate/replay не должен логически удваивать метрики;
- отсутствие Analytics не блокирует Ticket/Profile/Asset writes;
- Report читает dataset, но не превращает Analytics в источник бизнес-состояния;
- текущий ClickHouse deployment не считается HA без отдельной replicated topology.

## 12. Сценарии отказов

**ClickHouse down**  
Потребитель Kafka lag растёт; transactional services продолжают работать.

**потребитель bug / bad проекция**  
Создать new потребитель group + rebuild fixed модель для чтения.

**Duplicate/reordered events**  
Version + event identity должны нормализовать representation; business aggregate reconstruction требует event-specific ordering logic.

**Analytics unavailable**  
Operational Ticket/Dispatch path не должен зависеть от него. Report generation временно не работает, но core workflow продолжает работать.

## 13. Связанные разделы

- [Report Service](report.md)
- [Asset Service](asset.md)
- [SLA Service](sla.md)
- [Архитектура Kafka](../architecture/kafka-event-architecture.md)
- [Observability](../observability/README.md)


---

## Исходники диаграмм

Эти же диаграммы сохранены отдельно в `.eraserdiagram`, чтобы их можно было редактировать как diagram-as-code:

- [`analytics-erd.eraserdiagram`](../diagrams/analytics-erd.eraserdiagram)
- [`analytics-sequence.eraserdiagram`](../diagrams/analytics-sequence.eraserdiagram)

## Дополнительная схема бизнес-логики

- [`analytics-business-logic.eraserdiagram`](../diagrams/analytics-business-logic.eraserdiagram) — основная схема бизнес-процесса.

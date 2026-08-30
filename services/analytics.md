# Analytics Service — подробная документация

> **Источник истины:** `automatic_system`, ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница построена по текущим models, service/repository, handlers, workers/consumers и migrations.

## 1. Назначение сервиса

Analytics Service — **событийная аналитическая модель для чтения**, не источник истины для операционных записей.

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

Он нужен, чтобы панели мониторинга и отчёты не выполняли тяжёлые агрегационные запросы по production-базы PostgreSQL каждого доменного контекста.

## 2. Границы ответственности

**Владеет:** ClickHouse `domain_events` и аналитическими query semantics.

**Не владеет:** операционное состояние Ticket/SLA/Asset; допускает задержку.

## 3. Внутреннее устройство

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

```text
Handler / transport adapter
        ↓
Service / business rules
        ↓
Repository / ports
        ↓
DB / external systems
```

Handler отвечает за транспортные данные и actor metadata, Service — за бизнес-правила и orchestration, Repository — за атомарные операции хранилища.

## 4. Доменные сущности

Доменные структуры и DTO определены в `models/`; persistence-представление подробно разобрано в разделе 5.

## 5. База данных

[Диаграмма вынесена в отдельный `.eraserdiagram`; см. разделы 18–19.]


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

### Почему модель сделана именно так

Широкая columnar fact table намеренно денормализована, чтобы агрегировать без gRPC joins к operational БД.

Логические UUID другого сервиса не превращаются в cross-service FK: такая целостность проверяется доменным вызовом, событием или reconciliation.

## 6. Машины состояний

Отдельная бизнес-машина состояний отсутствует. ReplacingMergeTree хранит версии `(topic,event_id)` и схлопывает их при merge; запросы используют `FINAL`.

### Связанные flow-схемы

- [`analytics-business-logic.eraserdiagram`](../diagrams/analytics-business-logic.eraserdiagram)

## 7. Полная бизнес-логика

### 7.1. Все операции текущего Service layer

| Операция | Назначение | Проверки | Изменения / эффекты |
|---|---|---|---|
| `Consume` | Нормализация Kafka event | event identity/payload | INSERT ClickHouse; offset after success |
| `Overview` | метрики жизненного цикла Ticket | события Ticket + фильтры | счётчики, доли и средние времена |
| `SLA` | метрики событий SLA | события SLA | warning/breach/completed и доля нарушений |
| `Breakdown` | Распределение по измерению | только `ticket.created` | количество и процент |
| `Daily` | Дневной ряд событий | occurred_at | created/completed/canceled/breaches |
| `AssetSummary` | Asset event aggregates | события Asset | созданные объекты, инциденты, повторы, ремонты, осмотры и CRITICAL |

### 7.2. Что именно анализируется

Consumer подписан на настроенные доменные topics: auth, tickets, departments, brigades, profiles, locations, routing, dispatch, sla, notifications, reports, assets. Но готовые специализированные аналитические запросы текущего кода реализованы только для **Ticket, SLA и Asset**. Остальные события пока лишь сохраняются в `domain_events`.

### 7.3. `Consume`: как событие превращается в аналитический факт

1. `event_id` берётся из header или payload; резервное значение — `<topic>:<partition>:<offset>`.
2. `event_type` берётся из header или payload; резервное значение — `unknown`.
3. Payload сериализуется в JSON.
4. В отдельные колонки материализуются `ticket_id`, `department_id`, `category_id`, `brigade_id`, `user_id`, `priority`, `status`, `latitude`, `longitude`.
5. `entity_id` выбирается из `entity_id`, `aggregate_id`, `ticket_id`, `department_id`, `brigade_id`, `id`.
6. `priority/status` -> uppercase.
7. Время события: `payload.occurred_at`, иначе временная метка Kafka message. Entity `created_at/updated_at` не используются как время последующего event.
8. `version = occurred_at.UnixNano()`.
9. INSERT в `ReplacingMergeTree(version)`.
10. Kafka offset commit-ится после успешного Store.

### 7.4. `Overview`: аналитика жизненного цикла Ticket

Источник: `tickets.events.v1`. Сначала события группируются по `ticket_id`:

```text
created_at   = первое ticket.created
response_at  = первое ticket.assigned либо status_changed со status ASSIGNED/IN_PROGRESS
completed_at = первое ticket.completed
current_status = status самого позднего события (argMax)
```

Метрики:

```text
Created   = Ticket с ticket.created
Completed = Ticket с ticket.completed
Canceled  = current_status == CANCELED
Active    = current_status NOT IN (DONE, CANCELED)
CompletionRate = Completed / все сгруппированные Ticket * 100
AvgResponseSeconds = AVG(response_at - created_at), если response_at > created_at
AvgResolutionSeconds = AVG(completed_at - created_at), если completed_at > created_at
```

То есть response — время **до первого назначения/начала**, resolution — время **до завершения**.

### 7.5. `SLA`: что считается

Источник: `sla.events.v1`.

```text
ResponseWarnings   = count(event_type LIKE '%RESPONSE_WARNING%')
ResponseBreaches   = count(event_type LIKE '%RESPONSE_BREACHED%')
ResolutionWarnings = count(event_type LIKE '%RESOLUTION_WARNING%')
ResolutionBreaches = count(event_type LIKE '%RESOLUTION_BREACHED%')
Completed          = count(event_type LIKE '%COMPLETED%')
```

Текущий `BreachRate`:

```text
(ResponseBreaches + ResolutionBreaches) / количество всех SLA events * 100
```

Это **не** процент Ticket с нарушением SLA; это доля breach-events среди всех SLA events.

### 7.6. `Breakdown`

Dimensions: `DEPARTMENT`, `CATEGORY`, `PRIORITY`, `STATUS`. Но источник содержит только `ticket.created`:

```text
Count   = количество ticket.created с данным значением
Percent = Count / total ticket.created * 100
```

Поэтому `STATUS` сейчас означает status в момент создания, а не текущий статус. Для текущий статус нужен `argMax(status,occurred_at) GROUP BY ticket_id`.

### 7.7. `Daily`

Группировка по `toStartOfDay(occurred_at)`:
- Created = `ticket.created`;
- Completed = `ticket.completed`;
- Canceled = `ticket.canceled`;
- SLABreaches = `sla.*BREACHED*`.

Это объём событий за день, не когортный анализ.

### 7.8. `AssetSummary`

Источник `assets.events.v1`:

```text
Created     = asset.CREATED
Incidents   = asset.INCIDENT_RECORDED
Repeated    = INCIDENT_RECORDED + payload.data.Repeated=true
Repairs     = asset.REPAIR_COMPLETED
Inspections = asset.INSPECTION_RECORDED
Critical    = asset.RISK_UPDATED + payload.data.Level=CRITICAL
```

`Critical` — **число событий** CRITICAL risk update, а не число объектов, которые сейчас CRITICAL. ByType/ByDistrict считают incidents/repeated/repairs/critical и сортируют по incidents DESC.

### 7.9. Фильтры и важная семантика периода

Общий фильтр: From/To, DepartmentID, CategoryID, Priority; Asset добавляет asset_type/district.

Фильтр времени применяется к `occurred_at` **до** реконструкции lifecycle Ticket. Если Ticket создан до `From`, но completed внутри периода, `created_at` может выпасть из CTE и time metrics исказятся. Для зрелой аналитики нужно разделять cohorts: «созданы в периоде», «завершены в периоде», «backlog на дату».

## 8. Авторизация

Все analytics gRPC queries требуют admin или dispatcher. Consume — внутренний Kafka consumer.

Gateway-auth не заменяет доменные проверки: владелецship, Department/Brigade область доступа и текущее состояние проверяются там, где сервис владеет моделью.

## 9. Транзакционные границы

INSERT в ClickHouse независим от транзакции сервиса-источника; Kafka offset commit только после успешного Store.

ACID заканчивается на локальном хранилище сервиса. gRPC/Kafka/S3/SMTP вызовы не являются частью PostgreSQL transaction.

## 10. Конкурентный доступ

Стабильные `event_id` + `version` + ReplacingMergeTree позволяют повторное проигрывание и дубликаты; немедленное физическое удаление дубликатов без FINAL не гарантируется.

## 11. Идемпотентность

Стабильные identity/version события для повторного проигрывания; queries use FINAL.

## 12. Kafka

**Получает:** auth, tickets, departments, brigades, profiles, locations, routing, dispatch, sla, notifications, reports, assets topics.

Бизнес-события не публикует.

## 13. Фоновые обработчики

Отдельный Kafka consumer worker на каждый topic из `KAFKA_TOPICS`.

## 14. Внешние зависимости

ClickHouse; Kafka; Gateway/Report как gRPC readers.

## 15. Работа при отказах

**ClickHouse down**  
Потребитель Kafka задержку растёт; transactional services продолжают работать.

**потребитель bug / bad проекция**  
Создать new потребитель group + rebuild fixed модель для чтения.

**Duplicate/reordered events**  
Version + event identity должны нормализовать representation; business aggregate reconstruction требует event-specific ordering logic.

**Analytics unavailable**  
Operational Ticket/Dispatch path не должен зависеть от него. Report generation временно не работает, но core workflow продолжает работать.

## 16. Инварианты

- только чтение к operational DB;
- задержку допустим;
- replay не удваивает logical metrics;
- semantics event/текущий-state/cohort должны различаться.

## 17. Особые случаи

`occurred_at` payload имеет приоритет над Kafka timestamp. `created_at/updated_at` сущности не считаются временем последующего event. Asset Critical — число CRITICAL update events, не текущее состояние реестра.

## 18. Sequence diagrams

Eraser DSL не встраивается в Markdown fenced-code, потому что Git Sync показывает такой блок как обычный код. Используются отдельные `.eraserdiagram`:

- [`analytics-business-logic.eraserdiagram`](../diagrams/analytics-business-logic.eraserdiagram)
- [`analytics-sequence.eraserdiagram`](../diagrams/analytics-sequence.eraserdiagram)

## 19. ERD

- [`analytics-erd.eraserdiagram`](../diagrams/analytics-erd.eraserdiagram) — редактируемая ERD.

Полный список таблиц, полей, ограничений и индексов остаётся в разделе 5.

## 20. Известные ограничения реализации

- Готовые metrics только Ticket/SLA/Asset.
- Breakdown STATUS = status на ticket.created, не текущий статус.
- BreachRate = breach events / all SLA events.
- Time filter до lifecycle reconstruction искажает cross-period cohorts.
- SLA dimension filters зависят от event payload.
- ClickHouse сейчас single-node.

---

[К индексу сервисов](README.md) · [Индекс бизнес-логики](../reference/business-logic-index.md) · [Владение данными](../reference/data-владелецship.md)

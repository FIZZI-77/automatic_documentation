# Analytics Service — подробная документация

> **Источник истины:** `automatic_system`, ветка `test`, фиксация `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница построена по текущим модели, сервис/репозиторий данных, обработчики, фоновые обработчики/потребители событий и миграции.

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

Он нужен, чтобы панели мониторинга и отчёты не выполняли тяжёлые агрегационные запросы по продакшен-базы PostgreSQL каждого доменного контекста.

## 2. Границы ответственности

**Владеет:** ClickHouse `domain_events` и аналитическими семантика запросов.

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

обработчик отвечает за транспортные данные и метаданные инициатора, сервис — за бизнес-правила и оркестрация, репозиторий данных — за атомарные операции хранилища.

## 4. Доменные сущности

Доменные структуры и DTO определены в `models/`; представление данных в хранилище подробно разобрано в разделе 5.

## 5. База данных

[Диаграмма вынесена в отдельный `.eraserdiagram`; см. разделы 18–19.]


### `analytics.domain_events`

Унифицированный событие fact таблица в ClickHouse.

| Поле | Тип | Ограничения / по умолчанию | Зачем нужно |
| --- | --- | --- | --- |
| `topic` | `LowCardinality(String)` | обязательное значение по правилам ClickHouse | поток событий исходного домена; LowCardinality экономит память на повторяющихся строках. |
| `event_id` | `String` | порядок BY part | Стабильный ID событие. |
| `event_type` | `LowCardinality(String)` |  | Тип событие для фильтрации/агрегации. |
| `entity_id` | `String` |  | Общий ID затронутой сущности. |
| `ticket_id` | `String` |  | Денормализованное измерение Ticket. |
| `department_id` | `String` |  | Измерение Department. |
| `category_id` | `String` |  | Измерение категории. |
| `brigade_id` | `String` |  | Измерение Brigade. |
| `user_id` | `String` |  | Измерение пользователя. |
| `priority` | `LowCardinality(String)` |  | Измерение приоритета Ticket или события. |
| `status` | `LowCardinality(String)` |  | Измерение статуса жизненного цикла или события. |
| `latitude` | `Nullable(Float64)` | NULL | Необязательное географическое измерение. |
| `longitude` | `Nullable(Float64)` | NULL |  |
| `payload` | `String` |  | Исходная или нормализованная полезная нагрузка JSON для данных, не вынесенных в отдельные колонки. |
| `occurred_at` | `DateTime64(3,'UTC')` | партиция ключ месяц | источник время события. |
| `ingested_at` | `DateTime64(3,'UTC')` | по умолчанию now64(3) | аналитика ingestion время. |
| `version` | `UInt64` |  | Версия ReplacingMergeTree, используемая для замены повторно полученных записей. |

**Индексы и типовые запросы**

- `ENGINE = ReplacingMergeTree(version)` — более новая версия может заменить запись события с тем же ключом сортировки.
- `PARTITION BY toYYYYMM(occurred_at)` — время партиция pruning.
- `ORDER BY (topic,event_id)` — идентификатор события locality.
- `TTL occurred_at + INTERVAL 5 YEAR DELETE` — built-in хранение.

### Почему модель сделана именно так

Широкая колоночный fact таблица намеренно денормализована, чтобы агрегировать без gRPC joins к операционный БД.

Логические UUID другого сервиса не превращаются в межсервисный внешний ключ: такая целостность проверяется доменным вызовом, событием или сверка и восстановление согласованности.

## 6. Машины состояний

Отдельная бизнес-машина состояний отсутствует. ReplacingMergeTree хранит версии `(topic,event_id)` и схлопывает их при merge; запросы используют `FINAL`.

### Связанные процесс-схемы

- [`analytics-business-logic.eraserdiagram`](../diagrams/analytics-business-logic.eraserdiagram)

## 7. Полная бизнес-логика

### 7.1. Все операции текущего сервис слой

| Операция | Назначение | Проверки | Изменения / эффекты |
|---|---|---|---|
| `Consume` | Нормализация Kafka событие | идентификатор события/полезная нагрузка | INSERT ClickHouse; offset after успешность |
| `Overview` | метрики жизненного цикла Ticket | события Ticket + фильтры | счётчики, доли и средние времена |
| `SLA` | метрики событий SLA | события SLA | предупреждение/нарушение/завершённый и доля нарушений |
| `Breakdown` | Распределение по измерению | только `ticket.created` | количество и процент |
| `Daily` | Дневной ряд событий | occurred_at | created/завершённый/отменённый/нарушения |
| `AssetSummary` | Asset событие aggregates | события Asset | созданные объекты, инциденты, повторы, ремонты, осмотры и критический |

### 7.2. Что именно анализируется

потребитель событий подписан на настроенные доменные topics: auth, tickets, departments, brigades, profiles, locations, routing, dispatch, sla, notifications, reports, assets. Но готовые специализированные аналитические запросы текущего кода реализованы только для **Ticket, SLA и Asset**. Остальные события пока лишь сохраняются в `domain_events`.

### 7.3. `Consume`: как событие превращается в аналитический факт

1. `event_id` берётся из header или полезная нагрузка; резервное значение — `<topic>:<partition>:<offset>`.
2. `event_type` берётся из header или полезная нагрузка; резервное значение — `unknown`.
3. полезная нагрузка сериализуется в JSON.
4. В отдельные колонки материализуются `ticket_id`, `department_id`, `category_id`, `brigade_id`, `user_id`, `priority`, `status`, `latitude`, `longitude`.
5. `entity_id` выбирается из `entity_id`, `aggregate_id`, `ticket_id`, `department_id`, `brigade_id`, `id`.
6. `priority/status` -> uppercase.
7. Время события: `payload.occurred_at`, иначе временная метка Kafka message. Entity `created_at/updated_at` не используются как время последующего событие.
8. `version = occurred_at.UnixNano()`.
9. INSERT в `ReplacingMergeTree(version)`.
10. фиксация смещения Kafka-ится после успешного Store.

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

То есть ответ — время **до первого назначения/начала**, resolution — время **до завершения**.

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

Это **не** процент Ticket с нарушением SLA; это доля нарушение-события среди всех SLA события.

### 7.6. `Breakdown`

Dimensions: `DEPARTMENT`, `CATEGORY`, `PRIORITY`, `STATUS`. Но источник содержит только `ticket.created`:

```text
Count   = количество ticket.created с данным значением
Percent = Count / total ticket.created * 100
```

Поэтому `STATUS` сейчас означает статус в момент создания, а не текущий статус. Для текущий статус нужен `argMax(status,occurred_at) GROUP BY ticket_id`.

### 7.7. `Daily`

Группировка по `toStartOfDay(occurred_at)`:
- Created = `ticket.created`;
- завершённый = `ticket.completed`;
- отменённый = `ticket.canceled`;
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

`Critical` — **число событий** критический обновление риска, а не число объектов, которые сейчас критический. ByType/ByDistrict считают инциденты/repeated/ремонты/критический и сортируют по инциденты DESC.

### 7.9. Фильтры и важная семантика периода

Общие фильтры: `From`, `To`, `DepartmentID`, `CategoryID`, `Priority`; для Asset дополнительно используются `asset_type` и `district`.

Фильтр времени применяется к `occurred_at` **до** реконструкции жизненный цикл Ticket. Если Ticket создан до `From`, но завершённый внутри периода, `created_at` может выпасть из CTE и время метрики исказятся. Для зрелой аналитики нужно разделять cohorts: «созданы в периоде», «завершены в периоде», «накопившаяся очередь на дату».

## 8. Авторизация

Все аналитика gRPC запросы требуют администратор или диспетчер. Consume — внутренний Kafka потребитель событий.

Gateway-auth не заменяет доменные проверки: владение, Department/Brigade область доступа и текущее состояние проверяются там, где сервис владеет моделью.

## 9. Транзакционные границы

INSERT в ClickHouse независим от транзакции сервиса-источника; фиксация смещения Kafka только после успешного Store.

ACID заканчивается на локальном хранилище сервиса. gRPC/Kafka/S3/SMTP вызовы не являются частью PostgreSQL транзакция.

## 10. Конкурентный доступ

Стабильные `event_id` + `version` + ReplacingMergeTree позволяют повторное проигрывание и дубликаты; немедленное физическое удаление дубликатов без FINAL не гарантируется.

## 11. Идемпотентность

Стабильные идентификация/version события для повторного проигрывания; запросы use FINAL.

## 12. Kafka

**Получает:** auth, tickets, departments, brigades, profiles, locations, routing, dispatch, sla, notifications, reports, assets topics.

Бизнес-события не публикует.

## 13. Фоновые обработчики

Отдельный Kafka потребитель событий фоновый обработчик на каждый topic из `KAFKA_TOPICS`.

## 14. Внешние зависимости

ClickHouse; Kafka; Gateway/Report как gRPC readers.

## 15. Работа при отказах

**ClickHouse down**  
Потребитель Kafka задержку растёт; транзакционный сервисы продолжают работать.

**потребитель bug / bad проекция**  
Создать новую группу потребителей и заново построить исправленную модель для чтения.

**повторный/reordered события**  
Version + идентификатор события должны нормализовать representation; business агрегат reconstruction требует событие-specific ordering логика.

**аналитика недоступен**  
операционный Ticket/Dispatch path не должен зависеть от него. Report формирование временно не работает, но core процесс продолжает работать.

## 16. Инварианты

- только чтение к операционный DB;
- задержку допустим;
- повторное воспроизведение не удваивает логический метрики;
- семантика событие/текущий-состояние/cohort должны различаться.

## 17. Особые случаи

`occurred_at` полезная нагрузка имеет приоритет над Kafka временная метка. `created_at/updated_at` сущности не считаются временем последующего событие. Asset критический — число критический обновление события, не текущее состояние реестра.

## 18. Диаграммы последовательностей

Eraser DSL не встраивается в Markdown блок кода, потому что Git синхронный показывает такой блок как обычный код. Используются отдельные `.eraserdiagram`:

- [`analytics-business-logic.eraserdiagram`](../diagrams/analytics-business-logic.eraserdiagram)
- [`analytics-sequence.eraserdiagram`](../diagrams/analytics-sequence.eraserdiagram)

## 19. ERD

- [`analytics-erd.eraserdiagram`](../diagrams/analytics-erd.eraserdiagram) — редактируемая ERD.

Полный список таблиц, полей, ограничений и индексов остаётся в разделе 5.

## 20. Известные ограничения реализации

- Готовые метрики только Ticket/SLA/Asset.
- разбивка статус = статус на ticket.created, не текущий статус.
- BreachRate = нарушение события / all SLA события.
- время фильтр до жизненный цикл reconstruction искажает cross-period cohorts.
- SLA dimension фильтры зависят от полезная нагрузка события.
- ClickHouse сейчас single-node.

---

[К индексу сервисов](README.md) · [Индекс бизнес-логики](../reference/business-logic-index.md) · [Владение данными](../reference/data-ownership.md)

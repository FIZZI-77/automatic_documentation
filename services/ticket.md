# Ticket Service — Подробное устройство

> **Источник истины:** `test` @ `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница сверена с текущими моделями, сервисной логикой, репозиториями данных, миграциями и фактической конфигурацией зависимостей при запуске.


## Структура исходного кода

Основные файлы, определяющие реализацию этого доменного контекста:

```text
Ticket_Service/
├── models/                 доменные структуры, enum и входные/выходные DTO
├── src/core/service/       бизнес- и прикладная логика
├── src/core/repository/    запросы к хранилищу и транзакционные операции
├── src/core/handler/       преобразование gRPC-транспорта (если выделен отдельной папкой)
├── src/cmd/server/         инициализация, зависимости, фоновые обработчики/потребители
└── scheme/                 SQL/ClickHouse migrations
```

Если старый README расходится с реализацией, приоритет имеют `models`, `src/core/service`, фактическое подключение зависимостей при запуске в `src/cmd/server` и `scheme`.

## 1. Назначение и зона ответственности

Ticket Service — system of record для заявок. Он хранит **факт заявки и её жизненный цикл**, но не должен сам выбирать оптимальную brigade и рассчитывать route.

Разделение ответственности:

```text
Ticket        — состояние заявки
Dispatch      — выбор/резервирование brigade
Brigade       — capability исполнителя
Location      — текущие координаты
Routing       — route/ETA
SLA           — deadlines
Report/File   — документы
```

## 2. Модель данных с учётом Citus

Ключевой архитектурный момент: `tickets` и связанные таблицы используют composite key:

```text
(department_id, id)
```

Это согласуется с production Citus topology, где department может использоваться как distribution/colocation key. История и reports повторяют `department_id`, чтобы joins оставались colocated и не требовали cross-shard redistribution.

## 3. Доменная модель

Priority:

```text
LOW
MEDIUM
HIGH
EMERGENCY
```

жизненный цикл:

```flow-chart
typeface clean
New [label: "NEW", color: blue]
Assigned [label: "ASSIGNED", color: purple]
InProgress [label: "IN_PROGRESS", color: orange]
Done [label: "DONE", color: green]
Canceled [label: "CANCELED", color: red]
Archived [label: "ARCHIVED", color: gray]
New > Assigned: Assign brigade
Assigned > InProgress: Work started
InProgress > Done: Complete
New > Canceled: Cancel
Assigned > Canceled: Cancel
InProgress > Canceled: Cancel if policy allows
Done > Archived: Retention/archive
Canceled > Archived: Retention/archive
```


В Go runtime model `ARCHIVED` отсутствует, хотя DB migration поддерживает этот status для retention. Поэтому archive — скорее Хранилище/retention state, чем user-facing operational state.

## 4. Модель данных

```entity-relationship-diagram
notation crows-feet
typeface clean
ticket_categories [icon: tag, color: purple] {
  id uuid pk
  code varchar unique
  name varchar
  description text
  is_active bool
}
tickets [icon: ticket, color: blue] {
  department_id uuid pk
  id uuid pk
  user_id uuid
  brigade_id uuid
  asset_id uuid
  category_id uuid fk
  priority varchar
  status varchar
  address text
  latitude float
  longitude float
}
ticket_status_history [icon: history, color: gray] {
  department_id uuid pk
  id uuid pk
  ticket_id uuid fk
  old_status varchar
  new_status varchar
  changed_by uuid
}
ticket_reports [icon: file-text, color: orange] {
  department_id uuid pk
  id uuid pk
  ticket_id uuid fk
  author_user_id uuid
  description text
  completion_status text
  completion_file_id uuid
}
ticket_report_files {
  department_id uuid pk
  report_id uuid pk
  file_id uuid pk
}
routing_inbox_events [icon: inbox, color: green] {
  event_id uuid pk
  event_type varchar
  topic varchar
  payload jsonb
}
outbox_events [icon: send, color: green] {
  id uuid pk
  aggregate_id uuid
  event_type varchar
  payload jsonb
  status varchar
}
ticket_categories.id < tickets.category_id
tickets.id < ticket_status_history.ticket_id
tickets.id < ticket_reports.ticket_id
ticket_reports.id < ticket_report_files.report_id
```


### `ticket_categories`

Локальный справочник категорий заявок.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `code` | `VARCHAR(100)` | NOT NULL, UNIQUE | Стабильный machine code category. |
| `name` | `VARCHAR(255)` | NOT NULL | Название категории. |
| `description` | `TEXT` | NULL |  |
| `is_active` | `BOOLEAN` | default true | Логическое отключение категории для новых tickets. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMP` | default now() | Время последнего изменения записи. |

### `tickets`

Aggregate root заявки. Таблица подготовлена под department-based Citus distribution.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK part | ID ticket. |
| `department_id` | `UUID` | PK part | Distribution/tenant key; одновременно logical Department reference. |
| `user_id` | `UUID` | NOT NULL | Автор заявки, logical Auth user. |
| `brigade_id` | `UUID` | NULL | Назначенная brigade; logical Brigade reference. |
| `asset_id` | `UUID` | NULL | Опциональный городской asset, к которому относится ticket. |
| `title` | `VARCHAR(255)` | NOT NULL | Короткое описание проблемы. |
| `description` | `TEXT` | NOT NULL | Полное описание. |
| `category_id` | `UUID` | FK → ticket_categories | Локальная категория. |
| `priority` | `VARCHAR(50)` | CHECK | `LOW\|MEDIUM\|HIGH\|EMERGENCY`. |
| `status` | `VARCHAR(50)` | CHECK | DB допускает `NEW\|ASSIGNED\|IN_PROGRESS\|DONE\|CANCELED\|ARCHIVED`. |
| `address` | `TEXT` | NOT NULL | Адрес объекта/проблемы. |
| `latitude` | `DOUBLE PRECISION` | NOT NULL | Координата для routing/dispatch. |
| `longitude` | `DOUBLE PRECISION` | NOT NULL |  |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMP` | default now() | Время последнего изменения записи. |
| `assigned_at` | `TIMESTAMP` | NULL | Когда brigade назначена. |
| `completed_at` | `TIMESTAMP` | NULL | Когда работы завершены. |
| `canceled_at` | `TIMESTAMP` | NULL | Когда ticket отменён. |
| `archived_at` | `TIMESTAMPTZ` | NULL | Retention/archive marker. |

**Индексы и типовые запросы**

- `(department_id,created_at DESC)` — основной department timeline.
- `(department_id,status,created_at DESC)` — dispatcher queues.
- `(user_id,created_at DESC)` — личные tickets.
- `brigade_id WHERE non-null` — фоновый обработчик/brigade queue.
- Partial UNIQUE `(department_id,brigade_id) WHERE status IN (ASSIGNED,IN_PROGRESS)` — текущая схема не допускает более одной активной заявки на brigade в department.
- `asset_id` — asset-linked tickets.
- Retention indexes по terminal timestamps/archived_at.

**Замечания**

Go `TicketStatus` в `models.go` сейчас перечисляет NEW/ASSIGNED/IN_PROGRESS/DONE/CANCELED, тогда как DB также содержит `ARCHIVED`. Это важное различие между runtime model и retention DB state.

### `ticket_status_history`

История всех ticket state transitions.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK part | Первичный ключ сущности. |
| `department_id` | `UUID` | PK part; FK part | Сохраняет Citus/distribution locality с parent ticket. |
| `ticket_id` | `UUID` | FK part → tickets | Логическая ссылка на Ticket Service либо локальный FK внутри Ticket domain. |
| `old_status` | `VARCHAR(50)` | NULL, CHECK |  |
| `new_status` | `VARCHAR(50)` | NOT NULL, CHECK |  |
| `changed_by` | `UUID` | NULL | Actor user. |
| `comment` | `TEXT` | NULL | Причина/комментарий transition. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |

**Индексы и типовые запросы**

- `(ticket_id,created_at DESC)` — timeline status history.

### `ticket_reports`

Рабочие отчёты бригады по ticket и orchestration финального completion artifact.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK part, default gen_random_uuid() | Первичный ключ сущности. |
| `department_id` | `UUID` | PK part | Citus locality key. |
| `ticket_id` | `UUID` | composite FK → tickets | Логическая ссылка на Ticket Service либо локальный FK внутри Ticket domain. |
| `author_user_id` | `UUID` | NOT NULL | Кто составил отчёт. |
| `description` | `TEXT` | 1..4000 chars | Текст выполненных работ. |
| `idempotency_key` | `TEXT` | NULL | Защита от duplicate report creation. |
| `completion_status` | `TEXT` | default NONE, CHECK | `NONE\|PENDING\|COMPLETED\|FAILED\|COMPENSATING\|COMPENSATED`. |
| `completion_file_id` | `UUID` | NULL | Generated Итоговый расчёт report File ID. |
| `completion_error` | `TEXT` | NULL | Последняя ошибка completion generation. |
| `completion_attempts` | `INTEGER` | default 0 | Число generation attempts. |
| `completion_compensation_attempts` | `INTEGER` | default 0 | повторная попытка counter Компенсация cleanup. |
| `completion_deadline_at` | `TIMESTAMPTZ` | NULL | Deadline pending completion job. |
| `completion_updated_at` | `TIMESTAMPTZ` | NULL | Последнее изменение completion state. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- `(ticket_id,created_at DESC)` — reports timeline.
- Partial unique `(department_id,author_user_id,idempotency_key)` — duplicate protection.
- `completion_deadline_at WHERE PENDING` — recovery scanner.

### `ticket_report_files`

Связи work report с прикреплёнными File Service objects.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `department_id` | `UUID` | PK part | Логическая ссылка на Department Service; не является cross-service FK. |
| `report_id` | `UUID` | PK part, composite FK → ticket_reports | Идентификатор связанной сущности. |
| `file_id` | `UUID` | PK part | Logical File Service ID. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |

**Индексы и типовые запросы**

- UNIQUE `(department_id,file_id)` — один file link внутри department report space.

### `completion_report_inbox`

Минимальный inbox для дедупликации completion-result events.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `event_id` | `UUID` | PK | Уникальный идентификатор события для дедупликации и идемпотентной обработки. |
| `received_at` | `TIMESTAMPTZ` | default now() | Когда result впервые принят. |

### `routing_inbox_events`

Inbox Routing events.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `event_id` | `UUID` | PK | Уникальный идентификатор события для дедупликации и идемпотентной обработки. |
| `event_type` | `VARCHAR(128)` | NOT NULL | Тип доменного/интеграционного события. |
| `topic` | `VARCHAR(255)` | NOT NULL | Kafka topic-источник или назначение события. |
| `partition_id` | `INT` | NOT NULL | Kafka partition, из которой получено событие. |
| `message_offset` | `BIGINT` | NOT NULL | Kafka offset; вместе с topic/partition используется для дедупликации. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять контракт события без жёсткой табличной схемы. |
| `processed_at` | `TIMESTAMP` | default now() | Время, когда потребитель закончил обработку события. |

### `outbox_events`

Transactional Outbox Ticket Service.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `aggregate_type` | `VARCHAR(100)` | NOT NULL |  |
| `aggregate_id` | `UUID` | NOT NULL | Идентификатор связанной сущности. |
| `event_type` | `VARCHAR(100)` | NOT NULL | Тип доменного/интеграционного события. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять контракт события без жёсткой табличной схемы. |
| `status` | `VARCHAR(50)` | CHECK | Текущее состояние сущности/процесса; допустимые значения ограничиваются доменной машиной состояний. |
| `attempts` | `INT` | default 0 | Количество попыток обработки/доставки; используется повторных попыток с задержкой логикой. |
| `last_error` | `TEXT` | NULL | Последняя техническая ошибка; нужна для диагностики и политики повторных попыток. |
| `next_attempt_at` | `TIMESTAMP` | default now() | Не раньше какого момента фоновый обработчик может повторить обработку. |
| `locked_at` | `TIMESTAMP` | NULL | Время захвата записи фоновый обработчик-ом; помогает координировать конкурентных потребители/фоновые обработчики. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `sent_at` | `TIMESTAMP` | NULL | Время успешной публикации/доставки. |

### `idempotency_keys`

Generic idempotency store для write API.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `actor_key` | `VARCHAR(128)` | NOT NULL | Стабильный ключ инициатора для области идемпотентности. |
| `operation` | `VARCHAR(100)` | NOT NULL | Имя бизнес-операции, к которой относится idempotency key. |
| `idempotency_key` | `VARCHAR(128)` | NOT NULL | Ключ повтора запроса, присланный вызывающей стороной. |
| `request_hash` | `VARCHAR(128)` | NOT NULL | Хеш нормализованного запроса; позволяет обнаружить повторное использование ключа с другим телом запроса. |
| `status` | `VARCHAR(32)` | PROCESSING/COMPLETED/FAILED | Текущее состояние сущности/процесса; допустимые значения ограничиваются доменной машиной состояний. |
| `response` | `JSONB` | NULL | Сохранённый результат завершённой идемпотентной операции. |
| `error` | `TEXT` | NULL | Сохранённая ошибка операции или генерации. |
| `resource_type` | `VARCHAR(100)` | NULL | Тип созданного/изменённого ресурса. |
| `resource_id` | `UUID` | NULL | ID созданного/изменённого ресурса. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMP` | default now() | Время последнего изменения записи. |
| `expires_at` | `TIMESTAMP` | default +24h | Время истечения срока действия записи/токена/резерва. |


## 5. Методы сервиса

| Группа | Методы | Назначение |
| --- | --- | --- |
| Tickets | `CreateTicket`, `GetTicket`, `ListTickets`, `UpdateTicket` | Создание/read/update content полей с actor visibility checks. |
| жизненный цикл | `ChangeTicketStatus`, `AssignBrigade`, `CancelTicket`, `CompleteTicket` | Явные domain transitions, timestamps, history и outbox. |
| History | `GetTicketStatusHistory` | Audit timeline. |
| Categories | `Create/Get/List/Update/DeleteCategory` | Локальный справочник categories. |
| Work reports | `CreateWorkReport`, `ListWorkReports` | Отчёт выполненных работ + links на File objects + optional completion flow. |


## 6. Процесс назначения

```sequence-diagram
typeface clean
autoNumber on
Dispatch [icon: server] > Ticket [icon: ticket]: AssignBrigade(ticket, brigade)
Ticket > PostgreSQL [icon: postgresql]: lock/load ticket
Ticket > Ticket: validate current status + actor
Ticket > PostgreSQL: BEGIN
Ticket > PostgreSQL: UPDATE tickets -> ASSIGNED
Ticket > PostgreSQL: INSERT ticket_status_history
Ticket > PostgreSQL: INSERT outbox event
Ticket > PostgreSQL: COMMIT
Ticket > Dispatch: updated ticket
Ticket --> Kafka [icon: kafka]: tickets.events.v1 via relay
```


Важно: Ticket `AssignBrigade` **не выбирает** brigade. Перед ним Dispatch уже проверяет availability/capability/route. Ticket только атомарно фиксирует выбранную brigade и жизненный цикл transition.

Это уменьшает domain responsibilities Ticket и не превращает его в god-service.

## 7. Отчёты о работах и итоговые артефакты

```sequence-diagram
typeface clean
autoNumber on
Worker > Gateway: Create work report
Gateway > Ticket: CreateWorkReport
Ticket > PostgreSQL: validate ticket/brigade access
Ticket > PostgreSQL: INSERT ticket_reports + file links
opt [label: completion report requested] {
  Ticket > PostgreSQL: completion_status=PENDING + deadline
  Ticket --> Kafka: request/report event
  Kafka --> Report: generate completion artifact
  Report > File: store generated file
  Report --> Kafka: reports.events.v1
  Kafka --> Ticket: completion result
  Ticket > PostgreSQL: set completion_file_id + COMPLETED
}
```


`ticket_reports` — отчёт бригады, а `Report Service` — отдельный generic document generation engine. Поэтому Ticket хранит work-report доменное состояние, но generated binary живёт через File/MinIO.

Completion states `COMPENSATING/COMPENSATED` показывают, что в flow предусмотрена cleanup/Компенсация логика при частично успешных cross-service operations.

## 8. Событийные интеграции

производитель:

```text
tickets.events.v1
```

потребители текущего кода:
- Routing consumes tickets;
- SLA consumes tickets;
- Report consumes tickets;
- Brigade consumes ticket жизненный цикл;
- Notification/Analytics/Audit также подписаны на relevant topics.

Ticket, в свою очередь, consumes:
- `routing.events.v1`;
- `reports.events.v1`.

Для этого используются inbox tables.

## 9. Доступ и владение данными

`Get/List` получают контекст инициатора:
- user видит свои tickets;
- brigade фоновый обработчик — доступный ему operational scope;
- dispatcher/admin — department/global scope согласно service rules.

Caller не должен иметь возможность подменить `user_id` в body: Gateway передаёт verified actor metadata.

## 10. Инварианты конкурентного доступа

Partial UNIQUE index на active brigade assignment — сильная DB-level защита от одновременного назначения brigade на несколько active tickets в пределах department.

Кроме неё, Dispatch использует собственную reservation машиной состояний, то есть защита существует на двух уровнях:
- pre-оркестрация назначения;
- Итоговый расчёт persistence invariant.

## 11. Срок хранения

Terminal tickets получают retention indexes:
- DONE/CANCELED по relevant timestamp;
- ARCHIVED по `archived_at`.

Это позволяет строить background archival/purge без full-table scan.

## Полная бизнес-логика и инварианты

Ticket Service — authoritative владелец заявки и её жизненного цикла. Dispatch организует назначение, но только Ticket фиксирует `brigade_id/status`.

### Создание `CreateTicket`

1. Валидируется input.
2. Если actor не privileged, `UserID` должен совпадать с `ActorUserID`.
3. Write проходит через idempotency.
4. Repository создаёт Ticket, status history и outbox в своей транзакционной границе.

Обычный пользователь не может создать заявку от имени другого пользователя.

### Чтение

`GetTicket` после загрузки вызывает `canReadTicket`. Доступ определяется владельцем, privileged role либо подтверждённой Brigade worker-а.

Та же модель используется для истории и связанных work reports.

### `ListTickets`

Role scope нормализуется до repository-запроса:
- worker обязан иметь `ActorUserID` и `ActorBrigadeID`;
- непривилегированный пользователь ограничивается собственными Ticket;
- privileged roles используют расширенные фильтры.

### Обновление

`UpdateTicket` идемпотентен. Проверки, зависящие от текущего состояния строки, выполняются repository/domain path максимально близко к `UPDATE`, чтобы избежать race между предварительным SELECT и записью.

### `ChangeTicketStatus`

Privileged actor использует общий domain transition.

Для worker service разрешает только специальный сценарий:
- target = `IN_PROGRESS`;
- `ActorBrigadeID` обязателен;
- Ticket загружается;
- его `brigade_id` должен совпасть с actor Brigade.

Worker другой Brigade не может начать работу по чужому Ticket.

### `AssignBrigade`

- только privileged path;
- вызывается Dispatch во время Confirm;
- repository проверяет текущий Ticket state и фиксирует history/outbox;
- операция проходит idempotency.

### `CancelTicket`

1. Загружается текущий Ticket.
2. Privileged actor может отменять согласно domain rules.
3. Непривилегированный actor должен быть владельцем (`CanceledBy == ticket.UserID`).
4. Repository выполняет transition в `CANCELED`, history и outbox.

### `CompleteTicket`

Для worker:
- `ActorBrigadeID` обязателен;
- текущий Ticket должен быть назначен этой Brigade.

Только после этого repository выполняет completion transition.

```flow-chart
typeface clean
New [label: NEW, color: blue]
Assigned [label: ASSIGNED, color: purple]
InProgress [label: IN_PROGRESS, color: orange]
Done [label: DONE, color: green]
Canceled [label: CANCELED, color: gray]
New > Assigned: AssignBrigade
Assigned > InProgress: worker starts
InProgress > Done: CompleteTicket
New > Canceled: owner/admin
Assigned > Canceled: domain rule
InProgress > Canceled: domain rule
```

Точные transition predicates окончательно проверяются repository/domain layer.

### Work reports

Создать work report можно только для Ticket в `ASSIGNED` или `IN_PROGRESS`.
- privileged role — разрешена;
- worker — только если Ticket назначен его Brigade.

### Event-driven integrations

Ticket публикует `tickets.events.v1`, consumes `routing.events.v1` и `reports.events.v1`. Inbox tables дают dedup. Routing/Report не пишут Ticket DB напрямую.

### Конкурентный доступ

Idempotency защищает от сетевых повторов, а repository state predicates/constraints — от параллельных конкурирующих переходов. Эти механизмы решают разные проблемы и нужны одновременно.

### Ключевые инварианты

- user создаёт Ticket только от своего имени;
- worker читает/меняет Ticket только в рамках своей Brigade;
- worker начинает и завершает только назначенный своей Brigade Ticket;
- assignment проходит через privileged path;
- каждый жизненно важный status transition оставляет history;
- async Routing/Report events применяются идемпотентно;
- повтор write request не создаёт второй логический transition.

## 12. Сценарии отказов

- Kafka publish failure после DB commit: outbox удерживает event.
- Duplicate write request: idempotency Хранилище.
- Duplicate routing/report event: inbox.
- Dispatch succeeded in route creation but Ticket assignment failed: Компенсация живёт в Dispatch.
- File/Report unavailable при work report completion: `completion_status/error/attempts/deadline` сохраняют recoverable process state.

## 13. Связанные разделы

- [Dispatch](dispatch.md)
- [Brigade](brigade.md)
- [Routing](routing.md)
- [SLA](sla.md)
- [Report](report.md)
- [Ticket Citus](../data-platform/ticket-citus.md)


---

## Исходники диаграмм

Эти же диаграммы сохранены отдельно в `.eraserdiagram`, чтобы их можно было редактировать как diagram-as-code:

- [`ticket-erd.eraserdiagram`](../diagrams/ticket-erd.eraserdiagram)
- [`ticket-flow.eraserdiagram`](../diagrams/ticket-flow.eraserdiagram)
- [`ticket-sequence-2.eraserdiagram`](../diagrams/ticket-sequence-2.eraserdiagram)
- [`ticket-sequence.eraserdiagram`](../diagrams/ticket-sequence.eraserdiagram)

## Дополнительная схема бизнес-логики

- [`ticket-business-logic.eraserdiagram`](../diagrams/ticket-business-logic.eraserdiagram) — основная схема бизнес-процесса.

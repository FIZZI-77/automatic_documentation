# Ticket Service — подробная документация

> **Источник истины:** `automatic_system`, ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница построена по текущим models, service/repository, handlers, workers/consumers и migrations.

## 1. Назначение сервиса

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

## 2. Границы ответственности

**Владеет:** Ticket, categories, assignment fields, status история, work reports и completion-report state.

**Не владеет:** Dispatch orchestration, Brigade, Route, File, SLA.

## 3. Внутреннее устройство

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

Priority:

```text
LOW
MEDIUM
HIGH
EMERGENCY
```

жизненный цикл:

[Диаграмма вынесена в отдельный `.eraserdiagram`; см. разделы 18–19.]


В Go runtime model `ARCHIVED` отсутствует, хотя DB migration поддерживает этот status для retention. Поэтому archive — скорее Хранилище/retention state, чем user-facing операционное состояние.

## 5. База данных

Ключевой архитектурный момент: `tickets` и связанные таблицы используют composite key:

```text
(department_id, id)
```

Это согласуется с production Citus topology, где department может использоваться как distribution/colocation key. История и reports повторяют `department_id`, чтобы joins оставались colocated и не требовали cross-shard redistribution.

### Почему модель сделана именно так

Current Ticket snapshot отделён от история; categories и work/completion artifacts имеют собственные tables; схема учитывает Citus.

Логические UUID другого сервиса не превращаются в cross-service FK: такая целостность проверяется доменным вызовом, событием или reconciliation.

## 6. Машины состояний

Go lifecycle: `NEW -> ASSIGNED -> IN_PROGRESS -> DONE`; отмена -> `CANCELED`. DB также допускает `ARCHIVED`. Completion saga: `NONE/PENDING/COMPLETED/FAILED/COMPENSATING/COMPENSATED`.

### Связанные flow-схемы

- [`ticket-business-logic.eraserdiagram`](../diagrams/ticket-business-logic.eraserdiagram)
- [`ticket-flow.eraserdiagram`](../diagrams/ticket-flow.eraserdiagram)

## 7. Полная бизнес-логика

### 7.1. Все операции текущего Service layer

| Операция | Назначение | Проверки | Изменения / эффекты |
|---|---|---|---|
| `CreateTicket` | Создание сущности/факта | validation, auth, uniqueness/текущее состояние | локальная запись; история/outbox/derived effects где предусмотрено |
| `GetTicket` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `ListTickets` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `UpdateTicket` | Изменение состояния | текущая сущность + auth + доменные проверки | UPDATE/история/outbox/derived effects |
| `ChangeTicketStatus` | Доменный transition | текущее состояние + auth | status/история/outbox/побочные эффекты |
| `AssignBrigade` | Доменный transition | текущее состояние + auth | status/история/outbox/побочные эффекты |
| `CancelTicket` | Доменная операция | validation + authorization | изменение/чтение по service logic |
| `CompleteTicket` | Доменный transition | текущее состояние + auth | status/история/outbox/побочные эффекты |
| `GetTicketStatusHistory` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `CreateCategory` | Создание сущности/факта | validation, auth, uniqueness/текущее состояние | локальная запись; история/outbox/derived effects где предусмотрено |
| `GetCategory` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `ListCategories` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `UpdateCategory` | Изменение состояния | текущая сущность + auth + доменные проверки | UPDATE/история/outbox/derived effects |
| `DeleteCategory` | Удаление/деактивация | auth + protective invariants | локальное удаление/изменение состояния + cleanup/event |
| `CreateWorkReport` | Создание сущности/факта | validation, auth, uniqueness/текущее состояние | локальная запись; история/outbox/derived effects где предусмотрено |
| `ListWorkReports` | Чтение/выборка | ID/filter + access область доступа | только чтение |

Ticket Service — authoritative владелец заявки и её жизненного цикла. Dispatch организует назначение, но только Ticket фиксирует `brigade_id/status`.

### Создание `CreateTicket`

1. Валидируется input.
2. Если actor не привилегированный, `UserID` должен совпадать с `ActorUserID`.
3. Write проходит через idempotency.
4. Repository создаёт Ticket, status история и outbox в своей транзакционной границе.

Обычный пользователь не может создать заявку от имени другого пользователя.

### Чтение

`GetTicket` после загрузки вызывает `canReadTicket`. Доступ определяется владельцем, привилегированный role либо подтверждённой Brigade worker-а.

Та же модель используется для истории и связанных work reports.

### `ListTickets`

Role область доступа нормализуется до repository-запроса:
- worker обязан иметь `ActorUserID` и `ActorBrigadeID`;
- непривилегированный пользователь ограничивается собственными Ticket;
- привилегированный roles используют расширенные фильтры.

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

- только привилегированный path;
- вызывается Dispatch во время Confirm;
- repository проверяет текущий Ticket state и фиксирует история/outbox;
- операция проходит idempotency.

### `CancelTicket`

1. Загружается текущий Ticket.
2. Privileged actor может отменять согласно domain rules.
3. Непривилегированный actor должен быть владельцем (`CanceledBy == ticket.UserID`).
4. Repository выполняет transition в `CANCELED`, история и outbox.

### `CompleteTicket`

Для worker:
- `ActorBrigadeID` обязателен;
- текущий Ticket должен быть назначен этой Brigade.

Только после этого repository выполняет completion transition.

[Диаграмма вынесена в отдельный `.eraserdiagram`; см. разделы 18–19.]

Точные transition predicates окончательно проверяются repository/domain layer.

### Work reports

Создать work report можно только для Ticket в `ASSIGNED` или `IN_PROGRESS`.
- привилегированный role — разрешена;
- worker — только если Ticket назначен его Brigade.

### Event-driven integrations

Ticket публикует `tickets.events.v1`, consumes `routing.events.v1` и `reports.events.v1`. Inbox tables дают dedup. Routing/Report не пишут Ticket DB напрямую.

### Конкурентный доступ

Idempotency защищает от сетевых повторов, а repository state predicates/constraints — от параллельных конкурирующих переходов. Эти механизмы решают разные проблемы и нужны одновременно.

### Ключевые инварианты

- user создаёт Ticket только от своего имени;
- worker читает/меняет Ticket только в рамках своей Brigade;
- worker начинает и завершает только назначенный своей Brigade Ticket;
- assignment проходит через привилегированный path;
- каждый жизненно важный status transition оставляет история;
- async Routing/Report events применяются идемпотентно;
- повтор write request не создаёт второй логический transition.

## 8. Авторизация

Privileged: admin/dispatcher. User создаёт/читает/отменяет свой Ticket. Worker видит и меняет Ticket своей ActorBrigadeID; IN_PROGRESS/Complete только для назначенной Brigade. Category mutations — привилегированный.

Gateway-auth не заменяет доменные проверки: владелецship, Department/Brigade область доступа и текущее состояние проверяются там, где сервис владеет моделью.

## 9. Транзакционные границы

Ticket snapshot + история + outbox фиксируются локально. Dispatch/Routing/Report не входят в ту же transaction.

ACID заканчивается на локальном хранилище сервиса. gRPC/Kafka/S3/SMTP вызовы не являются частью PostgreSQL transaction.

## 10. Конкурентный доступ

State predicates + partial unique indexes — последняя защита от конкурентных Assign/Status/Complete; idempotency не заменяет DB constraints.

## 11. Идемпотентность

Writes проходят через idempotency helper; Routing/Report consumers — inbox dedup.

## 12. Kafka

**Публикует:** `tickets.events.v1`.

**Получает:** `routing.events.v1`, `reports.events.v1` через inbox.

## 13. Фоновые обработчики

Outbox relay + Routing/Report consumers + completion saga/recovery worker.

## 14. Внешние зависимости

PostgreSQL/Citus; Kafka.

## 15. Работа при отказах

- Kafka publish failure после DB commit: outbox удерживает event.
- Duplicate write request: idempotency Хранилище.
- Duplicate routing/report event: inbox.
- Dispatch succeeded in route creation but Ticket assignment failed: Компенсация живёт в Dispatch.
- File/Report unavailable при work report completion: `completion_status/error/attempts/deadline` сохраняют recoverable process state.

## 16. Инварианты

- user не создаёт Ticket за другого;
- worker меняет только Ticket своей Brigade;
- transition оставляет история;
- повтор write не создаёт второй логический переход.

## 17. Особые случаи

DB `ARCHIVED` отсутствует в Go enum. WorkReport допустим для ASSIGNED/IN_PROGRESS. Direct Ticket->Brigade/Department clients в текущем bootstrap отсутствуют.

## 18. Sequence diagrams

Eraser DSL не встраивается в Markdown fenced-code, потому что Git Sync показывает такой блок как обычный код. Используются отдельные `.eraserdiagram`:

- [`ticket-business-logic.eraserdiagram`](../diagrams/ticket-business-logic.eraserdiagram)
- [`ticket-flow.eraserdiagram`](../diagrams/ticket-flow.eraserdiagram)
- [`ticket-sequence-2.eraserdiagram`](../diagrams/ticket-sequence-2.eraserdiagram)
- [`ticket-sequence.eraserdiagram`](../diagrams/ticket-sequence.eraserdiagram)

## 19. ERD

- [`ticket-erd.eraserdiagram`](../diagrams/ticket-erd.eraserdiagram) — редактируемая ERD.

Полный список таблиц, полей, ограничений и индексов остаётся в разделе 5.

## 20. Известные ограничения реализации

- Go/DB status mismatch по ARCHIVED.
- Citus distributed constraints требуют аккуратных migrations.
- Completion saga допускает временные intermediate states.

---

[К индексу сервисов](README.md) · [Индекс бизнес-логики](../reference/business-logic-index.md) · [Владение данными](../reference/data-владелецship.md)

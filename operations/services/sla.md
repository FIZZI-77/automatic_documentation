# SLA Service — Подробное устройство

> **Источник истины:** `test` @ `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница сверена с текущими моделями, сервисной логикой, репозиториями данных, миграциями и фактической конфигурацией зависимостей при запуске.


## Структура исходного кода

Основные файлы, определяющие реализацию этого доменного контекста:

```text
SLA_Service/
├── models/                 доменные структуры, enum и входные/выходные DTO
├── src/core/service/       бизнес- и прикладная логика
├── src/core/repository/    запросы к хранилищу и транзакционные операции
├── src/core/handler/       преобразование gRPC-транспорта (если выделен отдельной папкой)
├── src/cmd/server/         инициализация, зависимости, фоновые обработчики/потребители
└── scheme/                 SQL/ClickHouse migrations
```

Если старый README расходится с реализацией, приоритет имеют `models`, `src/core/service`, фактическое подключение зависимостей при запуске в `src/cmd/server` и `scheme`.

## 1. Назначение и зона ответственности

SLA Service отделяет **временные обязательства по ticket** от самого Ticket жизненный цикл.

Ticket знает, что заявка `NEW/ASSIGNED/DONE`, а SLA знает:
- когда должна быть реакция;
- когда должно быть завершение;
- какое правило применено;
- был ли warning;
- был ли breach.

Это позволяет изменять SLA policies независимо от Ticket code.

## 2. Входная и выходная модель

Input:

```text
tickets.events.v1
```

Output:

```text
sla.events.v1
```

Источник истины для SLA rules/state — PostgreSQL.

## 3. Подбор правила

Rules могут иметь nullable dimensions:

```text
department_id
category_id
priority
```

NULL означает wildcard.

Выбирается **наиболее специфичная active rule**. Conceptually:

```text
department + category + priority
        >
department + category
        >
department + priority
        >
category + priority
        >
single dimension
        >
global wildcard
```

Точная сортировка находится в repository/service query logic, но бизнес-смысл именно такой: чем больше dimensions совпало, тем более specific rule.

## 4. Модель данных

```entity-relationship-diagram
notation crows-feet
typeface clean
sla_rules [icon: clock, color: blue] {
  id uuid pk
  name text
  department_id uuid
  category_id uuid
  priority text
  response_seconds bigint
  resolution_seconds bigint
  warning_percent int
  active bool
}
ticket_slas [icon: timer, color: orange] {
  id uuid pk
  ticket_id uuid unique
  rule_id uuid fk
  department_id uuid
  category_id uuid
  priority text
  status text
  response_deadline timestamptz
  resolution_deadline timestamptz
  responded_at timestamptz
  completed_at timestamptz
  response_breached bool
  resolution_breached bool
  version int
}
sla_history [icon: history, color: gray] {
  id uuid pk
  ticket_sla_id uuid fk
  ticket_id uuid
  event_type text
  details text
  occurred_at timestamptz
}
ticket_event_inbox [icon: inbox, color: purple] {
  event_id text pk
  event_type text
  ticket_id uuid
  payload jsonb
}
outbox_events [icon: send, color: green] {
  id uuid pk
  aggregate_id uuid
  event_type text
  payload jsonb
  status text
}
sla_rules.id < ticket_slas.rule_id
ticket_slas.id < sla_history.ticket_sla_id
```


### `sla_rules`

Policy table. Rule может быть глобальным или scoped на department/category/priority.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, gen_random_uuid() | Первичный ключ сущности. |
| `name` | `TEXT` | NOT NULL | Человекочитаемое имя rule. |
| `department_id` | `UUID` | NULL | Optional scope по department. |
| `category_id` | `UUID` | NULL | Optional scope по категория Ticket. |
| `priority` | `TEXT` | NULL; CHECK | Optional priority `LOW\|MEDIUM\|HIGH\|EMERGENCY`. |
| `response_seconds` | `BIGINT` | >0 | Максимальное время до реакции. |
| `resolution_seconds` | `BIGINT` | >= response_seconds | Максимальное время до resolution. |
| `warning_percent` | `INTEGER` | default 80, 1..99 | На какой доле deadline послать warning. |
| `active` | `BOOLEAN` | default true | Только active rules участвуют в matching. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- Functional unique index через `COALESCE` запрещает две active rules с одинаковым scope.
- Scope uniqueness считает NULL wildcard-значением.

**Замечания**

Migration seed создаёт default rule для каждой priority: emergency/high/medium/low.

### `ticket_slas`

Materialized SLA state для одного ticket.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | SLA aggregate ID. |
| `ticket_id` | `UUID` | NOT NULL, UNIQUE | Один current SLA state на Ticket. |
| `rule_id` | `UUID` | FK → sla_rules | Rule, выбранная при расчёте. |
| `department_id` | `UUID` | NOT NULL | Snapshot source ticket dimension. |
| `category_id` | `UUID` | NOT NULL | Snapshot category. |
| `priority` | `TEXT` | NOT NULL | Snapshot priority. |
| `status` | `TEXT` | CHECK | `ACTIVE\|COMPLETED\|CANCELLED`. |
| `response_deadline` | `TIMESTAMPTZ` | NOT NULL | Абсолютный deadline реакции. |
| `resolution_deadline` | `TIMESTAMPTZ` | NOT NULL | Абсолютный deadline завершения. |
| `responded_at` | `TIMESTAMPTZ` | NULL | Когда response считается выполненным. |
| `completed_at` | `TIMESTAMPTZ` | NULL | Когда ticket завершён. |
| `response_breached` | `BOOLEAN` | default false | Latch: breach уже зафиксирован. |
| `resolution_breached` | `BOOLEAN` | default false |  |
| `response_warning_sent` | `BOOLEAN` | default false | Предотвращает повторный warning. |
| `resolution_warning_sent` | `BOOLEAN` | default false |  |
| `version` | `INTEGER` | default 1 | Optimistic/versioned state. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- `(status,response_deadline,resolution_deadline)` — deadline scanner.
- `(department_id,created_at DESC)` — scoped administration/analytics.

### `sla_history`

Append-style history SLA жизненный цикл.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `ticket_sla_id` | `UUID` | FK → ticket_slas | Идентификатор связанной сущности. |
| `ticket_id` | `UUID` | NOT NULL | Логическая ссылка на Ticket Service либо локальный FK внутри Ticket domain. |
| `event_type` | `TEXT` | NOT NULL | CREATED/RESPONSE_WARNING/BREACHED/etc. |
| `details` | `TEXT` | default `''` | Diagnostic/domain details. |
| `occurred_at` | `TIMESTAMPTZ` | default now() | Метка времени доменного события или изменения состояния. |

**Индексы и типовые запросы**

- `(ticket_id,occurred_at DESC)` — ticket SLA timeline.

### `ticket_event_inbox`

Inbox/dedup входных Ticket events.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `event_id` | `TEXT` | PK | Kafka/domain event identity. |
| `event_type` | `TEXT` | NOT NULL | Тип доменного/интеграционного события. |
| `ticket_id` | `UUID` | NOT NULL | Логическая ссылка на Ticket Service либо локальный FK внутри Ticket domain. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять контракт события без жёсткой табличной схемы. |
| `processed_at` | `TIMESTAMPTZ` | default now() | Время, когда потребитель закончил обработку события. |

### `outbox_events`

SLA output events.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `aggregate_type` | `TEXT` | NOT NULL |  |
| `aggregate_id` | `UUID` | NOT NULL | Идентификатор связанной сущности. |
| `event_type` | `TEXT` | NOT NULL | Тип доменного/интеграционного события. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять контракт события без жёсткой табличной схемы. |
| `status` | `TEXT` | default PENDING | Текущее состояние сущности/процесса; допустимые значения ограничиваются доменной машиной состояний. |
| `attempts` | `INTEGER` | default 0 | Количество попыток обработки/доставки; используется повторных попыток с задержкой логикой. |
| `next_attempt_at` | `TIMESTAMPTZ` | default now() | Не раньше какого момента фоновый обработчик может повторить обработку. |
| `locked_at` | `TIMESTAMPTZ` | NULL | Время захвата записи фоновый обработчик-ом; помогает координировать конкурентных потребители/фоновые обработчики. |
| `last_error` | `TEXT` | NULL | Последняя техническая ошибка; нужна для диагностики и политики повторных попыток. |
| `sent_at` | `TIMESTAMPTZ` | NULL | Время успешной публикации/доставки. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |

**Индексы и типовые запросы**

- `sla_outbox_pending_idx(status,next_attempt_at,created_at)` — повторная попытка relay queue.


## 5. Типы событий SLA

Модель в Go содержит:

```text
CREATED
RESPONSE_RECORDED
RESPONSE_WARNING
RESPONSE_BREACHED
RESOLUTION_WARNING
RESOLUTION_BREACHED
RECALCULATED
COMPLETED
CANCELLED
```

Эти события формируют отдельный explainable timeline.

## 6. Методы сервиса

| Метод | Назначение | Ключевая логика |
| --- | --- | --- |
| `CreateRule` | Создать SLA policy. | Validate response/resolution/warning/scope. |
| `GetRule` | Получить rule. | Read-only. |
| `UpdateRule` | Изменить policy. | Проверка invariants и conflict scope. |
| `DeleteRule` | Деактивировать/удалить rule согласно repository semantics. | Нельзя разрушить уже созданные TicketSLA references. |
| `ListRules` | Фильтры scope/priority/active. | Admin use. |
| `GetTicketSLA` | Текущий SLA конкретного ticket. | Read current materialized state. |
| `ListSLAs` | Фильтры department/status/breached. | Operational dashboards. |
| `ListHistory` | Timeline SLA. | Audit/explanation. |
| `Consume` | Применить Ticket event. | Inbox dedup + rule match + state transition + outbox. |
| `CheckDeadlines` | Фоновый warning/breach scanner. | `FOR UPDATE SKIP LOCKED`, idempotent flags. |


## 7. Обработка событий Ticket

```sequence-diagram
typeface clean
autoNumber on
Kafka [icon: kafka] --> SLA [icon: clock]: tickets.events.v1
SLA > PostgreSQL [icon: postgresql]: check ticket_event_inbox(event_id)
alt [label: first delivery] {
  SLA > SLA: map ticket event
  SLA > PostgreSQL: select most-specific active rule
  SLA > PostgreSQL: BEGIN
  SLA > PostgreSQL: create/update ticket_slas
  SLA > PostgreSQL: append sla_history
  SLA > PostgreSQL: INSERT outbox event
  SLA > PostgreSQL: INSERT inbox event
  SLA > PostgreSQL: COMMIT
  SLA --> Kafka: sla.events.v1 via outbox
}
else [label: duplicate] {
  SLA > SLA: no-op
}
```


Inbox и business update должны быть согласованы так, чтобы повторная доставка Kafka message не повторила warning/history/outbox side effects.

## 8. Проверка дедлайнов

```sequence-diagram
typeface clean
autoNumber on
Scanner [icon: clock] > PostgreSQL [icon: postgresql]: lock due ACTIVE SLAs SKIP LOCKED
loop [label: each due SLA] {
  Scanner > Scanner: compute warning/breach transition
  Scanner > PostgreSQL: update flags/version
  Scanner > PostgreSQL: append sla_history
  Scanner > PostgreSQL: создать событие в outbox
}
PostgreSQL > Scanner: commit
Scanner --> Kafka [icon: kafka]: warning/breach events via relay
```


`FOR UPDATE SKIP LOCKED` позволяет запустить несколько SLA replicas/фоновые обработчики:
- каждый lock-ит свою порцию due rows;
- соседняя replica пропускает уже locked row;
- нет global mutex;
- горизонтальное масштабирование scanner-а остаётся безопасным.

## 9. Флаги отправленных предупреждений

Поля:
- `response_warning_sent`;
- `resolution_warning_sent`;
- breach flags

работают как **latches**. Даже если scanner проверит ту же overdue row много раз, domain event не должен публиковаться повторно.

## 10. Семантика пересчёта

Если Ticket priority/category/department изменились, SLA может пересчитать rule/deadlines. Такое изменение должно быть отражено `RECALCULATED` history event, а не silently rewrite past obligations.

## 11. Почему дедлайны хранятся как абсолютные метки времени

Хранение только `response_seconds` недостаточно. После выбора rule сохраняются `response_deadline`/`resolution_deadline`, потому что:
- дальнейшее изменение policy не должно ретроактивно менять уже начатый SLA без явного recalculation;
- scanner получает простой indexed time comparison;
- audit может объяснить конкретный breach.

## Полная бизнес-логика и инварианты

SLA Service строит собственную проекцию дедлайнов из Ticket events и не блокирует жизненный цикл Ticket синхронными вызовами.

### `MatchRule`

Активные rules могут задавать `department_id`, `category_id`, `priority`; `NULL` означает wildcard. SQL выбирает все подходящие rules и сортирует по количеству заданных измерений. Побеждает наиболее специфичное правило; при одинаковой специфичности — наиболее недавно обновлённое.

### Обработка Ticket event

`Consume` требует `event_id` и `ticket_id`. Для `ticket.created/ticket.updated` заранее ищется Rule.

`ApplyEvent` работает в transaction:
1. `ticket_event_inbox ON CONFLICT DO NOTHING`.
2. Duplicate event сразу commit-ится без повторного действия.
3. `ticket_slas` загружается `FOR UPDATE`.
4. Если SLA отсутствует и Rule найден — создаётся row.
5. Deadlines = `TicketEvent.CreatedAt + rule duration`.
6. Записывается history + outbox.

### Response

Первый `ticket.assigned` или `ticket.status_changed` со статусом `ASSIGNED/IN_PROGRESS` фиксирует `responded_at`. Если timestamp позже response deadline, сразу ставится breach. Последующие события не перезаписывают первый response.

### Resolution

`ticket.completed` → `COMPLETED`, `completed_at`, расчёт resolution breach.

`ticket.canceled` → `CANCELLED`, terminal timestamp; active scanner больше не должен обрабатывать эту SLA.

### Изменение правила

На `ticket.updated` новый Rule сравнивается с текущим. Если rule ID изменился, deadlines пересчитываются от исходного `ticket_slas.created_at`, а не от момента update. Поэтому изменение priority не «обнуляет часы».

### Deadline scanner

`CheckDeadlines` выбирает `status='ACTIVE' FOR UPDATE SKIP LOCKED`, поэтому несколько replicas могут безопасно делить работу.

Для response и resolution:
- deadline passed → breach;
- иначе достижение `warning_percent` → warning;
- latch-поля `*_warning_sent` запрещают повтор предупреждения на каждом scan.

Формула:

```text
warning_at = created_at + (deadline-created_at) * warning_percent / 100
```

Каждый warning/breach пишет `sla_history` и outbox в той же transaction.

```sequence-diagram
typeface clean
autoNumber on
Kafka [icon: kafka] > SLA [icon: timer]: ticket event
SLA > PostgreSQL [icon: postgresql]: inbox dedup
SLA > PostgreSQL: MatchRule + ticket_sla FOR UPDATE
SLA > PostgreSQL: history + outbox
Scanner [icon: clock] > PostgreSQL: ACTIVE FOR UPDATE SKIP LOCKED
Scanner > PostgreSQL: warning/breach latch
SLA --> Kafka: sla.events.v1
```

### Ключевые инварианты

- duplicate Ticket event не применяется дважды;
- один Ticket имеет одну текущую SLA projection;
- first response timestamp не переписывается;
- completed/cancelled не сканируется как ACTIVE;
- один warning каждого типа отправляется максимум один раз;
- rule выбирается по максимальной специфичности;
- recalculation сохраняет исходную временную базу;
- history и outbox атомарны относительно SLA transaction.

## 12. Сценарии отказов

- Kafka duplicate → inbox no-op.
- Scanner crashes after lock → transaction rollback/lock release.
- Kafka unavailable → SLA state commits + outbox повторная попытка.
- No matching custom rule → seeded defaults обеспечивают fallback для priorities.
- Clock correctness важна: cluster nodes должны иметь sane time synchronization.
- Rule deletion не должна orphan `ticket_slas.rule_id`.

## 13. Связанные разделы

- [Ticket](ticket.md)
- [Notification](notification.md)
- [Analytics](analytics.md)
- [Kafka architecture](../architecture/kafka-event-architecture.md)


---

## Исходники диаграмм

Эти же диаграммы сохранены отдельно в `.eraserdiagram`, чтобы их можно было редактировать как diagram-as-code:

- [`sla-erd.eraserdiagram`](../diagrams/sla-erd.eraserdiagram)
- [`sla-sequence-2.eraserdiagram`](../diagrams/sla-sequence-2.eraserdiagram)
- [`sla-sequence.eraserdiagram`](../diagrams/sla-sequence.eraserdiagram)

## Дополнительная схема бизнес-логики

- [`sla-business-logic.eraserdiagram`](../diagrams/sla-business-logic.eraserdiagram) — основная схема бизнес-процесса.

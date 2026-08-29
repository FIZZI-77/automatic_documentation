# SLA Service — Detailed Design

> **Source of truth:** `test` @ `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница сверена с текущими models/service/repository/migrations и runtime wiring.


## Source layout

Основные source-of-truth файлы этого bounded context:

```text
SLA_Service/
├── models/                 domain structures, enums, input/result DTO
├── src/core/service/       business/application logic
├── src/core/repository/    persistence queries and transactional operations
├── src/core/handler/       gRPC transport mapping (если выделен отдельной папкой)
├── src/cmd/server/         bootstrap, dependencies, workers/consumers
└── scheme/                 SQL/ClickHouse migrations
```

При расхождении старого README с реализацией приоритет имеют `models`, `src/core/service`, runtime wiring в `src/cmd/server` и `scheme`.

## 1. Responsibility

SLA Service отделяет **временные обязательства по ticket** от самого Ticket lifecycle.

Ticket знает, что заявка `NEW/ASSIGNED/DONE`, а SLA знает:
- когда должна быть реакция;
- когда должно быть завершение;
- какое правило применено;
- был ли warning;
- был ли breach.

Это позволяет изменять SLA policies независимо от Ticket code.

## 2. Input/output model

Input:

```text
tickets.events.v1
```

Output:

```text
sla.events.v1
```

Source of truth для SLA rules/state — PostgreSQL.

## 3. Rule matching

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

## 4. Database model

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
| `id` | `UUID` | PK, gen_random_uuid() | Primary key сущности. |
| `name` | `TEXT` | NOT NULL | Человекочитаемое имя rule. |
| `department_id` | `UUID` | NULL | Optional scope по department. |
| `category_id` | `UUID` | NULL | Optional scope по Ticket category. |
| `priority` | `TEXT` | NULL; CHECK | Optional priority `LOW\|MEDIUM\|HIGH\|EMERGENCY`. |
| `response_seconds` | `BIGINT` | >0 | Максимальное время до реакции. |
| `resolution_seconds` | `BIGINT` | >= response_seconds | Максимальное время до resolution. |
| `warning_percent` | `INTEGER` | default 80, 1..99 | На какой доле deadline послать warning. |
| `active` | `BOOLEAN` | default true | Только active rules участвуют в matching. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и retention/query patterns. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и query patterns**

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
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и retention/query patterns. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и query patterns**

- `(status,response_deadline,resolution_deadline)` — deadline scanner.
- `(department_id,created_at DESC)` — scoped administration/analytics.

### `sla_history`

Append-style history SLA lifecycle.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `ticket_sla_id` | `UUID` | FK → ticket_slas | Идентификатор связанной сущности. |
| `ticket_id` | `UUID` | NOT NULL | Логическая ссылка на Ticket Service либо локальный FK внутри Ticket domain. |
| `event_type` | `TEXT` | NOT NULL | CREATED/RESPONSE_WARNING/BREACHED/etc. |
| `details` | `TEXT` | default `''` | Diagnostic/domain details. |
| `occurred_at` | `TIMESTAMPTZ` | default now() | Timestamp доменного события/изменения состояния. |

**Индексы и query patterns**

- `(ticket_id,occurred_at DESC)` — ticket SLA timeline.

### `ticket_event_inbox`

Inbox/dedup входных Ticket events.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `event_id` | `TEXT` | PK | Kafka/domain event identity. |
| `event_type` | `TEXT` | NOT NULL | Тип доменного/интеграционного события. |
| `ticket_id` | `UUID` | NOT NULL | Логическая ссылка на Ticket Service либо локальный FK внутри Ticket domain. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять event contract без жёсткой табличной схемы. |
| `processed_at` | `TIMESTAMPTZ` | default now() | Время, когда consumer закончил обработку события. |

### `outbox_events`

SLA output events.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `aggregate_type` | `TEXT` | NOT NULL |  |
| `aggregate_id` | `UUID` | NOT NULL | Идентификатор связанной сущности. |
| `event_type` | `TEXT` | NOT NULL | Тип доменного/интеграционного события. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять event contract без жёсткой табличной схемы. |
| `status` | `TEXT` | default PENDING | Текущее состояние сущности/процесса; допустимые значения ограничиваются доменной state machine. |
| `attempts` | `INTEGER` | default 0 | Количество попыток обработки/доставки; используется retry/backoff логикой. |
| `next_attempt_at` | `TIMESTAMPTZ` | default now() | Не раньше какого момента worker может повторить обработку. |
| `locked_at` | `TIMESTAMPTZ` | NULL | Время захвата записи worker-ом; помогает координировать конкурентных consumers/workers. |
| `last_error` | `TEXT` | NULL | Последняя техническая ошибка; нужна для диагностики и retry policy. |
| `sent_at` | `TIMESTAMPTZ` | NULL | Время успешной публикации/доставки. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и retention/query patterns. |

**Индексы и query patterns**

- `sla_outbox_pending_idx(status,next_attempt_at,created_at)` — retry relay queue.


## 5. SLA event types

Go model содержит:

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

## 6. Service methods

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


## 7. Ticket event processing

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

## 8. Deadline scanner

```sequence-diagram
typeface clean
autoNumber on
Scanner [icon: clock] > PostgreSQL [icon: postgresql]: lock due ACTIVE SLAs SKIP LOCKED
loop [label: each due SLA] {
  Scanner > Scanner: compute warning/breach transition
  Scanner > PostgreSQL: update flags/version
  Scanner > PostgreSQL: append sla_history
  Scanner > PostgreSQL: append outbox event
}
PostgreSQL > Scanner: commit
Scanner --> Kafka [icon: kafka]: warning/breach events via relay
```


`FOR UPDATE SKIP LOCKED` позволяет запустить несколько SLA replicas/workers:
- каждый lock-ит свою порцию due rows;
- соседняя replica пропускает уже locked row;
- нет global mutex;
- горизонтальное масштабирование scanner-а остаётся безопасным.

## 9. Warning latches

Поля:
- `response_warning_sent`;
- `resolution_warning_sent`;
- breach flags

работают как **latches**. Даже если scanner проверит ту же overdue row много раз, domain event не должен публиковаться повторно.

## 10. Recalculation semantics

Если Ticket priority/category/department изменились, SLA может пересчитать rule/deadlines. Такое изменение должно быть отражено `RECALCULATED` history event, а не silently rewrite past obligations.

## 11. Why deadlines are absolute timestamps

Хранение только `response_seconds` недостаточно. После выбора rule сохраняются `response_deadline`/`resolution_deadline`, потому что:
- дальнейшее изменение policy не должно ретроактивно менять уже начатый SLA без явного recalculation;
- scanner получает простой indexed time comparison;
- audit может объяснить конкретный breach.

## 12. Failure modes

- Kafka duplicate → inbox no-op.
- Scanner crashes after lock → transaction rollback/lock release.
- Kafka unavailable → SLA state commits + outbox retry.
- No matching custom rule → seeded defaults обеспечивают fallback для priorities.
- Clock correctness важна: cluster nodes должны иметь sane time synchronization.
- Rule deletion не должна orphan `ticket_slas.rule_id`.

## 13. Related

- [Ticket](ticket.md)
- [Notification](notification.md)
- [Analytics](analytics.md)
- [Kafka architecture](../architecture/kafka-event-architecture.md)


---

## Diagram source files

Эти же диаграммы сохранены отдельно в `.eraserdiagram`, чтобы их можно было редактировать как diagram-as-code:

- [`sla-erd.eraserdiagram`](../diagrams/sla-erd.eraserdiagram)
- [`sla-sequence-2.eraserdiagram`](../diagrams/sla-sequence-2.eraserdiagram)
- [`sla-sequence.eraserdiagram`](../diagrams/sla-sequence.eraserdiagram)

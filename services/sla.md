# SLA Service — подробная документация

> **Источник истины:** `automatic_system`, ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница построена по текущим models, service/repository, handlers, workers/consumers и migrations.

## 1. Назначение сервиса

SLA Service отделяет **временные обязательства по ticket** от самого Ticket жизненный цикл.

Ticket знает, что заявка `NEW/ASSIGNED/DONE`, а SLA знает:
- когда должна быть реакция;
- когда должно быть завершение;
- какое правило применено;
- был ли warning;
- был ли breach.

Это позволяет изменять SLA policies независимо от Ticket code.

## 2. Границы ответственности

**Владеет:** SLA rules, TicketSLA projection, warning/breach fзадержкуs, история, inbox/outbox.

**Не владеет:** Ticket lifecycle.

## 3. Внутреннее устройство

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

Input:

```text
tickets.events.v1
```

Output:

```text
sla.events.v1
```

Источник истины для SLA rules/state — PostgreSQL.

## 5. База данных

[Диаграмма вынесена в отдельный `.eraserdiagram`; см. разделы 18–19.]


### `sla_rules`

Policy table. Rule может быть глобальным или область доступаd на department/category/priority.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, gen_random_uuid() | Первичный ключ сущности. |
| `name` | `TEXT` | NOT NULL | Человекочитаемое имя rule. |
| `department_id` | `UUID` | NULL | Optional область доступа по department. |
| `category_id` | `UUID` | NULL | Optional область доступа по категория Ticket. |
| `priority` | `TEXT` | NULL; CHECK | Optional priority `LOW\|MEDIUM\|HIGH\|EMERGENCY`. |
| `response_seconds` | `BIGINT` | >0 | Максимальное время до реакции. |
| `resolution_seconds` | `BIGINT` | >= response_seconds | Максимальное время до resolution. |
| `warning_percent` | `INTEGER` | default 80, 1..99 | На какой доле deadline послать warning. |
| `active` | `BOOLEAN` | default true | Только active rules участвуют в matching. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- Functional unique index через `COALESCE` запрещает две active rules с одинаковым область доступа.
- Scope uniqueness считает NULL wildcard-значением.

**Замечания**

Migration seed создаёт default rule для каждой priority: emergency/high/medium/low.

### `ticket_slas`

Materialized SLA state для одного ticket.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | SLA aggregate ID. |
| `ticket_id` | `UUID` | NOT NULL, UNIQUE | Один текущий SLA state на Ticket. |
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
- `(department_id,created_at DESC)` — область доступаd administration/analytics.

### `sla_history`

Append-style история SLA жизненный цикл.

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

### Почему модель сделана именно так

Policy, текущее состояние, история, inbox и outbox разделены, чтобы event processing был идемпотентным и объяснимым.

Логические UUID другого сервиса не превращаются в cross-service FK: такая целостность проверяется доменным вызовом, событием или reconciliation.

## 6. Машины состояний

TicketSLA: `ACTIVE -> COMPLETED|CANCELLED`; warnings/breaches — latch fзадержкуs, не отдельные status.

### Связанные flow-схемы

- [`sla-business-logic.eraserdiagram`](../diagrams/sla-business-logic.eraserdiagram)

## 7. Полная бизнес-логика

### 7.1. Все операции текущего Service layer

| Операция | Назначение | Проверки | Изменения / эффекты |
|---|---|---|---|
| `CreateRule` | Создание сущности/факта | validation, auth, uniqueness/текущее состояние | локальная запись; история/outbox/derived effects где предусмотрено |
| `GetRule` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `UpdateRule` | Изменение состояния | текущая сущность + auth + доменные проверки | UPDATE/история/outbox/derived effects |
| `DeleteRule` | Удаление/деактивация | auth + protective invariants | локальное удаление/изменение состояния + cleanup/event |
| `ListRules` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `GetTicketSLA` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `ListSLAs` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `ListHistory` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `Consume` | Применение event | identity/type/payload | projection/inbox/read model |
| `CheckDeadlines` | Проверка/вычисление | input/dependency validation | обычно read/compute |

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
6. Записывается история + outbox.

### Response

Первый `ticket.assigned` или `ticket.status_changed` со статусом `ASSIGNED/IN_PROGRESS` фиксирует `responded_at`. Если timestamp позже response deadline, сразу ставится breach. Последующие события не перезаписывают первый response.

### Resolution

`ticket.completed` → `COMPLETED`, `completed_at`, расчёт resolution breach.

`ticket.canceled` → `CANCELLED`, конечные timestamp; active scanner больше не должен обрабатывать эту SLA.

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

[Диаграмма вынесена в отдельный `.eraserdiagram`; см. разделы 18–19.]

### Ключевые инварианты

- duplicate Ticket event не применяется дважды;
- один Ticket имеет одну текущую SLA projection;
- first response timestamp не переписывается;
- completed/cancelled не сканируется как ACTIVE;
- один warning каждого типа отправляется максимум один раз;
- rule выбирается по максимальной специфичности;
- recalculation сохраняет исходную временную базу;
- история и outbox атомарны относительно SLA transaction.

## 8. Авторизация

Rule create/update/delete — admin. Read SLA/история — staff admin/dispatcher/worker. Consume/scanner — internal.

Gateway-auth не заменяет доменные проверки: владелецship, Department/Brigade область доступа и текущее состояние проверяются там, где сервис владеет моделью.

## 9. Транзакционные границы

ApplyEvent: inbox + TicketSLA + история + outbox в одной transaction. CheckDeadlines uses transaction + row locks.

ACID заканчивается на локальном хранилище сервиса. gRPC/Kafka/S3/SMTP вызовы не являются частью PostgreSQL transaction.

## 10. Конкурентный доступ

`FOR UPDATE`/`SKIP LOCKED` распределяют scanner между replicas; inbox PK дедуплицирует events.

## 11. Идемпотентность

Event ID inbox + warning/breach latch fзадержкуs.

## 12. Kafka

**Публикует:** `sla.events.v1`.

**Получает:** `tickets.events.v1`, применяет через inbox.

## 13. Фоновые обработчики

Ticket consumer, outbox relay, deadline scanner.

## 14. Внешние зависимости

PostgreSQL; Kafka.

## 15. Работа при отказах

- Kafka duplicate → inbox no-op.
- Scanner crashes after lock → transaction rollback/lock release.
- Kafka unavailable → SLA state commits + outbox повторная попытка.
- No matching custom rule → seeded defaults обеспечивают резервное значение для priorities.
- Clock correctness важна: cluster nodes должны иметь sane time synchronization.
- Rule deletion не должна orphan `ticket_slas.rule_id`.

## 16. Инварианты

- event один раз;
- first response не переписывается;
- warning каждого типа один раз;
- конечные SLA не сканируется.

## 17. Особые случаи

NULL rule dimension = wildcard; выигрывает наиболее специфичное rule. Recalculation сохраняет исходную временную базу.

## 18. Sequence diagrams

Eraser DSL не встраивается в Markdown fenced-code, потому что Git Sync показывает такой блок как обычный код. Используются отдельные `.eraserdiagram`:

- [`sla-business-logic.eraserdiagram`](../diagrams/sla-business-logic.eraserdiagram)
- [`sla-sequence-2.eraserdiagram`](../diagrams/sla-sequence-2.eraserdiagram)
- [`sla-sequence.eraserdiagram`](../diagrams/sla-sequence.eraserdiagram)

## 19. ERD

- [`sla-erd.eraserdiagram`](../diagrams/sla-erd.eraserdiagram) — редактируемая ERD.

Полный список таблиц, полей, ограничений и индексов остаётся в разделе 5.

## 20. Известные ограничения реализации

- Analytics dimension filters требуют dimensions в SLA events.
- На огромной таблице scanner нужно сузить due-index/query.
- Product semantics recalculation breached SLA требует фиксации.

---

[К индексу сервисов](README.md) · [Индекс бизнес-логики](../reference/business-logic-index.md) · [Владение данными](../reference/data-владелецship.md)

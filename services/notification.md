# Notification Service — подробная документация

> **Источник истины:** `automatic_system`, ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница построена по текущим models, service/repository, handlers, workers/consumers и migrations.

## 1. Назначение сервиса

Notification Service разделяет два уровня:

```text
Notification = что пользователь должен увидеть
Delivery     = как конкретно это доставляется
```

Это принципиально важно. In-app notification может успешно существовать в PostgreSQL даже если FCM/SMTP временно недоступны.

Источник истины:

```text
PostgreSQL
```

Live transport:

```text
Redis Pub/Sub -> API Gateway WebSocket
```

External delivery:
- FCM HTTP v1;
- SMTP;
- pluggable SMS adapter.

## 2. Границы ответственности

**Владеет:** notifications, preferences, devices, templates, deliveries, inbox и ticket-recipient projection.

**Не владеет:** исходными domain events; Redis Pub/Sub не source of truth.

## 3. Внутреннее устройство

Основные файлы, определяющие реализацию этого доменного контекста:

```text
Notification_Service/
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


### `notification_preferences`

Per-user channel preferences и delivery addresses.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `user_id` | `UUID` | PK | User identity. |
| `in_app_enabled` | `BOOL` | default true | Создавать in-app notification. |
| `push_enabled` | `BOOL` | default true | Разрешён ли FCM push. |
| `email_enabled` | `BOOL` | default true | Разрешена ли email delivery. |
| `sms_enabled` | `BOOL` | default false | SMS выключен по default. |
| `email` | `TEXT` | NULL | Delivery address override/profile snapshot. |
| `phone` | `TEXT` | NULL | SMS recipient. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

### `devices`

Зарегистрированные push endpoints пользователя.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, gen_random_uuid() | Первичный ключ сущности. |
| `user_id` | `UUID` | NOT NULL | Логический/локальный идентификатор пользователя; если FK не объявлен, владелец пользователя находится в Auth Service. |
| `token` | `TEXT` | NOT NULL, UNIQUE | FCM/device registration token. |
| `platform` | `TEXT` | CHECK | `android\|ios\|web`. |
| `active` | `BOOL` | default true | Invalid/removed token деактивируется, а не обязательно удаляется. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- Partial `devices_user_idx(user_id) WHERE active` — fan-out по active devices.

### `notification_templates`

Event type + channel template.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `event_type` | `TEXT` | NOT NULL | Domain event semantic key, например `sla.RESPONSE_WARNING`. |
| `channel` | `TEXT` | CHECK | `IN_APP\|PUSH\|EMAIL\|SMS`. |
| `subject` | `TEXT` | default `''` | Заголовок; email/push may use it. |
| `body` | `TEXT` | NOT NULL | Template text с placeholders. |
| `active` | `BOOL` | default true | Булевый флаг состояния/поведения. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- UNIQUE `(event_type,channel)` — одна active row/version slot на channel type.

**Замечания**

Migration seed содержит templates SLA warning/breach и ticket assigned/completed.

### `notifications`

Durable user-facing notification. Это Источник истины для unread/история.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `event_id` | `TEXT` | NOT NULL | Source domain event. |
| `user_id` | `UUID` | NOT NULL | Recipient. |
| `event_type` | `TEXT` | NOT NULL | Тип доменного/интеграционного события. |
| `title` | `TEXT` | NOT NULL |  |
| `body` | `TEXT` | NOT NULL |  |
| `data` | `JSONB` | default `{}` | Нечувствительные structured identifiers для navigation/actions. |
| `read` | `BOOL` | default false | Булевый флаг состояния/поведения. |
| `read_at` | `TIMESTAMPTZ` | NULL | Метка времени доменного события или изменения состояния. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |

**Индексы и типовые запросы**

- UNIQUE `(event_id,user_id)` — повтор событие Kafka не создаёт второй in-app notification.
- `(user_id,created_at DESC)` — inbox timeline.

### `deliveries`

Физические channel delivery attempts.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `notification_id` | `UUID` | FK → notifications | Один Надёжно сохраняемые уведомления может иметь несколько deliveries. |
| `channel` | `TEXT` | NOT NULL | PUSH/EMAIL/SMS/и т.д. |
| `recipient` | `TEXT` | NOT NULL | Email, phone, push token или internal recipient key. |
| `status` | `TEXT` | default PENDING | фоновый обработчик жизненный цикл; code supports повторная попытка/dead semantics. |
| `provider_id` | `TEXT` | NULL | External provider message ID. |
| `attempts` | `INT` | default 0 | Количество попыток обработки/доставки; используется повторных попыток с задержкой логикой. |
| `next_attempt_at` | `TIMESTAMPTZ` | default now() | Не раньше какого момента фоновый обработчик может повторить обработку. |
| `last_error` | `TEXT` | NULL | Последняя техническая ошибка; нужна для диагностики и политики повторных попыток. |
| `locked_at` | `TIMESTAMPTZ` | NULL | Claim coordination. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- UNIQUE `(notification_id,channel,recipient)` — channel-recipient idempotency.
- `deliveries_work_idx(status,next_attempt_at)` — фоновый обработчик queue.

### `event_inbox`

Kafka dedup table.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `event_id` | `TEXT` | PK | Уникальный идентификатор события для дедупликации и идемпотентной обработки. |
| `event_type` | `TEXT` | NOT NULL | Тип доменного/интеграционного события. |
| `topic` | `TEXT` | NOT NULL | Kafka topic-источник или назначение события. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять контракт события без жёсткой табличной схемы. |
| `processed_at` | `TIMESTAMPTZ` | default now() | Время, когда потребитель закончил обработку события. |

### `ticket_recipients`

Локальная проекция routing ticket-related events to recipients.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `ticket_id` | `UUID` | PK | Логическая ссылка на Ticket Service либо локальный FK внутри Ticket domain. |
| `user_id` | `UUID` | NULL | Ticket владелец/текущий user recipient. |
| `department_id` | `UUID` | NULL | Department dimension. |
| `brigade_id` | `UUID` | NULL | Assigned brigade. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Замечания**

Это проекция, а не Источник истины Ticket. Она нужна Notification, чтобы не вызывать Ticket/Profile/Brigade синхронно на каждый incoming event.

### Почему модель сделана именно так

Notification отделена от Delivery: одно логическое сообщение может иметь несколько физических каналов и retries.

Логические UUID другого сервиса не превращаются в cross-service FK: такая целостность проверяется доменным вызовом, событием или reconciliation.

## 6. Машины состояний

Delivery: `PENDING -> PROCESSING -> SENT`; temporary failure -> FAILED -> PROCESSING; после 8 attempts -> DEAD. Stale PROCESSING lock >5m recoverable.

### Связанные flow-схемы

- [`notification-business-logic.eraserdiagram`](../diagrams/notification-business-logic.eraserdiagram)

## 7. Полная бизнес-логика

### 7.1. Все операции текущего Service layer

| Операция | Назначение | Проверки | Изменения / эффекты |
|---|---|---|---|
| `Consume` | Применение event | identity/type/payload | projection/inbox/read model |
| `List` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `MarkRead` | Доменный transition | текущее состояние + auth | status/история/outbox/побочные эффекты |
| `MarkAllRead` | Доменный transition | текущее состояние + auth | status/история/outbox/побочные эффекты |
| `GetPreferences` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `SavePreferences` | Изменение состояния | текущая сущность + auth + доменные проверки | UPDATE/история/outbox/derived effects |
| `RegisterDevice` | Создание сущности/факта | validation, auth, uniqueness/текущее состояние | локальная запись; история/outbox/derived effects где предусмотрено |
| `DeleteDevice` | Удаление/деактивация | auth + protective invariants | локальное удаление/изменение состояния + cleanup/event |
| `UpsertTemplate` | Создание сущности/факта | validation, auth, uniqueness/текущее состояние | локальная запись; история/outbox/derived effects где предусмотрено |
| `ListTemplates` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `ListDeliveries` | Чтение/выборка | ID/filter + access область доступа | только чтение |

Notification Service превращает доменные события в долговечные уведомления и отдельные попытки доставки по каналам.

### Фильтрация событий

`Consume` игнорирует событие, если `isUserFacingEvent(type)==false`. Технические события не должны автоматически превращаться в пользовательские уведомления.

### Поиск получателей

`ResolveRecipients` собирает UUID из `user_id`, `owner_user_id`, `assigned_user_id`. Для Ticket дополнительно поддерживается `ticket_recipients` projection: на `tickets.events.v1` сохраняются владелец/department/brigade identifiers, чтобы последующие события с неполным payload всё равно могли найти владельца Ticket.

Получатели дедуплицируются до создания notifications.

### Durable notification + deliveries

`Repository.Dispatch` выполняется одной PostgreSQL transaction:
1. event → `event_inbox ON CONFLICT DO NOTHING`;
2. duplicate event не создаёт повторные уведомления;
3. для каждого recipient загружаются preferences;
4. при отсутствии preferences default: IN_APP/PUSH/EMAIL включены;
5. рендерится template;
6. `notifications` создаётся с unique `(event_id,user_id)`;
7. по preferences создаются `deliveries`;
8. PUSH создаётся для всех active device tokens;
9. transaction commit.

После commit Service best-effort публикует уведомление в Redis Pub/Sub. Ошибка live publish не откатывает PostgreSQL.

### Шаблоны

Template ищется по `(event_type, channel, active)`. Если шаблон не найден, резервное значение использует event type как заголовок и простое тело. `{{key}}` заменяется только строковыми значениями payload.

### Минимизация данных

`safeData` переносит только identifiers `ticket_id`, `ticket_sla_id`, `department_id`, `status`, `event_type`. Полный Kafka payload не копируется в пользовательское data.

### Фоновая доставка

`ClaimDelivery` выбирает:
- `PENDING/FAILED`, у которых наступил `next_attempt_at`;
- либо зависший `PROCESSING` с lock старше 5 минут;
- только `attempts < 8`;
- через `FOR UPDATE SKIP LOCKED`.

После claim status → `PROCESSING`, attempts увеличивается.

Успех:
- `SENT`;
- provider id;
- очистка error/lock.

Ошибка:
- `FAILED`, пока attempts < 8;
- `DEAD` после восьмой попытки;
- backoff = `2^min(attempts,8)` секунд.

Permanent PUSH failure деактивирует device token.

### Kafka consumer и DLQ

Consumer использует manual commit. Invalid JSON, отсутствующий `event_type` либо ошибка `Consume` отправляют original message в `<topic>.dlq` с headers error/original topic/partition/offset. После успешной DLQ publication исходный offset commit-ится. Poison message не блокирует partition бесконечно.

[Диаграмма вынесена в отдельный `.eraserdiagram`; см. разделы 18–19.]

### WebSocket

Redis Pub/Sub — только live transport. PostgreSQL — source of truth. После reconnect клиент может восстановить всё через `List`; `MarkRead/MarkAllRead` меняют durable state.

### Ключевые инварианты

- один `(event_id,user_id)` → максимум одно notification;
- duplicate event не применяется повторно;
- live failure не теряет durable notification;
- один delivery claim-ится одним worker;
- максимум 8 attempts;
- permanent invalid PUSH token деактивируется;
- DLQ позволяет consumer продолжить работу после poison message.

## 8. Авторизация

User operations: self либо admin. Template management и delivery diagnostics — admin. Consume/delivery worker — internal.

Gateway-auth не заменяет доменные проверки: владелецship, Department/Brigade область доступа и текущее состояние проверяются там, где сервис владеет моделью.

## 9. Транзакционные границы

Dispatch event -> inbox + notification + deliveries одной DB transaction; Redis live publish после commit best-effort.

ACID заканчивается на локальном хранилище сервиса. gRPC/Kafka/S3/SMTP вызовы не являются частью PostgreSQL transaction.

## 10. Конкурентный доступ

`FOR UPDATE SKIP LOCKED` claim; unique event/user и inbox защищают duplicates.

## 11. Идемпотентность

`event_inbox` + unique `(event_id,user_id)` + delivery unique constraints.

## 12. Kafka

**Получает:** user-facing domain topics; poison/invalid -> `<topic>.dlq`.

Собственный основной producer отсутствует.

## 13. Фоновые обработчики

Kafka consumer workers и delivery worker раз в секунду.

## 14. Внешние зависимости

PostgreSQL; Redis Pub/Sub; Kafka; SMTP; FCM; optional SMS.

## 15. Работа при отказах

**Redis down**  
Durable PostgreSQL notification создаётся, live WebSocket fan-out временно теряется; client восстановится через List.

**FCM/SMTP down**  
Delivery остаётся retryable; core consume не должен откатывать notification.

**Invalid device token**  
Deactivate device, не повторная попытка бесконечно.

**Duplicate Kafka message**  
Inbox/unique constraint → no duplicate notification.

**Template malformed/missing**  
Нужен controlled резервное значение или DEAD/error state, а не panic потребитель group.

## 16. Инварианты

- один event/user -> одно notification;
- DB durable, Redis live;
- delivery claim одного worker;
- max 8 attempts.

## 17. Особые случаи

Template резервное значение; safeData копирует только whitelist identifiers; permanent PUSH error деактивирует token.

## 18. Sequence diagrams

Eraser DSL не встраивается в Markdown fenced-code, потому что Git Sync показывает такой блок как обычный код. Используются отдельные `.eraserdiagram`:

- [`notification-business-logic.eraserdiagram`](../diagrams/notification-business-logic.eraserdiagram)
- [`notification-sequence-2.eraserdiagram`](../diagrams/notification-sequence-2.eraserdiagram)
- [`notification-sequence.eraserdiagram`](../diagrams/notification-sequence.eraserdiagram)

## 19. ERD

- [`notification-erd.eraserdiagram`](../diagrams/notification-erd.eraserdiagram) — редактируемая ERD.

Полный список таблиц, полей, ограничений и индексов остаётся в разделе 5.

## 20. Известные ограничения реализации

- Processing errors идут прямо в DLQ, без многоступенчатого retry topic.
- Redis Pub/Sub не durable.
- SMTP path требует production provider/observability.

---

[К индексу сервисов](README.md) · [Индекс бизнес-логики](../reference/business-logic-index.md) · [Владение данными](../reference/data-владелецship.md)

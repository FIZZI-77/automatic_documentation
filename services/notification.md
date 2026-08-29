# Notification Service — Подробное устройство

> **Источник истины:** `test` @ `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница сверена с текущими моделями, сервисной логикой, репозиториями данных, миграциями и фактической конфигурацией зависимостей при запуске.


## Структура исходного кода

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

## 1. Назначение и зона ответственности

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

## 2. Архитектура

```text
Kafka domain events
        |
        v
Notification Consumer
        |
        +--> Inbox dedup
        +--> Recipient projection
        +--> Templates / Preferences
        |
        v
PostgreSQL durable notification
        |
        +--> Redis Pub/Sub --> Gateway WebSocket
        |
        +--> Delivery queue --> FCM / SMTP / SMS
```

## 3. Модель данных

```entity-relationship-diagram
notation crows-feet
typeface clean
notification_preferences [icon: settings, color: blue] {
  user_id uuid pk
  in_app_enabled bool
  push_enabled bool
  email_enabled bool
  sms_enabled bool
  email text
  phone text
  updated_at timestamptz
}
devices [icon: smartphone, color: purple] {
  id uuid pk
  user_id uuid
  token text unique
  platform text
  active bool
}
notification_templates [icon: file-text, color: orange] {
  id uuid pk
  event_type text
  channel text
  subject text
  body text
  active bool
}
notifications [icon: bell, color: blue] {
  id uuid pk
  event_id text
  user_id uuid
  event_type text
  title text
  body text
  data jsonb
  read bool
  read_at timestamptz
}
deliveries [icon: send, color: green] {
  id uuid pk
  notification_id uuid fk
  channel text
  recipient text
  status text
  attempts int
  next_attempt_at timestamptz
  last_error text
}
event_inbox [icon: inbox, color: gray] {
  event_id text pk
  event_type text
  topic text
  payload jsonb
}
ticket_recipients [icon: users, color: purple] {
  ticket_id uuid pk
  user_id uuid
  department_id uuid
  brigade_id uuid
}
notifications.id < deliveries.notification_id
```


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

Durable user-facing notification. Это Источник истины для unread/history.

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
| `user_id` | `UUID` | NULL | Ticket owner/current user recipient. |
| `department_id` | `UUID` | NULL | Department dimension. |
| `brigade_id` | `UUID` | NULL | Assigned brigade. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Замечания**

Это проекция, а не Источник истины Ticket. Она нужна Notification, чтобы не вызывать Ticket/Profile/Brigade синхронно на каждый incoming event.


## 4. Методы сервиса

| Метод | Назначение |
| --- | --- |
| `Consume` | Дедуплицирует domain event, обновляет проекции, создаёт Надёжно сохраняемые уведомления/deliveries. |
| `List` | Возвращает user inbox, total/unread counts. |
| `MarkRead` | Read state одной notification. |
| `MarkAllRead` | Массово помечает inbox прочитанным. |
| `GetPreferences` / `SavePreferences` | User channel preferences. |
| `RegisterDevice` / `DeleteDevice` | Push endpoint жизненный цикл. |
| `UpsertTemplate` / `ListTemplates` | Административное управление templates. |
| `ListDeliveries` | Диагностика physical channel deliveries. |


## 5. Приём событий

```sequence-diagram
typeface clean
autoNumber on
Kafka [icon: kafka] --> Notification [icon: bell]: domain event
Notification > PostgreSQL [icon: postgresql]: check event_inbox
Notification > Notification: resolve recipients + template + preferences
Notification > PostgreSQL: BEGIN
Notification > PostgreSQL: INSERT durable notifications
Notification > PostgreSQL: INSERT deliveries per enabled channel
Notification > PostgreSQL: INSERT inbox event
Notification > PostgreSQL: COMMIT
Notification > Redis [icon: redis]: Pub/Sub live notification
Notification > Gateway [icon: gateway]: subscriber receives live payload
Gateway > Browser [icon: monitor]: WebSocket push
```


Дедупликация реализована на двух уровнях:
- `event_inbox.event_id`;
- `notifications UNIQUE(event_id,user_id)`.

Это полезно, потому что event может приводить к нескольким recipients, но один recipient не должен получить duplicate Надёжно сохраняемые уведомления.

## 6. Фоновый обработчик доставки

```sequence-diagram
typeface clean
autoNumber on
Worker [icon: send] > PostgreSQL [icon: postgresql]: claim due PENDING/RETRY deliveries
alt [label: PUSH] {
  Worker > FCM [icon: firebase]: HTTP v1 push
}
else [label: EMAIL] {
  Worker > SMTP [icon: mail]: send
}
else [label: SMS adapter] {
  Worker > SMSProvider [icon: message-square]: send
}
alt [label: success] {
  Worker > PostgreSQL: status=SENT + provider_id
}
else [label: transient failure] {
  Worker > PostgreSQL: attempts++, exponential next_attempt_at
}
else [label: attempts >= 8] {
  Worker > PostgreSQL: status=DEAD
}
```


README фиксирует:
- exponential backoff;
- после восьми неудачных attempts delivery становится `DEAD`;
- invalid FCM token автоматически деактивируется.

Это означает, что domain event processing не должен блокироваться ожиданием внешнего provider.

## 7. Семантика WebSocket

Gateway endpoint:

```text
GET /notifications/ws
```

Live notification приходит через Redis Pub/Sub.

Но Redis Pub/Sub **не durable**. Если browser disconnected, сообщение не «ждёт» его в Redis.

Поэтому после reconnect client должен выполнять:

```text
POST /notifications/list
```

и восстанавливать missed messages из PostgreSQL.

## 8. Минимизация данных

Push data должны содержать только non-sensitive identifiers, например `ticket_id`. Full personal/доменные данные не следует отправлять в FCM payload:
- provider является внешней стороной;
- lock-screen notification может быть видна третьим лицам;
- push payload может логироваться SDK/provider-ом.

## 9. Подписки на topics

Configuration содержит multiple domain topics, включая tickets/SLA/dispatch/departments/brigades/locations/routing/files/reports.

Но topic presence не означает, что производитель уже существует. На текущем code:
- Dispatch производитель не подтверждён;
- File Service Kafka не использует.

Notification должен gracefully tolerate отсутствие events из пока неактивных integrations.

## 10. Проекция получателей

`ticket_recipients` уменьшает synchronous coupling. Notification может определить, кого уведомить, на основе событий и локального snapshot, не вызывая Ticket/Brigade/Profile во время каждого Consume.

Это делает потребитель path:
- быстрее;
- устойчивее к partial outages;
- replayable.

## 11. Семантика пользовательских настроек

Preferences определяют delivery channels, но не обязательно удаляют саму business notification. Правильная модель:
- in-app source может быть сохранён;
- отдельные channel deliveries создаются только если enabled.

Для critical system notifications policy может отдельно определять channels, которые нельзя полностью отключить.

## Полная бизнес-логика и инварианты

Notification Service превращает доменные события в долговечные уведомления и отдельные попытки доставки по каналам.

### Фильтрация событий

`Consume` игнорирует событие, если `isUserFacingEvent(type)==false`. Технические события не должны автоматически превращаться в пользовательские уведомления.

### Поиск получателей

`ResolveRecipients` собирает UUID из `user_id`, `owner_user_id`, `assigned_user_id`. Для Ticket дополнительно поддерживается `ticket_recipients` projection: на `tickets.events.v1` сохраняются owner/department/brigade identifiers, чтобы последующие события с неполным payload всё равно могли найти владельца Ticket.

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

Template ищется по `(event_type, channel, active)`. Если шаблон не найден, fallback использует event type как заголовок и простое тело. `{{key}}` заменяется только строковыми значениями payload.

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

```sequence-diagram
typeface clean
autoNumber on
Kafka [icon: kafka] > Consumer [icon: inbox]: FetchMessage
Consumer > Notification [icon: bell]: Consume
Notification > PostgreSQL [icon: postgresql]: inbox + recipients + notification + deliveries
Notification --> Redis [icon: database]: live publish
Worker [icon: repeat] > PostgreSQL: ClaimDelivery SKIP LOCKED
Worker > Provider [icon: send]: EMAIL/PUSH/IN_APP
alt [label: success] {
  Worker > PostgreSQL: SENT
}
else [label: temporary failure] {
  Worker > PostgreSQL: FAILED + backoff
}
else [label: attempts >= 8] {
  Worker > PostgreSQL: DEAD
}
```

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

## 12. Сценарии отказов

**Redis down**  
Durable PostgreSQL notification создаётся, live WebSocket fan-out временно теряется; client восстановится через List.

**FCM/SMTP down**  
Delivery остаётся retryable; core consume не должен откатывать notification.

**Invalid device token**  
Deactivate device, не повторная попытка бесконечно.

**Duplicate Kafka message**  
Inbox/unique constraint → no duplicate notification.

**Template malformed/missing**  
Нужен controlled fallback или DEAD/error state, а не panic потребитель group.

## 13. Связанные разделы

- [SLA](sla.md)
- [Ticket](ticket.md)
- [Архитектура Redis](../data-platform/redis.md)
- [Kafka architecture](../architecture/kafka-event-architecture.md)


---

## Исходники диаграмм

Эти же диаграммы сохранены отдельно в `.eraserdiagram`, чтобы их можно было редактировать как diagram-as-code:

- [`notification-erd.eraserdiagram`](../diagrams/notification-erd.eraserdiagram)
- [`notification-sequence-2.eraserdiagram`](../diagrams/notification-sequence-2.eraserdiagram)
- [`notification-sequence.eraserdiagram`](../diagrams/notification-sequence.eraserdiagram)

## Дополнительная схема бизнес-логики

- [`notification-business-logic.eraserdiagram`](../diagrams/notification-business-logic.eraserdiagram) — основная схема бизнес-процесса.

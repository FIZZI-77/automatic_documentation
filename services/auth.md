# Auth Service — Detailed Design

> **Source of truth:** `test` @ `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница сверена с текущими models/service/repository/migrations и runtime wiring.


## Source layout

Основные source-of-truth файлы этого bounded context:

```text
Auth_Service/
├── models/                 domain structures, enums, input/result DTO
├── src/core/service/       business/application logic
├── src/core/repository/    persistence queries and transactional operations
├── src/core/handler/       gRPC transport mapping (если выделен отдельной папкой)
├── src/cmd/server/         bootstrap, dependencies, workers/consumers
└── scheme/                 SQL/ClickHouse migrations
```

При расхождении старого README с реализацией приоритет имеют `models`, `src/core/service`, runtime wiring в `src/cmd/server` и `scheme`.

## 1. Назначение и bounded context

Auth Service — единственный владелец identity/security state. Его граница намеренно отделена от Profile: Auth знает про credentials, роли, sessions и token lifecycle, но не должен хранить рабочие должности, бригады, адреса заявок и прочую предметную модель.

**Что принадлежит Auth**
- account identity: email/username;
- password hash;
- account active/email-verified state;
- roles;
- sessions;
- access JWT issuance;
- refresh-token rotation;
- verification/reset one-time tokens;
- signing/JWKS boundary;
- authentication events.

**Что не принадлежит Auth**
- ФИО/телефон/рабочий профиль — [Profile Service](profile.md);
- department membership — Profile/Department;
- authorization rules конкретного домена — соответствующий domain service.

## 2. Внутреннее строение

Фактическая структура следует layered design:

```text
gRPC Handler
   ↓ protobuf ↔ domain DTO mapping
Service layer
   ↓ business/security rules
Repository / Tx repository
   ↓
PostgreSQL
```

Cross-cutting components:
- mail service для verification/reset;
- JWT signer/JWKS;
- idempotency support;
- Transactional Outbox relay;
- request-id/logging/telemetry;
- graceful shutdown.

## 3. Domain model

Основные Go-модели: `User`, `Session`, `RefreshToken`, `OneTimeToken`, `UserAuthInfo`.  
`RegisterInput/LoginInput/...` являются application-command DTO, а не DB entities.

Token types:

```text
email_verification
password_reset
```

Access token не хранится в PostgreSQL. Он проверяется криптографически. Stateful security state находится в sessions/refresh token records.

## 4. Database model

```entity-relationship-diagram
notation crows-feet
typeface clean
users [icon: user, color: blue] {
  id uuid pk
  email varchar unique
  username varchar unique
  password_hash text
  email_verified bool
  is_active bool
  created_at timestamptz
  updated_at timestamptz
}
sessions [icon: monitor, color: blue] {
  id uuid pk
  user_id uuid fk
  client_id varchar
  ip inet
  user_agent text
  is_revoked bool
  expires_at timestamptz
}
refresh_tokens [icon: key, color: orange] {
  id uuid pk
  user_id uuid fk
  session_id uuid fk
  token_hash text unique
  is_revoked bool
  used_at timestamptz
  replaced_by_token_id uuid
  expires_at timestamptz
}
roles [icon: shield, color: purple] {
  id uuid pk
  name varchar unique
  description text
}
user_roles {
  user_id uuid pk
  role_id uuid pk
  assigned_at timestamptz
}
one_time_tokens [icon: key-round, color: orange] {
  id uuid pk
  user_id uuid fk
  token_hash text unique
  type varchar
  expires_at timestamptz
  used_at timestamptz
}
outbox_events [icon: send, color: green] {
  id uuid pk
  aggregate_id uuid
  event_type varchar
  payload jsonb
  status varchar
}
users.id < sessions.user_id
users.id < refresh_tokens.user_id
sessions.id < refresh_tokens.session_id
users.id < user_roles.user_id
roles.id < user_roles.role_id
users.id < one_time_tokens.user_id
```


### `users`

Корневая таблица учётных записей Auth Service.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, `gen_random_uuid()` | Стабильный ID пользователя, который передаётся в остальные сервисы как logical reference. |
| `email` | `VARCHAR(255)` | NOT NULL, UNIQUE | Логин/канал связи пользователя; uniqueness обеспечивает одну учётную запись на email. |
| `username` | `VARCHAR(100)` | NOT NULL, UNIQUE | Человекочитаемое имя учётной записи. |
| `password_hash` | `TEXT` | NOT NULL | bcrypt hash пароля. Raw password никогда не сохраняется. |
| `email_verified` | `BOOLEAN` | NOT NULL, default `false` | Флаг завершённого email verification flow. |
| `is_active` | `BOOLEAN` | NOT NULL, default `true` | Глобально отключает возможность аутентификации без удаления account history. |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, default `now()` | Время создания записи; используется для аудита, сортировки и retention/query patterns. |
| `updated_at` | `TIMESTAMPTZ` | NOT NULL, default `now()` | Время последнего изменения записи. |

### `sessions`

Отдельная server-side сущность входа с конкретного клиента/устройства.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, `gen_random_uuid()` | Session ID попадает в access-token claims и связывает refresh tokens с конкретным login. |
| `user_id` | `UUID` | FK → `users.id`, ON DELETE CASCADE | Логический/локальный идентификатор пользователя; если FK не объявлен, владелец пользователя находится в Auth Service. |
| `client_id` | `VARCHAR(100)` | NOT NULL | Логический ID клиента/device/application; позволяет различать параллельные sessions. |
| `ip` | `INET` | NULL | IP при входе/refresh; полезен для security audit. |
| `user_agent` | `TEXT` | NULL | User-Agent клиента. |
| `is_revoked` | `BOOLEAN` | NOT NULL, default `false` | Soft revoke вместо физического удаления. |
| `revoked_at` | `TIMESTAMPTZ` | NULL | Когда session была отозвана. |
| `expires_at` | `TIMESTAMPTZ` | NOT NULL | Server-side срок жизни session. |
| `last_seen_at` | `TIMESTAMPTZ` | NULL | Последняя подтверждённая активность/refresh. |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, default `now()` | Время создания записи; используется для аудита, сортировки и retention/query patterns. |

**Индексы и query patterns**

- `idx_sessions_user_id` — быстрый поиск всех sessions пользователя для logout-all.
- `idx_sessions_client_id` — поиск/диагностика session по client.
- `idx_sessions_is_revoked` и `idx_sessions_expires_at` — cleanup и проверки active state.

### `refresh_tokens`

Хранит только hash refresh token и rotation chain.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, `gen_random_uuid()` | Primary key сущности. |
| `user_id` | `UUID` | FK → `users.id`, CASCADE | Логический/локальный идентификатор пользователя; если FK не объявлен, владелец пользователя находится в Auth Service. |
| `session_id` | `UUID` | FK → `sessions.id`, CASCADE | Жёстко привязывает refresh token к session. |
| `token_hash` | `TEXT` | NOT NULL, UNIQUE | Hash opaque refresh token; утечка DB не раскрывает usable raw token. |
| `is_revoked` | `BOOLEAN` | NOT NULL, default `false` | Булевый флаг состояния/поведения. |
| `revoked_at` | `TIMESTAMPTZ` | NULL | Timestamp доменного события/изменения состояния. |
| `expires_at` | `TIMESTAMPTZ` | NOT NULL | Время истечения срока действия записи/токена/резерва. |
| `used_at` | `TIMESTAMPTZ` | NULL | Отмечает уже использованный token и помогает обнаружить replay. |
| `replaced_by_token_id` | `UUID` | self FK → `refresh_tokens.id`, SET NULL | Связывает старый token с новым при rotation. |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, default `now()` | Время создания записи; используется для аудита, сортировки и retention/query patterns. |

### `roles`

Справочник системных ролей.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, `gen_random_uuid()` | Primary key сущности. |
| `name` | `VARCHAR(50)` | NOT NULL, UNIQUE | Стабильный role code, попадающий в JWT/actor context. |
| `description` | `TEXT` | NULL | Описание назначения роли. |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, default `now()` | Время создания записи; используется для аудита, сортировки и retention/query patterns. |

### `user_roles`

Many-to-many связь account ↔ role.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `user_id` | `UUID` | PK(part), FK → `users.id`, CASCADE | Логический/локальный идентификатор пользователя; если FK не объявлен, владелец пользователя находится в Auth Service. |
| `role_id` | `UUID` | PK(part), FK → `roles.id`, CASCADE | Идентификатор связанной сущности. |
| `assigned_at` | `TIMESTAMPTZ` | NOT NULL, default `now()` | Когда роль была назначена. |

### `one_time_tokens`

Одноразовые токены email verification/password reset.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, `gen_random_uuid()` | Primary key сущности. |
| `user_id` | `UUID` | FK → `users.id`, CASCADE | Логический/локальный идентификатор пользователя; если FK не объявлен, владелец пользователя находится в Auth Service. |
| `token_hash` | `TEXT` | NOT NULL, UNIQUE | В БД хранится только hash opaque token. |
| `type` | `VARCHAR(64)` | NOT NULL | `email_verification` или `password_reset`. |
| `expires_at` | `TIMESTAMPTZ` | NOT NULL | Время истечения срока действия записи/токена/резерва. |
| `used_at` | `TIMESTAMPTZ` | NULL | Non-null означает, что token больше нельзя применить. |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, default `now()` | Время создания записи; используется для аудита, сортировки и retention/query patterns. |

**Индексы и query patterns**

- `idx_one_time_tokens_user_id` — invalidate/search tokens пользователя.
- `idx_one_time_tokens_type` — выборка по назначению.
- `idx_one_time_tokens_expires_at` — expiry cleanup.

### `signing_keys`

Историческая/ротационная модель JWT signing keys.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, `gen_random_uuid()` | Primary key сущности. |
| `kid` | `VARCHAR(100)` | NOT NULL, UNIQUE | JWT Key ID для выбора public key/JWKS. |
| `algorithm` | `VARCHAR(20)` | NOT NULL | Алгоритм подписи. |
| `public_key_pem` | `TEXT` | NOT NULL | Публичная часть ключа. |
| `private_key_pem` | `TEXT` | NOT NULL | Приватная часть signing key. Это чувствительные данные. |
| `is_active` | `BOOLEAN` | NOT NULL, default `false` | Какой ключ используется для новых JWT. |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, default `now()` | Время создания записи; используется для аудита, сортировки и retention/query patterns. |
| `expires_at` | `TIMESTAMPTZ` | NULL | Окончание жизненного цикла ключа. |

**Индексы и query patterns**

- `idx_signing_keys_is_active` — быстрый выбор active key.

**Замечания**

В текущем Kubernetes deployment JWT private/public PEM также передаются через Secrets. Таблица signing keys показывает предусмотренную модель key rotation, но фактический runtime path следует сверять с текущей конфигурацией Auth.

### `outbox_events`

Transactional Outbox для надёжной публикации auth domain events.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `aggregate_type` | `VARCHAR(100)` | NOT NULL | Тип aggregate, например user/session. |
| `aggregate_id` | `UUID` | NOT NULL | ID aggregate. |
| `event_type` | `VARCHAR(100)` | NOT NULL | Тип доменного/интеграционного события. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять event contract без жёсткой табличной схемы. |
| `status` | `VARCHAR(50)` | default `PENDING`, CHECK | `PENDING \| PROCESSING \| SENT \| FAILED`. |
| `attempts` | `INT` | default `0` | Количество попыток обработки/доставки; используется retry/backoff логикой. |
| `last_error` | `TEXT` | NULL | Последняя техническая ошибка; нужна для диагностики и retry policy. |
| `next_attempt_at` | `TIMESTAMP` | default `now()` | Не раньше какого момента worker может повторить обработку. |
| `locked_at` | `TIMESTAMP` | NULL | Время захвата записи worker-ом; помогает координировать конкурентных consumers/workers. |
| `created_at` | `TIMESTAMP` | default `now()` | Время создания записи; используется для аудита, сортировки и retention/query patterns. |
| `sent_at` | `TIMESTAMP` | NULL | Время успешной публикации/доставки. |

**Индексы и query patterns**

- `outbox_events_retry_idx(status,next_attempt_at,created_at)` — worker queue.
- `idx_outbox_events_aggregate_id` — поиск событий aggregate.
- `idx_outbox_events_event_type` — диагностика/операционные выборки.

### `idempotency_keys`

Сохраняет состояние idempotent write request.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, `gen_random_uuid()` | Primary key сущности. |
| `actor_key` | `VARCHAR(128)` | NOT NULL, default `''` | Стабильный ключ инициатора для scope идемпотентности. |
| `operation` | `VARCHAR(100)` | NOT NULL | Имя бизнес-операции, к которой относится idempotency key. |
| `idempotency_key` | `VARCHAR(128)` | NOT NULL | Ключ повтора запроса, присланный caller-ом. |
| `request_hash` | `VARCHAR(128)` | NOT NULL | Hash нормализованного запроса; позволяет обнаружить повторное использование ключа с другим payload. |
| `status` | `VARCHAR(32)` | default `PROCESSING`, CHECK | `PROCESSING \| COMPLETED \| FAILED`. |
| `response` | `JSONB` | NULL | Сохранённый результат завершённой идемпотентной операции. |
| `error` | `TEXT` | NULL | Сохранённая ошибка операции или генерации. |
| `resource_type` | `VARCHAR(100)` | NULL | Тип созданного/изменённого ресурса. |
| `resource_id` | `UUID` | NULL | ID созданного/изменённого ресурса. |
| `created_at` | `TIMESTAMP` | default `now()` | Время создания записи; используется для аудита, сортировки и retention/query patterns. |
| `updated_at` | `TIMESTAMP` | default `now()` | Время последнего изменения записи. |
| `expires_at` | `TIMESTAMP` | default `now()+24h` | Время истечения срока действия записи/токена/резерва. |

**Индексы и query patterns**

- UNIQUE `(actor_key, operation, idempotency_key)` — одна операция на key в actor scope.
- `expires_at` — cleanup старых результатов.
- `status` — polling/recovery зависших PROCESSING записей.


## 5. Service methods

| Метод | Назначение | Ключевые side effects |
| --- | --- | --- |
| `Register` | Создаёт account после validation/uniqueness/password hashing. | `users`; verification token/mail; domain event. |
| `Login` | Проверяет credentials и создаёт отдельную session. | `sessions`, `refresh_tokens`, access JWT. |
| `Refresh` | Выполняет refresh-token rotation. | Отзывает/помечает old token, создаёт новый token pair. |
| `Logout` | Отзывает одну session. | Session + все её refresh tokens становятся revoked. |
| `LogoutAll` | Отзывает все sessions пользователя. | Массовая invalidation refresh/session state. |
| `GetUserAuthInfo` | Возвращает identity read model. | Чтение user + roles/permissions. |
| `GetJWKS` | Отдаёт публичный key material. | Не раскрывает private key. |
| `ChangePassword` | Проверяет old password и меняет bcrypt hash. | Может инвалидировать current/all sessions. |
| `SendVerification` | Выпускает новый verification token. | Инвалидирует старые usable tokens; отправляет email. |
| `VerifyEmail` | Поглощает one-time token. | `email_verified=true`, token `used_at`. |
| `RequestPasswordReset` | Создаёт password-reset token. | Email dispatch; anti-enumeration semantics должны сохраняться. |
| `ResetPassword` | Меняет пароль по reset token. | Отзывает все sessions/refresh tokens. |


## 6. Login flow

```sequence-diagram
typeface clean
autoNumber on
Client [icon: user] > Gateway [icon: gateway]: POST /auth/login
Gateway > Auth [icon: server]: Login(email,password,client metadata)
Auth > PostgreSQL [icon: postgresql]: Load user + roles
Auth > Auth: bcrypt.CompareHashAndPassword
Auth > PostgreSQL: Create session
Auth > Auth: Sign RSA access JWT
Auth > Auth: Generate opaque refresh token
Auth > PostgreSQL: Store refresh token hash
Auth > Gateway: access + refresh + session_id
Gateway > Client: tokens
```


Главная причина хранить session отдельно от refresh token — возможность отозвать конкретное устройство, вести lifecycle client login и связывать цепочку rotation с одной server-side security boundary.

## 7. Refresh-token rotation

```sequence-diagram
typeface clean
autoNumber on
Client > Gateway: POST /auth/refresh
Gateway > Auth: Refresh(raw refresh token)
Auth > Auth: Hash supplied token
Auth > PostgreSQL: Find refresh token + session
alt [label: token/session valid] {
  Auth > PostgreSQL: Mark old token used/revoked
  Auth > Auth: Generate new token pair
  Auth > PostgreSQL: Store new refresh hash + replacement chain
  Auth > Gateway: New access + refresh
}
else [label: expired/revoked/replayed] {
  Auth > Gateway: Unauthenticated / invalid token
}
```


`used_at` + `replaced_by_token_id` позволяют отличить нормальную rotation от повторного использования старого token. Это значительно сильнее простой модели «долгоживущий refresh token без состояния».

## 8. JWT/JWKS security model

- private RSA key принадлежит Auth;
- API Gateway не должен иметь private key;
- Gateway локально проверяет access token public key;
- в JWT передаются user/session/roles и стандартные claims;
- downstream сервисы получают actor context после Gateway validation;
- sensitive operations всё равно обязаны выполнять собственные role/domain checks.

## 9. Idempotency

Write operation может быть обёрнута ключом `(actor_key, operation, idempotency_key)`. `request_hash` защищает от опасного случая, когда caller повторно использует тот же key для другого payload. Завершённый result можно вернуть повторно без второго side effect.

## 10. Events and consistency

Auth пишет domain mutation и `outbox_events` в одной PostgreSQL transaction, после чего relay публикует в Kafka topic `auth.events.v1`.

Это даёт **at-least-once delivery** на границе producer → Kafka. Consumers должны оставаться idempotent.

## 11. Security and failure considerations

- Raw password, raw refresh/reset/verification token нельзя логировать.
- Refresh token хранится только как hash.
- Logout не требует физического удаления security history.
- Password reset должен revoke все sessions, потому что считается recovery event.
- Failed mail delivery не должен приводить к сохранению raw token.
- Cleanup jobs должны удалять expired idempotency/one-time/session records с учётом audit policy.
- Таблица `signing_keys` содержит private PEM и потому требует особенно строгого доступа, если реально используется runtime-ом.

## 12. Related

- [Ingress & API Gateway](../architecture/ingress-api-gateway.md)
- [Profile Service](profile.md)
- [Kafka architecture](../architecture/kafka-event-architecture.md)
- [Security architecture](../architecture/security.md)


---

## Diagram source files

Эти же диаграммы сохранены отдельно в `.eraserdiagram`, чтобы их можно было редактировать как diagram-as-code:

- [`auth-erd.eraserdiagram`](../diagrams/auth-erd.eraserdiagram)
- [`auth-sequence-2.eraserdiagram`](../diagrams/auth-sequence-2.eraserdiagram)
- [`auth-sequence.eraserdiagram`](../diagrams/auth-sequence.eraserdiagram)

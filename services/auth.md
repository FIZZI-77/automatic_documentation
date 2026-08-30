# Auth Service — подробная документация

> **Источник истины:** `automatic_system`, ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница построена по текущим models, service/repository, handlers, workers/consumers и migrations.

## 1. Назначение сервиса

Auth Service — единственный владелец состояния идентификации и безопасности. Его граница намеренно отделена от Profile: Auth знает про учётные данные, роли, sessions и жизненный цикл токенов, но не должен хранить рабочие должности, бригады, адреса заявок и прочую предметную модель.

**Что принадлежит Auth**
- идентификационные данные учётной записи: email/username;
- хеш пароля;
- состояние активности учётной записи и подтверждения email;
- роли;
- сессии;
- выпуск access JWT;
- ротация refresh token;
- одноразовые токены подтверждения и сброса пароля;
- ключи подписи и JWKS;
- события аутентификации.

**Что не принадлежит Auth**
- ФИО/телефон/рабочий профиль — [Profile Service](profile.md);
- принадлежность к подразделению — Profile/Department;
- правила авторизации конкретного домена — соответствующий доменный сервис.

## 2. Границы ответственности

**Владеет:** учётными записями, password hashes, ролями, sessions, refresh tokens, one-time tokens, signing/JWKS material и auth events.

**Не владеет:** UserProfile/WorkProfile, Department, Brigade, Ticket. Создание Profile при регистрации — внешний обязательный шаг, а не перенос владения.

## 3. Внутреннее устройство

Основные файлы, определяющие реализацию этого доменного контекста:

```text
Auth_Service/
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

Основные Go-модели: `User`, `Session`, `RefreshToken`, `OneTimeToken`, `UserAuthInfo`.  
`RegisterInput/LoginInput/...` являются DTO прикладных команд, а не сущности БД.

Типы одноразовых токенов:

```text
email_verification
password_reset
```

Access token не хранится в PostgreSQL. Он проверяется криптографически. Stateful security state находится в sessions/refresh token records.

## 5. База данных

[Диаграмма вынесена в отдельный `.eraserdiagram`; см. разделы 18–19.]


### `users`

Корневая таблица учётных записей Auth Service.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, `gen_random_uuid()` | Стабильный ID пользователя, который передаётся в остальные сервисы как Логическая ссылка. |
| `email` | `VARCHAR(255)` | NOT NULL, UNIQUE | Логин/канал связи пользователя; uniqueness обеспечивает одну учётную запись на email. |
| `username` | `VARCHAR(100)` | NOT NULL, UNIQUE | Человекочитаемое имя учётной записи. |
| `password_hash` | `TEXT` | NOT NULL | bcrypt hash пароля. Raw password никогда не сохраняется. |
| `email_verified` | `BOOLEAN` | NOT NULL, default `false` | Флаг завершённого email verification flow. |
| `is_active` | `BOOLEAN` | NOT NULL, default `true` | Глобально отключает возможность аутентификации без удаления account история. |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, default `now()` | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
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
| `created_at` | `TIMESTAMPTZ` | NOT NULL, default `now()` | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |

**Индексы и типовые запросы**

- `idx_sessions_user_id` — быстрый поиск всех sessions пользователя для logout-all.
- `idx_sessions_client_id` — поиск/диагностика session по client.
- `idx_sessions_is_revoked` и `idx_sessions_expires_at` — cleanup и проверки active state.

### `refresh_tokens`

Хранит только hash refresh token и rotation chain.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, `gen_random_uuid()` | Первичный ключ сущности. |
| `user_id` | `UUID` | FK → `users.id`, CASCADE | Логический/локальный идентификатор пользователя; если FK не объявлен, владелец пользователя находится в Auth Service. |
| `session_id` | `UUID` | FK → `sessions.id`, CASCADE | Жёстко привязывает refresh token к session. |
| `token_hash` | `TEXT` | NOT NULL, UNIQUE | Hash opaque refresh token; утечка DB не раскрывает usable raw token. |
| `is_revoked` | `BOOLEAN` | NOT NULL, default `false` | Булевый флаг состояния/поведения. |
| `revoked_at` | `TIMESTAMPTZ` | NULL | Метка времени доменного события или изменения состояния. |
| `expires_at` | `TIMESTAMPTZ` | NOT NULL | Время истечения срока действия записи/токена/резерва. |
| `used_at` | `TIMESTAMPTZ` | NULL | Отмечает уже использованный token и помогает обнаружить replay. |
| `replaced_by_token_id` | `UUID` | self FK → `refresh_tokens.id`, SET NULL | Связывает старый token с новым при rotation. |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, default `now()` | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |

### `roles`

Справочник системных ролей.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, `gen_random_uuid()` | Первичный ключ сущности. |
| `name` | `VARCHAR(50)` | NOT NULL, UNIQUE | Стабильный код роли, попадающий в JWT/контекст инициатора. |
| `description` | `TEXT` | NULL | Описание назначения роли. |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, default `now()` | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |

### `user_roles`

Связь многие-ко-многим account ↔ role.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `user_id` | `UUID` | PK(part), FK → `users.id`, CASCADE | Логический/локальный идентификатор пользователя; если FK не объявлен, владелец пользователя находится в Auth Service. |
| `role_id` | `UUID` | PK(part), FK → `roles.id`, CASCADE | Идентификатор связанной сущности. |
| `assigned_at` | `TIMESTAMPTZ` | NOT NULL, default `now()` | Когда роль была назначена. |

### `one_time_tokens`

Одноразовые токены email verification/password reset.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, `gen_random_uuid()` | Первичный ключ сущности. |
| `user_id` | `UUID` | FK → `users.id`, CASCADE | Логический/локальный идентификатор пользователя; если FK не объявлен, владелец пользователя находится в Auth Service. |
| `token_hash` | `TEXT` | NOT NULL, UNIQUE | В БД хранится только хеш непрозрачного токена. |
| `type` | `VARCHAR(64)` | NOT NULL | `email_verification` или `password_reset`. |
| `expires_at` | `TIMESTAMPTZ` | NOT NULL | Время истечения срока действия записи/токена/резерва. |
| `used_at` | `TIMESTAMPTZ` | NULL | Ненулевое значение означает, что token больше нельзя применить. |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, default `now()` | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |

**Индексы и типовые запросы**

- `idx_one_time_tokens_user_id` — инвалидация и поиск токенов пользователя.
- `idx_one_time_tokens_type` — выборка по назначению.
- `idx_one_time_tokens_expires_at` — expiry cleanup.

### `signing_keys`

Историческая/ротационная модель JWT signing keys.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, `gen_random_uuid()` | Первичный ключ сущности. |
| `kid` | `VARCHAR(100)` | NOT NULL, UNIQUE | JWT Key ID для выбора public key/JWKS. |
| `algorithm` | `VARCHAR(20)` | NOT NULL | Алгоритм подписи. |
| `public_key_pem` | `TEXT` | NOT NULL | Публичная часть ключа. |
| `private_key_pem` | `TEXT` | NOT NULL | Приватная часть signing key. Это чувствительные данные. |
| `is_active` | `BOOLEAN` | NOT NULL, default `false` | Какой ключ используется для новых JWT. |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, default `now()` | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `expires_at` | `TIMESTAMPTZ` | NULL | Окончание жизненного цикла ключа. |

**Индексы и типовые запросы**

- `idx_signing_keys_is_active` — быстрый выбор active key.

**Замечания**

В текущем Kubernetes deployment JWT private/public PEM также передаются через Secrets. Таблица signing keys показывает предусмотренную модель key rotation, но фактический runtime path следует сверять с текущей конфигурацией Auth.

### `outbox_events`

Transactional Outbox для надёжной публикации auth domain events.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `aggregate_type` | `VARCHAR(100)` | NOT NULL | Тип aggregate, например user/session. |
| `aggregate_id` | `UUID` | NOT NULL | ID aggregate. |
| `event_type` | `VARCHAR(100)` | NOT NULL | Тип доменного/интеграционного события. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять контракт события без жёсткой табличной схемы. |
| `status` | `VARCHAR(50)` | default `PENDING`, CHECK | `PENDING \| PROCESSING \| SENT \| FAILED`. |
| `attempts` | `INT` | default `0` | Количество попыток обработки/доставки; используется повторных попыток с задержкой логикой. |
| `last_error` | `TEXT` | NULL | Последняя техническая ошибка; нужна для диагностики и политики повторных попыток. |
| `next_attempt_at` | `TIMESTAMP` | default `now()` | Не раньше какого момента фоновый обработчик может повторить обработку. |
| `locked_at` | `TIMESTAMP` | NULL | Время захвата записи фоновый обработчик-ом; помогает координировать конкурентных потребители/фоновые обработчики. |
| `created_at` | `TIMESTAMP` | default `now()` | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `sent_at` | `TIMESTAMP` | NULL | Время успешной публикации/доставки. |

**Индексы и типовые запросы**

- `outbox_events_retry_idx(status,next_attempt_at,created_at)` — фоновый обработчик queue.
- `idx_outbox_events_aggregate_id` — поиск событий aggregate.
- `idx_outbox_events_event_type` — диагностика/операционные выборки.

### `idempotency_keys`

Сохраняет состояние idempotent write request.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, `gen_random_uuid()` | Первичный ключ сущности. |
| `actor_key` | `VARCHAR(128)` | NOT NULL, default `''` | Стабильный ключ инициатора для области идемпотентности. |
| `operation` | `VARCHAR(100)` | NOT NULL | Имя бизнес-операции, к которой относится idempotency key. |
| `idempotency_key` | `VARCHAR(128)` | NOT NULL | Ключ повтора запроса, присланный вызывающей стороной. |
| `request_hash` | `VARCHAR(128)` | NOT NULL | Хеш нормализованного запроса; позволяет обнаружить повторное использование ключа с другим телом запроса. |
| `status` | `VARCHAR(32)` | default `PROCESSING`, CHECK | `PROCESSING \| COMPLETED \| FAILED`. |
| `response` | `JSONB` | NULL | Сохранённый результат завершённой идемпотентной операции. |
| `error` | `TEXT` | NULL | Сохранённая ошибка операции или генерации. |
| `resource_type` | `VARCHAR(100)` | NULL | Тип созданного/изменённого ресурса. |
| `resource_id` | `UUID` | NULL | ID созданного/изменённого ресурса. |
| `created_at` | `TIMESTAMP` | default `now()` | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMP` | default `now()` | Время последнего изменения записи. |
| `expires_at` | `TIMESTAMP` | default `now()+24h` | Время истечения срока действия записи/токена/резерва. |

**Индексы и типовые запросы**

- UNIQUE `(actor_key, operation, idempotency_key)` — одна операция на key в actor область доступа.
- `expires_at` — cleanup старых результатов.
- `status` — polling/recovery зависших PROCESSING записей.

### Почему модель сделана именно так

User, Session, RefreshToken и OneTimeToken разделены по lifetime и чувствительности; outbox/idempotency вынесены для надёжности команд и событий.

Логические UUID другого сервиса не превращаются в cross-service FK: такая целостность проверяется доменным вызовом, событием или reconciliation.

## 6. Машины состояний

Нет одной enum-машины, но есть независимые lifecycle: Session `ACTIVE -> REVOKED/EXPIRED`; Refresh token `ISSUED -> REPLACED/REVOKED/EXPIRED`; one-time token `ISSUED -> USED/REVOKED/EXPIRED`; User отдельно имеет `is_active` и `email_verified`.

### Связанные flow-схемы

- [`auth-business-logic.eraserdiagram`](../diagrams/auth-business-logic.eraserdiagram)

## 7. Полная бизнес-логика

### 7.1. Все операции текущего Service layer

| Операция | Назначение | Проверки | Изменения / эффекты |
|---|---|---|---|
| `Register` | Регистрация account и UserProfile | validation, unique email, bcrypt | users + Profile; compensation при Profile error |
| `Login` | Session и token pair | active user, bcrypt | session + refresh hash + JWT; cleanup при partial failure |
| `Refresh` | Ротация refresh | expiry/replaced/session/client | new pair, old token закрывается |
| `Logout` | Доменная операция | validation + authorization | изменение/чтение по service logic |
| `LogoutAll` | Доменная операция | validation + authorization | изменение/чтение по service logic |
| `GetUserAuthInfo` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `GetJWKS` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `ChangePassword` | Доменный transition | текущее состояние + auth | status/история/outbox/побочные эффекты |
| `SendVerification` | Доменная операция | validation + authorization | изменение/чтение по service logic |
| `VerifyEmail` | Доменная операция | validation + authorization | изменение/чтение по service logic |
| `RequestPasswordReset` | Доменная операция | validation + authorization | изменение/чтение по service logic |
| `ResetPassword` | Доменная операция | validation + authorization | изменение/чтение по service logic |

Этот раздел описывает фактическое поведение `Auth Service` по текущему `Auth_Service/src/core/service/auth_service.go` и транзакционным операциям repository.

### Ключевые инварианты

- Пароль никогда не хранится в открытом виде: сохраняется bcrypt-хеш.
- В БД не хранится исходный refresh token и исходный одноразовый token: сохраняется только SHA-256-хеш.
- Access JWT короткоживущий: текущий TTL — 15 минут.
- Refresh token живёт до 30 дней, но всегда связан с конкретной `session_id`.
- Отозванная или истёкшая session не может использоваться для refresh.
- Refresh token, который уже заменён новым (`replaced_by_token_id != NULL`), повторно использовать нельзя.
- Email verification и password reset используют разные типы одноразовых токенов.
- Перед выпуском нового verification/reset token старые неиспользованные токены того же типа отзываются.
- Сброс пароля инвалидирует существующие sessions.
- `RequestPasswordReset` не раскрывает, существует ли email: неизвестный email получает формально успешный ответ.

### Регистрация — `Register`

1. Валидируется `RegisterInput`.
2. Операция запускается через idempotency для внешнего побочный эффект.
3. Auth проверяет отсутствие пользователя с таким email.
4. Пароль хешируется bcrypt.
5. Создаётся user с `is_active=true`, `email_verified=false`.
6. Auth синхронно вызывает Profile Service и создаёт обязательный `UserProfile`.
7. Если Profile создан — регистрация завершена.
8. Если Profile Service вернул ошибку — Auth запускает компенсацию `DeleteUserRegistration`.
9. Если не удалось и создать Profile, и выполнить компенсацию, обе ошибки объединяются и возвращаются вызывающей стороне.

Таким образом регистрация не является распределённой ACID-транзакцией, но не должна намеренно оставлять Auth user без обязательного Profile.

[Диаграмма вынесена в отдельный `.eraserdiagram`; см. разделы 18–19.]

### Вход — `Login`

1. Валидируются email/password и metadata клиента.
2. Пользователь загружается по email.
3. Проверяется `is_active`.
4. Пароль сравнивается с bcrypt-хешем.
5. Создаётся session с `client_id`, IP, User-Agent и expiry.
6. Загружаются актуальные роли пользователя.
7. Формируется access JWT с claims `sub`, `sid`, `roles`, `iss=auth-jwt`, `aud=api-gateway`.
8. Генерируется 32-байтовый случайный refresh token.
9. В БД сохраняется только его SHA-256-хеш.
10. Если после создания session ломается загрузка ролей, JWT generation или запись refresh token, выполняется `cleanupFailedLogin`: session отзывается.

Инвариант: система не оставляет активную login session после частично завершённого входа, если клиент не получил корректную пару токенов.

### Ротация refresh token — `Refresh`

1. Входной refresh token хешируется.
2. Хеш ищется в `refresh_tokens`.
3. Token должен существовать и быть непросроченным.
4. `replaced_by_token_id` должен быть пустым.
5. Загружается связанная session.
6. Session должна быть активной, непросроченной, принадлежать тому же user и иметь тот же `client_id`.
7. Роли читаются заново — новый access JWT отражает текущую RBAC-модель.
8. Создаётся новый refresh token.
9. Его expiry дополнительно ограничивается expiry session.
10. Repository атомарно помечает старый token использованным/заменённым и создаёт новый.

Старый refresh token после успешной ротации становится непригодным для повторного использования.

### Logout / LogoutAll

`Logout` проверяет, что указанная session действительно принадлежит actor user, и отзывает только её.

`LogoutAll` подтверждает существование пользователя и отзывает все его sessions, возвращая количество инвалидированных sessions.

### Смена пароля — `ChangePassword`

- пользователь должен существовать;
- старый пароль обязан совпадать с текущим hash;
- новый пароль хешируется bcrypt;
- repository меняет пароль транзакционно;
- при `RevokeOtherSessions=true` остальные sessions инвалидируются, текущая session передаётся отдельно;
- операция проходит через idempotency.

### Подтверждение email

`SendVerification`:
- пользователь должен существовать;
- уже подтверждённый email отклоняется;
- старые unused verification tokens отзываются;
- новый token живёт 24 часа;
- в БД сохраняется hash;
- исходный token передаётся только в письмо.

`VerifyEmail`:
- token ищется по hash и типу;
- token не должен быть использован;
- token не должен быть просрочен;
- пользователь должен существовать;
- `VerifyEmail` repository выполняет изменение `email_verified` и использование token в одной транзакционной операции.

### Сброс пароля

`RequestPasswordReset` не сообщает, найден ли user. Для существующего user старые reset tokens отзываются, создаётся новый token с TTL 30 минут и отправляется письмо.

`ResetPassword`:
- проверяет token по hash;
- запрещает used/expired token;
- хеширует новый password;
- repository транзакционно меняет password, помечает one-time token использованным и инвалидирует sessions.

### Идемпотентность и внешние побочные эффекты

Операции с SMTP/Profile особенно чувствительны к сетевым timeout: вызывающая сторона может не знать, выполнился побочный эффект или нет. Поэтому `Register`, `SendVerification`, `RequestPasswordReset` используют специальный idempotency path для внешних эффектов. Повтор с тем же ключом должен вернуть сохранённый результат, а не отправить второе письмо или создать второй Profile.

### Транзакционные границы и компенсации

Локальные изменения Auth БД могут быть атомарными. Profile и SMTP находятся вне этой transaction. Поэтому используются:
- компенсация для регистрации;
- idempotency для повторных внешних вызовов;
- cleanup созданной session при неполном Login.

### Основные доменные ошибки

`ErrUserAlreadyExists`, `ErrUserNotFound`, `ErrUserInactive`, `ErrInvalidPassword`, `ErrInvalidRefreshToken`, `ErrRefreshTokenExpired`, `ErrRefreshTokenReplaced`, `ErrSessionNotFound`, `ErrSessionExpired`, `ErrInvalidSession`, `ErrEmailAlreadyVerified`, `ErrInvalidToken`, `ErrTokenAlreadyUsed`, `ErrTokenExpired`, `ErrInvalidOldPassword`.

Gateway должен сохранять различие между validation/auth/domain conflict и технической ошибкой, а не превращать всё в общий `500`.

## 8. Авторизация

Публичные/token-based: Register, Login, Refresh, VerifyEmail, RequestPasswordReset, ResetPassword, GetJWKS. User-область доступаd: Logout, LogoutAll, GetUserAuthInfo, ChangePassword, SendVerification. Внутренние проверки: active user, bcrypt, session владелецship, client binding, token type/expiry/used/replaced.

Gateway-auth не заменяет доменные проверки: владелецship, Department/Brigade область доступа и текущее состояние проверяются там, где сервис владеет моделью.

## 9. Транзакционные границы

Локальные user/session/token изменения выполняются транзакционно. Profile и SMTP вне Auth transaction; используются compensation, cleanup и idempotency.

ACID заканчивается на локальном хранилище сервиса. gRPC/Kafka/S3/SMTP вызовы не являются частью PostgreSQL transaction.

## 10. Конкурентный доступ

Unique email + atomic refresh rotation + session/token state защищают от двойной выдачи. Сетевые повторы закрываются idempotency.

## 11. Идемпотентность

`idempotency_keys` используется для write-команд, особенно Register/verification/reset с внешними побочные эффекты.

## 12. Kafka

**Публикует:** `auth.events.v1` через transactional outbox.

**Получает:** основной business consumer отсутствует.

## 13. Фоновые обработчики

Outbox relay публикует Auth events. Других постоянных background workers нет.

## 14. Внешние зависимости

PostgreSQL; Profile Service при Register; SMTP/mail provider; RSA private/public key material.

## 15. Работа при отказах

Failure paths сложных операций разобраны в разделе 7. Общий принцип: частичный внешний побочный эффект нельзя маскировать под одну несуществующую distributed transaction.

## 16. Инварианты

- raw password/refresh/one-time token не хранится;
- revoked/expired session не refresh-ится;
- использованный refresh не применяется повторно;
- password reset отзывает sessions.

## 17. Особые случаи

Anti-enumeration: reset неизвестного email возвращает успех. TTL нового refresh ограничен session lifetime. При неполном Login session очищается.

## 18. Sequence diagrams

Eraser DSL не встраивается в Markdown fenced-code, потому что Git Sync показывает такой блок как обычный код. Используются отдельные `.eraserdiagram`:

- [`auth-business-logic.eraserdiagram`](../diagrams/auth-business-logic.eraserdiagram)
- [`auth-sequence-2.eraserdiagram`](../diagrams/auth-sequence-2.eraserdiagram)
- [`auth-sequence.eraserdiagram`](../diagrams/auth-sequence.eraserdiagram)

## 19. ERD

- [`auth-erd.eraserdiagram`](../diagrams/auth-erd.eraserdiagram) — редактируемая ERD.

Полный список таблиц, полей, ограничений и индексов остаётся в разделе 5.

## 20. Известные ограничения реализации

- Register использует compensation вместо distributed transaction с Profile.
- SMTP не ACID с БД.
- Signing secrets требуют внешнего secret-management.

---

[К индексу сервисов](README.md) · [Индекс бизнес-логики](../reference/business-logic-index.md) · [Владение данными](../reference/data-владелецship.md)

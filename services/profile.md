# Profile Service — подробная документация

> **Источник истины:** `automatic_system`, ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница построена по текущим models, service/repository, handlers, workers/consumers и migrations.

## 1. Назначение сервиса

Profile Service владеет **персональным и рабочим представлением пользователя**, но сознательно не владеет учётные данные и ролями — это Auth Service. Он также не владеет departments и глобальным skills catalogue: они являются логическими ссылками на Department и Brigade.

Главное разделение модели:

```text
Auth User
   |
   | logical user_id
   v
UserProfile        — гражданские/контактные данные
   |
   | 1:1
   v
WorkProfile        — рабочая сущность
   |
   +-- Department logical reference
   +-- Certifications
   +-- Effective Skill Grants
```

## 2. Границы ответственности

**Владеет:** UserProfile, WorkProfile, рабочими статусами, certification types, certifications, skill grants и effective skills.

**Не владеет:** identity/password/session — Auth; Department registry — Department; Brigade membership и глобальный skill catalog — Brigade.

## 3. Внутреннее устройство

Основные файлы, определяющие реализацию этого доменного контекста:

```text
Profile_Service/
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

- Один Auth user имеет максимум один `UserProfile`.
- Один `UserProfile` имеет максимум один `WorkProfile`.
- фоновый обработчик относится к одному department at a time.
- `PHONE` как preferred contact method требует phone.
- `INACTIVE` work profile может иметь `deactivated_at`; active statuses не должны хранить ложный deactivation timestamp.
- Certification становится источником skills только после `VERIFIED`.
- Revoke/expire certification должен revoke derived skill grants.
- Manual grant и certification grant различаются через `source_type`.
- Cross-service IDs не оформляются FK к чужим databases.

## 5. База данных

[Диаграмма вынесена в отдельный `.eraserdiagram`; см. разделы 18–19.]


### `user_profiles`

Гражданский/общий профиль. Один `UserProfile` на один Auth user.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, `gen_random_uuid()` | Первичный ключ сущности. |
| `user_id` | `UUID` | NOT NULL; unique index | Логическая ссылка на Auth Service. Unique index обеспечивает 1:1 account ↔ profile. |
| `full_name` | `VARCHAR(255)` | NOT NULL; trim length 2..255 | ФИО/отображаемое имя пользователя. |
| `phone` | `VARCHAR(32)` | NULL; regexp `+` + 8..15 digits | Телефон; нужен только если пользователь его указал. |
| `avatar_file_id` | `UUID` | NULL | Логическая ссылка на File Service object metadata. |
| `preferred_contact_method` | `VARCHAR(16)` | default `EMAIL`; CHECK `EMAIL\|PHONE\|PUSH` | Предпочитаемый канал связи. `PHONE` требует non-null phone. |
| `created_at` | `TIMESTAMPTZ` | default `now()` | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMPTZ` | default `now()` | Время последнего изменения записи. |

**Индексы и типовые запросы**

- `user_profiles_user_id_uidx` — 1 profile per Auth user.
- `lower(full_name)` — case-insensitive search.
- `phone` partial index — поиск только non-null phones.
- `avatar_file_id` partial index — связи с File.
- `created_at/updated_at` — pagination/sort.

### `work_profiles`

Рабочее расширение UserProfile. Один work profile на один user profile.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, `gen_random_uuid()` | Первичный ключ сущности. |
| `user_profile_id` | `UUID` | FK → user_profiles, CASCADE; unique index | 1:1 extension гражданского профиля. |
| `department_id` | `UUID` | NOT NULL | Логическая ссылка на Department Service; один фоновый обработчик закреплён за одним department. |
| `employee_number` | `VARCHAR(64)` | NULL; case-insensitive unique when non-null | Табельный/служебный номер. |
| `position` | `VARCHAR(128)` | NOT NULL; trim length 2..128 | Должность работника. |
| `status` | `VARCHAR(32)` | default `ACTIVE`; CHECK | `ACTIVE \| INACTIVE \| ON_SHIFT \| OFF_SHIFT \| SUSPENDED`. |
| `deactivated_at` | `TIMESTAMPTZ` | NULL; допускается при INACTIVE | Время деактивации профиля. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- `department_id` и `(department_id,status)` — staff lists и operational filtering.
- `employee_number` case-insensitive unique — не допускает дубли табельного номера.
- `status`, `position`, timestamps — фильтры и сортировки.

### `work_profile_status_history`

Неизменяемая бизнес-история смены рабочего статуса.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `work_profile_id` | `UUID` | FK → work_profiles, CASCADE | Идентификатор рабочего профиля. |
| `from_status` | `VARCHAR(32)` | NULL, CHECK |  |
| `to_status` | `VARCHAR(32)` | NOT NULL, CHECK |  |
| `reason` | `TEXT` | default `''` | Причина перехода. |
| `changed_by_user_id` | `UUID` | NULL | Actor, инициировавший изменение. |
| `request_id` | `VARCHAR(128)` | NULL | Correlation с edge request. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |

**Индексы и типовые запросы**

- `(work_profile_id, created_at DESC)` — timeline профиля.
- `to_status` — поиск переходов по типу.
- `changed_by_user_id`, `request_id` — аудит/incident investigation.

### `certification_types`

Справочник типов сертификатов/квалификаций.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `code` | `VARCHAR(64)` | NOT NULL; unique on lower(code) | Стабильный машинный идентификатор типа. |
| `name` | `VARCHAR(255)` | NOT NULL | Человекочитаемое название. |
| `description` | `TEXT` | NULL |  |
| `default_validity_days` | `INTEGER` | NULL; >0 | Срок действия по умолчанию. |
| `requires_file` | `BOOLEAN` | default true | Обязательно ли прикладывать File Service document. |
| `active` | `BOOLEAN` | default true | Можно ли использовать type для новых certifications. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

### `certification_type_skills`

Какие skill capabilities даёт подтверждённый тип сертификата.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `certification_type_id` | `UUID` | FK → certification_types, CASCADE | Идентификатор связанной сущности. |
| `skill_id` | `UUID` | NOT NULL | Логическая ссылка на глобальный каталог навыков Brigade Service. |
| `proficiency_level` | `VARCHAR(64)` | NULL | Опциональная градация квалификации. |
| `active` | `BOOLEAN` | default true | Логическое отключение mapping без удаления истории. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- Partial UNIQUE `(certification_type_id,skill_id) WHERE active=true` — одна активная mapping.
- `skill_id` — поиск certifications, дающих конкретный skill.

### `work_profile_certifications`

Конкретные сертификаты конкретного работника.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `work_profile_id` | `UUID` | FK → work_profiles, CASCADE | Идентификатор рабочего профиля. |
| `certification_type_id` | `UUID` | FK → certification_types | Идентификатор связанной сущности. |
| `certificate_number` | `VARCHAR(128)` | NULL | Номер документа. |
| `issuer` | `VARCHAR(255)` | NULL | Кем выдан. |
| `issued_at` | `DATE` | NULL | Дата выдачи. |
| `expires_at` | `DATE` | NULL; >= issued_at | Дата окончания действия. |
| `status` | `VARCHAR(32)` | default `PENDING`; CHECK | `PENDING \| VERIFIED \| REJECTED \| EXPIRED \| REVOKED`. |
| `certificate_file_id` | `UUID` | NULL | Логическая ссылка на File Service. |
| `verified_by_user_id` | `UUID` | NULL; required for VERIFIED | Кто подтвердил. |
| `verified_at` | `TIMESTAMPTZ` | NULL; required for VERIFIED | Когда подтверждено. |
| `rejection_reason` | `TEXT` | NULL | Причина отказа. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- `work_profile_id` — certification list фоновый обработчик-а.
- `certification_type_id` — отчёты по типам.
- `status`/`expires_at` — verification/expiration фоновый обработчик.
- `certificate_file_id` — связь с File.

### `work_profile_skill_grants`

Нормализованное представление эффективных skills работника.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `work_profile_id` | `UUID` | FK → work_profiles, CASCADE | Идентификатор рабочего профиля. |
| `skill_id` | `UUID` | NOT NULL | Логическая ссылка на каталог навыков Brigade Service. |
| `source_type` | `VARCHAR(32)` | CHECK `MANUAL\|CERTIFICATION` | Откуда взялся skill. |
| `source_id` | `UUID` | NULL; обязателен для CERTIFICATION | ID certification/source grant. |
| `proficiency_level` | `VARCHAR(64)` | NULL |  |
| `valid_until` | `TIMESTAMPTZ` | NULL | Ограничение срока skill. |
| `active` | `BOOLEAN` | default true | Soft revoke. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `revoked_at` | `TIMESTAMPTZ` | NULL; required when inactive | Когда grant был отозван. |

**Индексы и типовые запросы**

- Unique active certification source prevents duplicate derived grants.
- Unique active manual `(work_profile_id,skill_id,source_type)` prevents duplicate manual skill.
- `valid_until` — expiry filtering.

### `processed_events`

Generic inbox/dedup table для асинхронных integrations.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `event_id` | `UUID` | PK | Уникальный идентификатор события для дедупликации и идемпотентной обработки. |
| `event_type` | `VARCHAR(128)` | NOT NULL | Тип доменного/интеграционного события. |
| `source_service` | `VARCHAR(128)` | NOT NULL | производитель/Источник истины. |
| `processed_at` | `TIMESTAMPTZ` | default now() | Время, когда потребитель закончил обработку события. |

**Индексы и типовые запросы**

- `source_service` — audit/filter.
- `processed_at` — retention/cleanup.

### `outbox_events`

Transactional Outbox Profile Service.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `aggregate_type` | `VARCHAR(100)` | NOT NULL |  |
| `aggregate_id` | `UUID` | NOT NULL | Идентификатор связанной сущности. |
| `event_type` | `VARCHAR(100)` | NOT NULL | Тип доменного/интеграционного события. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять контракт события без жёсткой табличной схемы. |
| `status` | `VARCHAR(50)` | default PENDING | Текущее состояние сущности/процесса; допустимые значения ограничиваются доменной машиной состояний. |
| `attempts` | `INT` | default 0 | Количество попыток обработки/доставки; используется повторных попыток с задержкой логикой. |
| `last_error` | `TEXT` | NULL | Последняя техническая ошибка; нужна для диагностики и политики повторных попыток. |
| `next_attempt_at` | `TIMESTAMPTZ` | default now() | Не раньше какого момента фоновый обработчик может повторить обработку. |
| `locked_at` | `TIMESTAMPTZ` | NULL | Время захвата записи фоновый обработчик-ом; помогает координировать конкурентных потребители/фоновые обработчики. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `sent_at` | `TIMESTAMPTZ` | NULL | Время успешной публикации/доставки. |

**Индексы и типовые запросы**

- `(status,next_attempt_at,created_at)` — relay work queue.
- `(aggregate_type,aggregate_id)` — aggregate event история/diagnostics.
- `locked_at WHERE non-null` — recovery of stuck processing.

### `idempotency_keys`

Idempotent write-state cache.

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
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |
| `expires_at` | `TIMESTAMPTZ` | default +24h | Время истечения срока действия записи/токена/резерва. |

### Почему модель сделана именно так

UserProfile отделён от WorkProfile; certification source отделён от grants, чтобы сохранять происхождение навыка и корректно отзывать производные skills.

Логические UUID другого сервиса не превращаются в cross-service FK: такая целостность проверяется доменным вызовом, событием или reconciliation.

## 6. Машины состояний

WorkProfile: `ACTIVE`, `INACTIVE`, `ON_SHIFT`, `OFF_SHIFT`, `SUSPENDED`. Worker self-transitions: `ACTIVE/OFF_SHIFT -> ON_SHIFT`, `ON_SHIFT -> OFF_SHIFT`. Certification: `PENDING -> VERIFIED|REJECTED`, затем может стать `REVOKED` или `EXPIRED`.

### Связанные flow-схемы

- [`profile-business-logic.eraserdiagram`](../diagrams/profile-business-logic.eraserdiagram)

## 7. Полная бизнес-логика

### 7.1. Все операции текущего Service layer

| Операция | Назначение | Проверки | Изменения / эффекты |
|---|---|---|---|
| `CreateUserProfile` | Создание сущности/факта | validation, auth, uniqueness/текущее состояние | локальная запись; история/outbox/derived effects где предусмотрено |
| `GetUserProfileByID` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `GetUserProfileByUserID` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `GetMyUserProfile` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `ListUserProfiles` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `UpdateUserProfile` | Изменение состояния | текущая сущность + auth + доменные проверки | UPDATE/история/outbox/derived effects |
| `CreateWorkProfile` | Создание сущности/факта | validation, auth, uniqueness/текущее состояние | локальная запись; история/outbox/derived effects где предусмотрено |
| `GetWorkProfileByID` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `GetWorkProfileByUserID` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `ListWorkProfiles` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `UpdateWorkProfile` | Изменение состояния | текущая сущность + auth + доменные проверки | UPDATE/история/outbox/derived effects |
| `DeactivateWorkProfile` | Удаление/деактивация | auth + protective invariants | локальное удаление/изменение состояния + cleanup/event |
| `ChangeWorkProfileDepartment` | Доменный transition | текущее состояние + auth | status/история/outbox/побочные эффекты |
| `SetWorkProfileStatus` | Доменный transition | текущее состояние + auth | status/история/outbox/побочные эффекты |
| `GetWorkProfileStatusHistory` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `CreateCertificationType` | Создание сущности/факта | validation, auth, uniqueness/текущее состояние | локальная запись; история/outbox/derived effects где предусмотрено |
| `UpdateCertificationType` | Изменение состояния | текущая сущность + auth + доменные проверки | UPDATE/история/outbox/derived effects |
| `ListCertificationTypes` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `AddCertificationTypeSkill` | Доменная операция | validation + authorization | изменение/чтение по service logic |
| `RemoveCertificationTypeSkill` | Удаление/деактивация | auth + protective invariants | локальное удаление/изменение состояния + cleanup/event |
| `ListCertificationTypeSkills` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `UploadWorkProfileCertification` | Создание сущности/факта | validation, auth, uniqueness/текущее состояние | локальная запись; история/outbox/derived effects где предусмотрено |
| `VerifyWorkProfileCertification` | Доменный transition | текущее состояние + auth | status/история/outbox/побочные эффекты |
| `RejectWorkProfileCertification` | Доменный transition | текущее состояние + auth | status/история/outbox/побочные эффекты |
| `RevokeWorkProfileCertification` | Доменный transition | текущее состояние + auth | status/история/outbox/побочные эффекты |
| `ExpireWorkProfileCertifications` | Доменный transition | текущее состояние + auth | status/история/outbox/побочные эффекты |
| `ListWorkProfileCertifications` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `GrantManualWorkProfileSkill` | Создание сущности/факта | validation, auth, uniqueness/текущее состояние | локальная запись; история/outbox/derived effects где предусмотрено |
| `RevokeWorkProfileSkillGrant` | Доменный transition | текущее состояние + auth | status/история/outbox/побочные эффекты |
| `ListEffectiveWorkProfileSkills` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `BatchListEffectiveWorkProfileSkills` | Доменная операция | validation + authorization | изменение/чтение по service logic |
| `CheckWorkProfileHasSkills` | Проверка/вычисление | input/dependency validation | обычно read/compute |
| `ResolveWorkingDepartment` | Проверка/вычисление | input/dependency validation | обычно read/compute |
| `CheckProfileCanJoinBrigade` | Проверка/вычисление | input/dependency validation | обычно read/compute |

Profile Service содержит пользовательский профиль, рабочий профиль и квалификации. Identity остаётся в Auth, Department — в Department Service, каталог навыков — в Brigade Service.

### Пользовательский профиль

`CreateUserProfile`:
1. Валидирует DTO.
2. Разрешает создание admin либо самому пользователю.
3. При настроенном `userChecker` проверяет существование Auth user.
4. Выполняет запись через `runCommand`, поэтому write связан с idempotency/outbox.

`GetUserProfileByID/GetUserProfileByUserID` разрешают admin либо владельца. `GetMyUserProfile` всегда использует `ActorUserID`. `ListUserProfiles` является административной операцией. `UpdateUserProfile` предварительно читает текущий профиль и разрешает изменение admin либо владелец.

### Создание и изменение `WorkProfile`

`CreateWorkProfile`:
- только admin;
- `UserProfile` должен существовать;
- целевой Department должен быть активен;
- затем создаётся WorkProfile и событие через command path.

`ChangeWorkProfileDepartment`:
- только admin;
- новый Department обязан быть `ACTIVE`.

`DeactivateWorkProfile`:
- только admin;
- переход выполняется repository-операцией, чтобы связанные timestamps/история менялись согласованно.

### Кто может читать WorkProfile

`ensureCanReadWorkProfile` задаёт фактические правила:
- admin — любой WorkProfile;
- пользователь — собственный;
- dispatcher — только WorkProfile своего Department;
- остальные — `ErrPermissionDenied`.

Department dispatcher-а не доверяется входному request: он разрешается через `ResolveWorkingDepartment`.

### Рабочие статусы

Для обычного worker разрешены только переходы собственной смены:

```text
ACTIVE    -> ON_SHIFT
OFF_SHIFT -> ON_SHIFT
ON_SHIFT  -> OFF_SHIFT
```

Повторная установка того же статуса разрешена. Admin не ограничивается helper `isWorkerStatusTransitionAllowed`, но repository/model validation остаётся последней защитой.

[Диаграмма вынесена в отдельный `.eraserdiagram`; см. разделы 18–19.]

### Загрузка сертификата

Перед `UploadWorkProfileCertification`:
1. Загружается `CertificationType`.
2. Type должен быть active.
3. При `requires_file=true` обязателен `certificate_file_id`.
4. Переданный `expires_at` должен быть в будущем.
5. Загружается WorkProfile.
6. Upload разрешён admin, HR или владельцу профиля.
7. WorkProfile в `INACTIVE`/`SUSPENDED` новые certifications не принимает.

### Проверка сертификата и производные навыки

`VerifyWorkProfileCertification` доступен admin/HR. Repository переводит certification в `VERIFIED` и создаёт derived `work_profile_skill_grants` из `certification_type_skills`.

[Диаграмма вынесена в отдельный `.eraserdiagram`; см. разделы 18–19.]

### Reject / Revoke / Expire

- `RejectWorkProfileCertification` — admin/HR.
- `RevokeWorkProfileCertification` — admin/HR; связанные активные grants отзываются.
- `ExpireWorkProfileCertifications` — admin или внутренний фоновый вызов; пакетно завершает истёкшие certifications и их grants.

Инвариант: effective skill не должен оставаться активным после прекращения действия certification-источника.

### Ручные навыки

`GrantManualWorkProfileSkill` и `RevokeWorkProfileSkillGrant` доступны admin/HR. `source_type` различает `MANUAL` и `CERTIFICATION`. Уникальные ограничения не дают создавать дублирующие активные grants.

### Effective skills и внутренние проверки

`ListEffectiveWorkProfileSkills`/`CheckWorkProfileHasSkills` доступны admin/HR, владельцу, dispatcher своего Department и internal call.

`BatchListEffectiveWorkProfileSkills` специально ограничен admin/internal call, потому что это массовый интеграционный метод.

`ResolveWorkingDepartment` возвращает operational Department пользователя. `CheckProfileCanJoinBrigade` является authoritative проверкой для Brigade перед добавлением участника.

### Согласованность с Brigade

Profile является источником истины по квалификациям. Brigade поддерживает локальную Kafka-проекцию skills для быстрого чтения, но при критичных операций записи `AddBrigadeMember` выполняется синхронная проверка Profile. Это сочетает eventual consistency и актуальную проверку перед изменением membership.

### Ключевые инварианты

- 1 Auth user → максимум 1 UserProfile;
- 1 UserProfile → максимум 1 WorkProfile;
- dispatcher не читает чужой Department;
- worker не переводит себя произвольно в административные статусы;
- inactive certification type нельзя использовать для нового документа;
- обязательный file должен быть приложен;
- revoked/expired certification не оставляет активные derived grants;
- ручные и certification grants имеют различимый источник.

## 8. Авторизация

UserProfile: admin или владелец; list — admin. WorkProfile mutations — admin, кроме ограниченного self SetStatus. Dispatcher читает только свой Department. Certification type/mapping — admin; verify/reject/revoke/manual grants — admin/HR; upload — admin/HR/владелец; batch/internal operations — admin/internal.

Gateway-auth не заменяет доменные проверки: владелецship, Department/Brigade область доступа и текущее состояние проверяются там, где сервис владеет моделью.

## 9. Транзакционные границы

`runCommand` объединяет domain write, idempotency и outbox в локальной PostgreSQL transaction. Auth/Department gRPC checks выполняются до неё.

ACID заканчивается на локальном хранилище сервиса. gRPC/Kafka/S3/SMTP вызовы не являются частью PostgreSQL transaction.

## 10. Конкурентный доступ

1:1 profile constraints, unique active grants и state validation защищают конкурирующие команды. Kafka projection Brigade eventual-consistent.

## 11. Идемпотентность

Write methods используют `idempotency_keys`; Kafka consumers downstream используют inbox dedup.

## 12. Kafka

**Публикует:** `profiles.events.v1` через outbox.

**Получает:** основной домен не строится из Kafka; Brigade потребляет эти events.

## 13. Фоновые обработчики

Outbox relay. Expiry certifications может запускаться внутренним/background вызовом `ExpireWorkProfileCertifications`.

## 14. Внешние зависимости

PostgreSQL; Auth Service; Department Service.

## 15. Работа при отказах

- Auth/Department unavailable во время write validation → operation должна завершаться dependency error, а не сохранять непроверенную ссылку.
- Certification File ID является Логическая ссылка: удаление/недоступность File Service не должно разрушать профильную транзакция БД.
- Expiration process должен быть idempotent: повторный запуск не создаёт duplicate revoke grants.
- `processed_events` и outbox требуют retention policy.
- Изменение department фоновый обработчик-а может конфликтовать с активным brigade membership; это cross-service invariant и требует event/process coordination.

## 16. Инварианты

- один user -> один UserProfile и WorkProfile;
- worker не выполняет произвольные status transitions;
- revoked/expired certification не оставляет активный derived grant;
- dispatcher не читает чужой Department.

## 17. Особые случаи

Department dispatcher-а разрешается из его WorkProfile, а не доверяется request. Certification может требовать file. Effective skill различает MANUAL и CERTIFICATION source.

## 18. Sequence diagrams

Eraser DSL не встраивается в Markdown fenced-code, потому что Git Sync показывает такой блок как обычный код. Используются отдельные `.eraserdiagram`:

- [`profile-business-logic.eraserdiagram`](../diagrams/profile-business-logic.eraserdiagram)
- [`profile-sequence-2.eraserdiagram`](../diagrams/profile-sequence-2.eraserdiagram)
- [`profile-sequence.eraserdiagram`](../diagrams/profile-sequence.eraserdiagram)

## 19. ERD

- [`profile-erd.eraserdiagram`](../diagrams/profile-erd.eraserdiagram) — редактируемая ERD.

Полный список таблиц, полей, ограничений и индексов остаётся в разделе 5.

## 20. Известные ограничения реализации

- Brigade skill projection может кратковременно отставать.
- Internal-call semantics должны быть защищены сетевой границей.
- Batch operations требуют контроля нагрузки.

---

[К индексу сервисов](README.md) · [Индекс бизнес-логики](../reference/business-logic-index.md) · [Владение данными](../reference/data-владелецship.md)

# Brigade Service — подробная документация

> **Источник истины:** `automatic_system`, ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница построена по текущим models, service/repository, handlers, workers/consumers и migrations.

## 1. Назначение сервиса

Brigade Service — operational доменный контекст рабочих бригад. Он отвечает не просто за CRUD brigades, а за **готовность реального исполнителя к назначению на ticket**.

Он владеет:
- brigade aggregate;
- members и роли внутри brigade;
- availability каждого member;
- каталог навыков;
- brigade capabilities;
- schedule;
- service zones;
- state/история;
- local проекции Profile/Routing/Ticket events.

Он **не владеет**:
- Auth user;
- WorkProfile;
- Department;
- Ticket;
- Route.

Их IDs — logical references либо проекции.

## 2. Границы ответственности

**Владеет:** Brigade, members, member roles/availability, skill catalog, brigade skills, schedules, zones, история и локальные Profile/Routing/Ticket projections.

**Не владеет:** WorkProfile, Department, Ticket lifecycle, Route, текущий Location.

## 3. Внутреннее устройство

Основные файлы, определяющие реализацию этого доменного контекста:

```text
Brigade_Service/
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

Brigade statuses:

```text
ACTIVE
INACTIVE
AVAILABLE
BUSY
ON_ROUTE
ON_SITE
OFFLINE
ARCHIVED
```

`ACTIVE` и `AVAILABLE` — не одно и то же. `ACTIVE` описывает жизненный цикл, а `AVAILABLE/BUSY/ON_ROUTE/...` — операционное состояние.

Member availability также отдельна:

```text
AVAILABLE
UNAVAILABLE
```

Поэтому brigade может существовать и быть active, но не быть назначаемой из-за состава, расписания, location или состояния.

## 5. База данных

[Диаграмма вынесена в отдельный `.eraserdiagram`; см. разделы 18–19.]


### `brigades`

Aggregate root бригады.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, gen_random_uuid() | Первичный ключ сущности. |
| `department_id` | `UUID` | NOT NULL | Логическая ссылка на Department; задаёт organizational boundary. |
| `name` | `VARCHAR(255)` | NOT NULL | Название бригады. |
| `description` | `TEXT` | default `''` | Описание. |
| `status` | `VARCHAR(32)` | default `INACTIVE`, CHECK | `ACTIVE\|INACTIVE\|AVAILABLE\|BUSY\|ON_ROUTE\|ON_SITE\|OFFLINE\|ARCHIVED`. |
| `specialization` | `VARCHAR(255)` | NULL | Высокоуровневая специализация; не заменяет нормализованные skills. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMP` | default now() | Время последнего изменения записи. |
| `deactivated_at` | `TIMESTAMP` | NULL | Когда бригада была деактивирована. |
| `archived_at` | `TIMESTAMP` | NULL | Когда ушла в окончательный archive state. |

**Индексы и типовые запросы**

- `brigades_department_id_idx` — department выборки в заданном контексте.
- `brigades_status_idx` — operational availability filtering.
- Partial UNIQUE `(department_id, lower(name)) WHERE status <> ARCHIVED` — одинаковое active имя нельзя создать дважды, архивное имя можно переиспользовать.

### `brigade_members`

Текущий состав и operational availability отдельных участников.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `brigade_id` | `UUID` | FK → brigades, CASCADE | Логическая ссылка на Brigade Service либо локальный FK, если таблица принадлежит Brigade Service. |
| `user_id` | `UUID` | NOT NULL | Logical Auth user reference. |
| `profile_id` | `UUID` | NULL | Logical Profile reference. |
| `role` | `VARCHAR(32)` | CHECK | `LEAD\|DRIVER\|TECHNICIAN\|TRAINEE`. |
| `active` | `BOOLEAN` | default true | Soft membership жизненный цикл. |
| `availability_status` | `VARCHAR(32)` | default `AVAILABLE` | `AVAILABLE\|UNAVAILABLE`; отдельный от brigade status. |
| `availability_status_changed_at` | `TIMESTAMP` | default now() | Для operational freshness/audit. |
| `joined_at` | `TIMESTAMP` | default now() | Метка времени доменного события или изменения состояния. |
| `left_at` | `TIMESTAMP` | NULL | Когда membership закрыто. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMP` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- Partial UNIQUE `(brigade_id,user_id) WHERE active=true` — один active membership пользователя в конкретной brigade.
- Partial UNIQUE `(brigade_id,profile_id) WHERE active=true` — защита duplicate profile membership.
- `role`, `availability_status` — readiness queries.

### `brigade_member_history`

Audit состава бригады.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `brigade_id` | `UUID` | FK → brigades | Логическая ссылка на Brigade Service либо локальный FK, если таблица принадлежит Brigade Service. |
| `member_id` | `UUID` | NULL, FK → brigade_members SET NULL | История сохраняется даже если member row исчезнет. |
| `user_id` | `UUID` | NOT NULL | Snapshot user identity. |
| `profile_id` | `UUID` | NULL | Snapshot profile reference. |
| `action` | `VARCHAR(32)` | CHECK | `ADDED\|REMOVED\|ROLE_CHANGED`. |
| `old_role` | `VARCHAR(32)` | NULL |  |
| `new_role` | `VARCHAR(32)` | NULL |  |
| `changed_by_user_id` | `UUID` | NULL | Actor. |
| `request_id` | `VARCHAR(128)` | NULL | Correlation. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |

**Индексы и типовые запросы**

- `brigade_id`, `member_id`, `user_id`, `created_at`, `request_id` indexes поддерживают audit queries.

### `brigade_member_status_history`

История availability отдельных участников.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `brigade_id` | `UUID` | FK → brigades | Логическая ссылка на Brigade Service либо локальный FK, если таблица принадлежит Brigade Service. |
| `member_id` | `UUID` | NULL, FK → brigade_members SET NULL | Идентификатор связанной сущности. |
| `user_id` | `UUID` | NOT NULL | Логический/локальный идентификатор пользователя; если FK не объявлен, владелец пользователя находится в Auth Service. |
| `from_status` | `VARCHAR(32)` | NULL |  |
| `to_status` | `VARCHAR(32)` | NOT NULL |  |
| `reason` | `TEXT` | default `''` |  |
| `changed_by_user_id` | `UUID` | NULL | Идентификатор связанной сущности. |
| `request_id` | `VARCHAR(128)` | NULL | Correlation identifier входного запроса для трассировки цепочки операций. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |

### `skills`

Глобальный каталог skills, которым владеет Brigade Service.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `code` | `VARCHAR(100)` | NOT NULL; unique lower(code) | Стабильный machine code skill. |
| `name` | `VARCHAR(255)` | NOT NULL |  |
| `description` | `TEXT` | default `''` |  |
| `active` | `BOOLEAN` | default true | Soft deactivate без разрушения истории. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMP` | default now() | Время последнего изменения записи. |

### `brigade_skills`

Явные capabilities целой бригады.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `brigade_id` | `UUID` | FK → brigades | Логическая ссылка на Brigade Service либо локальный FK, если таблица принадлежит Brigade Service. |
| `skill_id` | `UUID` | FK → skills RESTRICT | Идентификатор связанной сущности. |
| `active` | `BOOLEAN` | default true | Булевый флаг состояния/поведения. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMP` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- Partial UNIQUE `(brigade_id,skill_id) WHERE active=true` — один active capability.

**Замечания**

Это capability aggregate-level. Он не обязан автоматически равняться union skills всех members; такая политика может быть отдельным business rule.

### `brigade_schedule`

Рабочие интервалы бригады.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `brigade_id` | `UUID` | FK → brigades | Логическая ссылка на Brigade Service либо локальный FK, если таблица принадлежит Brigade Service. |
| `day_of_week` | `SMALLINT` | 1..7 | День недели. |
| `starts_at` | `TIME` | NOT NULL | Метка времени доменного события или изменения состояния. |
| `ends_at` | `TIME` | NOT NULL; starts_at != ends_at | Метка времени доменного события или изменения состояния. |
| `timezone` | `VARCHAR(64)` | default `Europe/Moscow` | Timezone обязательна, иначе расписание неоднозначно. |
| `active` | `BOOLEAN` | default true | Булевый флаг состояния/поведения. |
| `valid_from` | `DATE` | NULL | Начало периода действия schedule. |
| `valid_to` | `DATE` | NULL; >= valid_from |  |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMP` | default now() | Время последнего изменения записи. |

### `brigade_status_history`

История машиной состояний brigade.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `brigade_id` | `UUID` | FK → brigades | Логическая ссылка на Brigade Service либо локальный FK, если таблица принадлежит Brigade Service. |
| `from_status` | `VARCHAR(32)` | NULL, CHECK |  |
| `to_status` | `VARCHAR(32)` | NOT NULL, CHECK |  |
| `reason` | `TEXT` | default `''` |  |
| `changed_by_user_id` | `UUID` | NULL | Идентификатор связанной сущности. |
| `request_id` | `VARCHAR(128)` | NULL | Correlation identifier входного запроса для трассировки цепочки операций. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |

### `brigade_zones`

PostGIS service areas конкретной brigade.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `brigade_id` | `UUID` | FK → brigades | Логическая ссылка на Brigade Service либо локальный FK, если таблица принадлежит Brigade Service. |
| `department_id` | `UUID` | NOT NULL | Denormalized logical department для область доступаd geo queries. |
| `name` | `VARCHAR(255)` | NOT NULL |  |
| `zone` | `GEOGRAPHY(GEOMETRY,4326)` | NOT NULL; Polygon/MultiPolygon | WGS84 зона обслуживания. |
| `priority` | `INT` | default 0 | Приоритет overlapping zones. |
| `active` | `BOOLEAN` | default true | Булевый флаг состояния/поведения. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMP` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- `zone` GiST — spatial проверки попадания точки в полигон queries.
- `department_id`, `brigade_id`, `active`, `priority` — область доступаd selection.

### `inbox_events`

Inbox для Profile events.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `event_id` | `UUID` | PK | Уникальный идентификатор события для дедупликации и идемпотентной обработки. |
| `source_service` | `VARCHAR(100)` | NOT NULL |  |
| `topic` | `VARCHAR(255)` | NOT NULL | Kafka topic-источник или назначение события. |
| `partition_id` | `INTEGER` | NOT NULL | Kafka partition, из которой получено событие. |
| `message_offset` | `BIGINT` | NOT NULL | Kafka offset; вместе с topic/partition используется для дедупликации. |
| `event_type` | `VARCHAR(128)` | NOT NULL | Тип доменного/интеграционного события. |
| `event_version` | `INTEGER` | default 1 |  |
| `occurred_at` | `TIMESTAMPTZ` | NOT NULL | Метка времени доменного события или изменения состояния. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять контракт события без жёсткой табличной схемы. |
| `processed_at` | `TIMESTAMPTZ` | default now() | Время, когда потребитель закончил обработку события. |

**Индексы и типовые запросы**

- UNIQUE `(topic,partition_id,message_offset)` — broker-position dedup.
- `event_id` PK — semantic event dedup.

### `brigade_member_skills`

Локальная проекция effective skills членов brigade из Profile events.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `brigade_id` | `UUID` | FK → brigades | Логическая ссылка на Brigade Service либо локальный FK, если таблица принадлежит Brigade Service. |
| `member_id` | `UUID` | FK → brigade_members | Идентификатор связанной сущности. |
| `work_profile_id` | `UUID` | NOT NULL | Source фоновый обработчик profile. |
| `skill_id` | `UUID` | NOT NULL | Идентификатор связанной сущности. |
| `source_grant_id` | `UUID` | NOT NULL | ID Profile skill grant. |
| `proficiency_level` | `VARCHAR(100)` | NULL |  |
| `valid_until` | `TIMESTAMPTZ` | NULL |  |
| `active` | `BOOLEAN` | default true | Булевый флаг состояния/поведения. |
| `work_profile_active` | `BOOLEAN` | default true | проекция work-profile жизненный цикл. |
| `source_occurred_at` | `TIMESTAMPTZ` | NOT NULL | Event ordering/freshness. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- UNIQUE `(member_id,source_grant_id)` — один projected grant.
- Partial `(brigade_id,skill_id) WHERE active=true` — readiness lookup.
- `work_profile_id` — rebuild/reconciliation по фоновый обработчик.

### `routing_inbox_events`

Dedup inbox routing events.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `event_id` | `UUID` | PK | Уникальный идентификатор события для дедупликации и идемпотентной обработки. |
| `event_type` | `VARCHAR(128)` | NOT NULL | Тип доменного/интеграционного события. |
| `topic` | `VARCHAR(255)` | NOT NULL | Kafka topic-источник или назначение события. |
| `partition_id` | `INT` | NOT NULL | Kafka partition, из которой получено событие. |
| `message_offset` | `BIGINT` | NOT NULL | Kafka offset; вместе с topic/partition используется для дедупликации. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять контракт события без жёсткой табличной схемы. |
| `processed_at` | `TIMESTAMP` | default now() | Время, когда потребитель закончил обработку события. |

### `brigade_route_projection`

Текущий route state бригады, полученный асинхронно от Routing.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `brigade_id` | `UUID` | PK, FK → brigades | Одна текущий route проекция на brigade. |
| `route_id` | `UUID` | NOT NULL, UNIQUE | Route aggregate ID. |
| `ticket_id` | `UUID` | NOT NULL | Логическая ссылка на Ticket Service либо локальный FK внутри Ticket domain. |
| `route_status` | `VARCHAR(32)` | CHECK | `PLANNED\|ACTIVE\|COMPLETED\|CANCELLED`. |
| `revision` | `INT` | NOT NULL | Version для защиты от stale event. |
| `source_updated_at` | `TIMESTAMPTZ` | NOT NULL | Timestamp source aggregate. |
| `updated_at` | `TIMESTAMP` | default now() | Когда проекция обновилась. |

### `ticket_inbox_events`

Dedup inbox ticket жизненный цикл events.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `event_id` | `UUID` | PK | Уникальный идентификатор события для дедупликации и идемпотентной обработки. |
| `event_type` | `VARCHAR(128)` | NOT NULL | Тип доменного/интеграционного события. |
| `topic` | `VARCHAR(255)` | NOT NULL | Kafka topic-источник или назначение события. |
| `partition_id` | `INT` | NOT NULL | Kafka partition, из которой получено событие. |
| `message_offset` | `BIGINT` | NOT NULL | Kafka offset; вместе с topic/partition используется для дедупликации. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять контракт события без жёсткой табличной схемы. |
| `processed_at` | `TIMESTAMP` | default now() | Время, когда потребитель закончил обработку события. |

### Почему модель сделана именно так

Brigade aggregate разделён на membership, skills, schedule, zones и histories; inbox/projection tables устраняют cross-service joins.

Логические UUID другого сервиса не превращаются в cross-service FK: такая целостность проверяется доменным вызовом, событием или reconciliation.

## 6. Машины состояний

Brigade: `ACTIVE`, `INACTIVE`, `AVAILABLE`, `BUSY`, `ON_ROUTE`, `ON_SITE`, `OFFLINE`, `ARCHIVED`. `AVAILABLE` требует readiness. Member availability — отдельное `AVAILABLE/UNAVAILABLE`.

### Связанные flow-схемы

- [`brigade-business-logic.eraserdiagram`](../diagrams/brigade-business-logic.eraserdiagram)

## 7. Полная бизнес-логика

### 7.1. Все операции текущего Service layer

| Операция | Назначение | Проверки | Изменения / эффекты |
|---|---|---|---|
| `CreateBrigade` | Создание сущности/факта | validation, auth, uniqueness/текущее состояние | локальная запись; история/outbox/derived effects где предусмотрено |
| `GetBrigadeByID` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `ListBrigades` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `UpdateBrigade` | Изменение состояния | текущая сущность + auth + доменные проверки | UPDATE/история/outbox/derived effects |
| `DeactivateBrigade` | Удаление/деактивация | auth + protective invariants | локальное удаление/изменение состояния + cleanup/event |
| `ArchiveBrigade` | Доменная операция | validation + authorization | изменение/чтение по service logic |
| `SetBrigadeStatus` | Доменный transition | текущее состояние + auth | status/история/outbox/побочные эффекты |
| `GetBrigadeStatusHistory` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `GetAvailableBrigades` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `CheckBrigadeCanHandleTicket` | Проверка/вычисление | input/dependency validation | обычно read/compute |
| `AddBrigadeMember` | Доменная операция | validation + authorization | изменение/чтение по service logic |
| `RemoveBrigadeMember` | Удаление/деактивация | auth + protective invariants | локальное удаление/изменение состояния + cleanup/event |
| `ChangeBrigadeMemberRole` | Доменный transition | текущее состояние + auth | status/история/outbox/побочные эффекты |
| `SetBrigadeMemberAvailability` | Доменный transition | текущее состояние + auth | status/история/outbox/побочные эффекты |
| `ListBrigadeMembers` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `GetBrigadeMemberHistory` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `GetBrigadeMemberStatusHistory` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `GetBrigadeByUserID` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `CreateSkill` | Создание сущности/факта | validation, auth, uniqueness/текущее состояние | локальная запись; история/outbox/derived effects где предусмотрено |
| `UpdateSkill` | Изменение состояния | текущая сущность + auth + доменные проверки | UPDATE/история/outbox/derived effects |
| `DeactivateSkill` | Удаление/деактивация | auth + protective invariants | локальное удаление/изменение состояния + cleanup/event |
| `ListSkills` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `AddBrigadeSkill` | Доменная операция | validation + authorization | изменение/чтение по service logic |
| `RemoveBrigadeSkill` | Удаление/деактивация | auth + protective invariants | локальное удаление/изменение состояния + cleanup/event |
| `ListBrigadeSkills` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `SetBrigadeSchedule` | Доменный transition | текущее состояние + auth | status/история/outbox/побочные эффекты |
| `ListBrigadeSchedule` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `CreateBrigadeZone` | Создание сущности/факта | validation, auth, uniqueness/текущее состояние | локальная запись; история/outbox/derived effects где предусмотрено |
| `UpdateBrigadeZone` | Изменение состояния | текущая сущность + auth + доменные проверки | UPDATE/история/outbox/derived effects |
| `DeleteBrigadeZone` | Удаление/деактивация | auth + protective invariants | локальное удаление/изменение состояния + cleanup/event |
| `ListBrigadeZones` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `CheckBrigadeCoversPoint` | Проверка/вычисление | input/dependency validation | обычно read/compute |
| `FindBrigadesByPoint` | Доменная операция | validation + authorization | изменение/чтение по service logic |

Brigade Service владеет Brigade aggregate, участниками, навыками, расписанием и зонами обслуживания. Для Dispatch статус `AVAILABLE` означает фактическую готовность, а не только значение поля.

### Создание Brigade

1. Валидируется input.
2. Проверяется actor role/Department область доступа.
3. Department Service вызывается синхронно; временные ошибки допускают ограниченный retry.
4. Department обязан иметь статус `ACTIVE`.
5. Repository создаёт Brigade; duplicate возвращается как `ErrAlreadyExists`.

### Чтение и область доступа

`GetBrigadeByID`:
- admin/dispatcher проходят Department-check;
- worker может читать свою активную Brigade через `GetBrigadeByUserID(OnlyActive=true)`.

`ListBrigades`:
- admin видит общий набор;
- dispatcher автоматически ограничивается своим Department;
- произвольная роль не может обойти organizational область доступа.

### Статус и readiness

`SetBrigadeStatus` загружает текущую Brigade, проверяет права и запускает `checkStatusReadiness`.

Для перехода в `ACTIVE` repository возвращает причины базовой неготовности. Для `AVAILABLE` дополнительно запрещено исходное состояние `INACTIVE/ARCHIVED`, после чего выполняется более строгий readiness check.

[Диаграмма вынесена в отдельный `.eraserdiagram`; см. разделы 18–19.]

### Добавление участника

`AddBrigadeMember` выполняет цепочку:
1. Validate input и Brigade область доступа.
2. Если Profile integration обязательна, отсутствие Profile client → `ErrDependencyUnavailable`.
3. `Profile.CheckProfileCanJoinBrigade` должен вернуть `allowed=true`.
4. Из ответа берутся canonical `user_id/work_profile_id`.
5. Profile отдаёт effective skills.
6. Skills преобразуются в локальную `brigade_member_skills` projection.
7. Проверяется, что user ещё не имеет другой активной membership.
8. Repository транзакционно создаёт membership/история/projection rows.

Инвариант: один user не должен одновременно состоять в двух активных Brigade.

### Удаление участника

`RemoveBrigadeMember` выполняет `checkCanRemoveMember`. Текущие tests отдельно защищают случай удаления последнего активного участника. Активная Brigade не должна остаться формально доступной без рабочего состава.

### Роли и доступность участников

`ChangeBrigadeMemberRole` и `SetBrigadeMemberAvailability` проходят через доменные repository-операции и историю, а не прямой SQL patch.

### Навыки

Brigade владеет глобальным каталогом `skills` и `brigade_skills`. Навыки работников приходят из Profile как проекция и не становятся самостоятельным источником истины.

### `CheckBrigadeCanHandleTicket`

Проверка объединяет:
- Department;
- status/readiness;
- required skills;
- service zone/coordinates;
- прочие причины repository readiness.

Dispatch вызывает её повторно непосредственно перед Reserve: Preview может устареть из-за параллельного назначения.

### Расписание и зоны

Archived Brigade не должна получать новые operational settings. `CreateBrigadeZone` дополнительно требует совпадения `zone.department_id == brigade.department_id`. Геопроверки выполняются PostGIS.

### Kafka projections

Brigade consumes:
- `profiles.events.v1` — worker/profile skills;
- `routing.events.v1` — route projection;
- `tickets.events.v1` — ticket lifecycle.

Inbox/dedup tables позволяют повторно получить Kafka message без повторного применения domain change.

### Ключевые инварианты

- Brigade принадлежит одному Department;
- создать Brigade можно только в активном Department;
- `AVAILABLE` требует readiness;
- archived Brigade не участвует в operational mutations;
- один user — максимум одна активная membership;
- нельзя безусловно удалить последнего активного member;
- zone Department совпадает с Brigade Department;
- Dispatch повторно валидирует Brigade перед `BUSY`.

## 8. Авторизация

Основные mutations — admin/dispatcher; dispatcher ограничен ActorDepartmentID. Worker может читать собственную активную Brigade/состав/расписание. Skill catalog mutate — admin.

Gateway-auth не заменяет доменные проверки: владелецship, Department/Brigade область доступа и текущее состояние проверяются там, где сервис владеет моделью.

## 9. Транзакционные границы

Membership/status/skills/zones/история/outbox — локальные transactions. Profile/Department checks до commit.

ACID заканчивается на локальном хранилище сервиса. gRPC/Kafka/S3/SMTP вызовы не являются частью PostgreSQL transaction.

## 10. Конкурентный доступ

Unique active membership + DB constraints. Dispatch повторно делает capability check перед Reserve, потому что Preview может устареть.

## 11. Идемпотентность

Write-команды используют idempotency; Profile/Routing/Ticket consumers — inbox dedup.

## 12. Kafka

**Публикует:** `brigades.events.v1`.

**Получает:** `profiles.events.v1`, `routing.events.v1`, `tickets.events.v1`, обновляет inbox/projections.

## 13. Фоновые обработчики

Outbox relay + три Kafka consumer paths для проекций.

## 14. Внешние зависимости

PostgreSQL/PostGIS; Department Service; Profile Service; Kafka.

## 15. Работа при отказах

- Department/Profile unavailable на write validation: fail closed для создания несогласованной entity.
- Kafka duplicate: inbox/event ID prevents double проекция update.
- Kafka out-of-order: route проекция использует `revision/source_updated_at`.
- Stale profile grant: `valid_until`, `active`, `work_profile_active` должны исключать capability.
- Race двух Dispatch operations: database/Dispatch reservation + brigade переход состояния должны предотвращать double assignment.
- Archived brigade не должна возвращаться в candidate selection.

## 16. Инварианты

- один user максимум в одной активной Brigade;
- AVAILABLE требует readiness;
- zone Department совпадает с Brigade Department;
- capability перепроверяется перед reservation.

## 17. Особые случаи

Worker read-own-Brigade разрешён отдельно от admin/dispatcher path. Удаление последнего активного member защищено. Profile skills остаются authoritative в Profile.

## 18. Sequence diagrams

Eraser DSL не встраивается в Markdown fenced-code, потому что Git Sync показывает такой блок как обычный код. Используются отдельные `.eraserdiagram`:

- [`brigade-business-logic.eraserdiagram`](../diagrams/brigade-business-logic.eraserdiagram)
- [`brigade-sequence-2.eraserdiagram`](../diagrams/brigade-sequence-2.eraserdiagram)
- [`brigade-sequence.eraserdiagram`](../diagrams/brigade-sequence.eraserdiagram)

## 19. ERD

- [`brigade-erd.eraserdiagram`](../diagrams/brigade-erd.eraserdiagram) — редактируемая ERD.

Полный список таблиц, полей, ограничений и индексов остаётся в разделе 5.

## 20. Известные ограничения реализации

- Readiness зависит от быстро меняющихся данных.
- Нет distributed transaction с Profile/Department.
- Skill projection eventual-consistent.

---

[К индексу сервисов](README.md) · [Индекс бизнес-логики](../reference/business-logic-index.md) · [Владение данными](../reference/data-владелецship.md)

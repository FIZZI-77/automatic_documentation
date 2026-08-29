# Brigade Service — Подробное устройство

> **Источник истины:** `test` @ `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница сверена с текущими моделями, сервисной логикой, репозиториями данных, миграциями и фактической конфигурацией зависимостей при запуске.


## Структура исходного кода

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

## 1. Назначение и зона ответственности

Brigade Service — operational доменный контекст рабочих бригад. Он отвечает не просто за CRUD brigades, а за **готовность реального исполнителя к назначению на ticket**.

Он владеет:
- brigade aggregate;
- members и роли внутри brigade;
- availability каждого member;
- каталог навыков;
- brigade capabilities;
- schedule;
- service zones;
- state/history;
- local проекции Profile/Routing/Ticket events.

Он **не владеет**:
- Auth user;
- WorkProfile;
- Department;
- Ticket;
- Route.

Их IDs — logical references либо проекции.

## 2. Внутреннее устройство

```text
gRPC Handler
   |
   +--> BrigadeService
   +--> MemberService
   +--> SkillService
   +--> ScheduleService
   +--> ZoneService
             |
             v
       Repositories
             |
        PostgreSQL/PostGIS

Kafka consumers
   -> inbox tables
   -> локальная проекцияs
```

Синхронные зависимости:
- Department Service;
- Profile Service.

Async dependencies:
- `profiles.events.v1`;
- `routing.events.v1`;
- `tickets.events.v1`.

производитель:
- `brigades.events.v1`.

## 3. Модель состояния агрегата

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

`ACTIVE` и `AVAILABLE` — не одно и то же. `ACTIVE` описывает жизненный цикл, а `AVAILABLE/BUSY/ON_ROUTE/...` — operational state.

Member availability также отдельна:

```text
AVAILABLE
UNAVAILABLE
```

Поэтому brigade может существовать и быть active, но не быть назначаемой из-за состава, расписания, location или состояния.

## 4. Модель данных

```entity-relationship-diagram
notation crows-feet
typeface clean
brigades [icon: users, color: blue] {
  id uuid pk
  department_id uuid
  name varchar
  status varchar
  specialization varchar
}
brigade_members [icon: user, color: blue] {
  id uuid pk
  brigade_id uuid fk
  user_id uuid
  profile_id uuid
  role varchar
  active bool
  availability_status varchar
}
skills [icon: wrench, color: purple] {
  id uuid pk
  code varchar unique
  name varchar
  active bool
}
brigade_skills {
  id uuid pk
  brigade_id uuid fk
  skill_id uuid fk
  active bool
}
brigade_schedule [icon: calendar, color: orange] {
  id uuid pk
  brigade_id uuid fk
  day_of_week smallint
  starts_at time
  ends_at time
  timezone varchar
  active bool
}
brigade_zones [icon: map, color: green] {
  id uuid pk
  brigade_id uuid fk
  department_id uuid
  zone geography
  priority int
  active bool
}
brigade_member_skills [icon: sparkles, color: green] {
  id uuid pk
  brigade_id uuid fk
  member_id uuid fk
  work_profile_id uuid
  skill_id uuid
  source_grant_id uuid
  active bool
}
brigade_route_projection [icon: route, color: purple] {
  brigade_id uuid pk
  route_id uuid unique
  ticket_id uuid
  route_status varchar
  revision int
}
brigades.id < brigade_members.brigade_id
brigades.id < brigade_skills.brigade_id
skills.id < brigade_skills.skill_id
brigades.id < brigade_schedule.brigade_id
brigades.id < brigade_zones.brigade_id
brigades.id < brigade_member_skills.brigade_id
brigade_members.id < brigade_member_skills.member_id
brigades.id - brigade_route_projection.brigade_id
```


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
| `department_id` | `UUID` | NOT NULL | Denormalized logical department для scoped geo queries. |
| `name` | `VARCHAR(255)` | NOT NULL |  |
| `zone` | `GEOGRAPHY(GEOMETRY,4326)` | NOT NULL; Polygon/MultiPolygon | WGS84 зона обслуживания. |
| `priority` | `INT` | default 0 | Приоритет overlapping zones. |
| `active` | `BOOLEAN` | default true | Булевый флаг состояния/поведения. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMP` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- `zone` GiST — spatial проверки попадания точки в полигон queries.
- `department_id`, `brigade_id`, `active`, `priority` — scoped selection.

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
| `brigade_id` | `UUID` | PK, FK → brigades | Одна current route проекция на brigade. |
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


## 5. Публичные и прикладные методы

| Подсистема | Основные методы | Назначение |
| --- | --- | --- |
| Brigade aggregate | `CreateBrigade`, `GetBrigadeByID`, `ListBrigades`, `UpdateBrigade`, `DeactivateBrigade`, `ArchiveBrigade`, `SetBrigadeStatus`, `GetBrigadeStatusHistory` | жизненный цикл aggregate и машиной состояний. |
| Dispatch/readiness | `GetAvailableBrigades`, `CheckBrigadeCanHandleTicket` | Кандидаты и проверка operational capability. |
| Members | `AddBrigadeMember`, `RemoveBrigadeMember`, `ChangeBrigadeMemberRole`, `SetBrigadeMemberAvailability`, `List...`, history methods, `GetBrigadeByUserID` | Состав и availability. |
| Skills | `CreateSkill`, `UpdateSkill`, `DeactivateSkill`, `ListSkills`, `Add/Remove/ListBrigadeSkill` | Глобальный catalogue + brigade capabilities. |
| Schedule | `SetBrigadeSchedule`, `ListBrigadeSchedule` | Рабочие интервалы. |
| Zones | `Create/Update/Delete/ListBrigadeZone`, `CheckBrigadeCoversPoint`, `FindBrigadesByPoint` | PostGIS service areas. |


## 6. Добавление участника в бригаду

```sequence-diagram
typeface clean
autoNumber on
Admin [icon: user] > Gateway [icon: gateway]: Add brigade member
Gateway > Brigade [icon: server]: AddBrigadeMember
Brigade > PostgreSQL [icon: postgresql]: Load brigade
Brigade > Profile [icon: server]: Check/resolve work profile if required
Brigade > Brigade: validate department + role + active membership
Brigade > PostgreSQL: BEGIN
Brigade > PostgreSQL: INSERT brigade_members
Brigade > PostgreSQL: INSERT brigade_member_history(ADDED)
Brigade > PostgreSQL: seed member-skill projection
Brigade > PostgreSQL: INSERT outbox event
Brigade > PostgreSQL: COMMIT
Brigade > Gateway: member
```


При добавлении фоновый обработчик-а сервис должен проверить не только UUID format, но и business compatibility: active WorkProfile и совпадающий department. Именно поэтому direct SQL FK на Profile DB не заменяет service-level validation.

## 7. Готовность бригады к назначению

```sequence-diagram
typeface clean
autoNumber on
Dispatch [icon: server] > Brigade [icon: users]: GetAvailableBrigades
Brigade > PostgreSQL [icon: postgresql]: filter department/status/skills/zones
Brigade > Dispatch: candidates
Dispatch > Brigade: CheckBrigadeCanHandleTicket
Brigade > PostgreSQL: check status + zone + required skills + roles
Brigade > Dispatch: CanHandle + reasons
Dispatch > Brigade: SetBrigadeStatus(BUSY)
Brigade > PostgreSQL: state transition + history + outbox
Brigade > Dispatch: reserved
```


`CheckBrigadeCanHandleTicket` объединяет несколько invariants:
1. brigade существует;
2. принадлежит department заявки;
3. жизненный цикл/operational status допускает assignment;
4. ticket location попадает в service zone, если zones обязательны;
5. brigade имеет required skills;
6. active members покрывают required roles;
7. projected фоновый обработчик skills ещё действительны.

Возвращение списка `Reasons` вместо только boolean полезно для UI/dispatcher explanation.

## 8. Проекции и зачем они нужны

### Проекция Profile

`brigade_member_skills` позволяет отвечать на skill/readiness queries без synchronous fan-out к Profile для каждого кандидата. Источник истины остаётся Profile, а Brigade хранит operational проекция.

### Проекция Routing

`brigade_route_projection` позволяет Brigade понимать route жизненный цикл без прямого gRPC клиента к Routing.

### Inbox событий Ticket

Ticket жизненный цикл events помогают синхронизировать brigade state после завершения/cancel заявки.

Это пример осознанного перехода от runtime coupling к **eventual consistency + local модели для чтения**.

## 9. Пространственная модель

`brigade_zones.zone` использует PostGIS geography SRID 4326 и GiST. Это позволяет выполнять проверки попадания точки в полигон/coverage checks в БД, а не загружать GeoJSON и обходить polygons в Go.

`department_id` дублируется в zone намеренно для department-scoped geo queries.

## 10. Модель истории

Изменения состава/status не теряются:
- `brigade_status_history`;
- `brigade_member_history`;
- `brigade_member_status_history`.

Это важно для:
- расследования неправильного assignment;
- operational analytics;
- audit;
- восстановления последовательности state transitions.

## 11. Идемпотентность и события

Domain write должен быть совместим с idempotency key и Transactional Outbox. Повторный Gateway request не должен создать второго member/status transition, а publish failure не должен откатить уже committed business state.

## Полная бизнес-логика и инварианты

Brigade Service владеет Brigade aggregate, участниками, навыками, расписанием и зонами обслуживания. Для Dispatch статус `AVAILABLE` означает фактическую готовность, а не только значение поля.

### Создание Brigade

1. Валидируется input.
2. Проверяется actor role/Department scope.
3. Department Service вызывается синхронно; временные ошибки допускают ограниченный retry.
4. Department обязан иметь статус `ACTIVE`.
5. Repository создаёт Brigade; duplicate возвращается как `ErrAlreadyExists`.

### Чтение и scope

`GetBrigadeByID`:
- admin/dispatcher проходят Department-check;
- worker может читать свою активную Brigade через `GetBrigadeByUserID(OnlyActive=true)`.

`ListBrigades`:
- admin видит общий набор;
- dispatcher автоматически ограничивается своим Department;
- произвольная роль не может обойти organizational scope.

### Статус и readiness

`SetBrigadeStatus` загружает текущую Brigade, проверяет права и запускает `checkStatusReadiness`.

Для перехода в `ACTIVE` repository возвращает причины базовой неготовности. Для `AVAILABLE` дополнительно запрещено исходное состояние `INACTIVE/ARCHIVED`, после чего выполняется более строгий readiness check.

```flow-chart
typeface clean
Inactive [label: INACTIVE, color: gray]
Active [label: ACTIVE, color: blue]
Available [label: AVAILABLE, color: green]
Busy [label: BUSY, color: orange]
OnRoute [label: ON_ROUTE, color: purple]
OnSite [label: ON_SITE, color: purple]
Archived [label: ARCHIVED, color: red]
Inactive > Active: readiness OK
Active > Available: readiness OK
Available > Busy: dispatch reservation
Busy > OnRoute: assigned
OnRoute > OnSite: arrived
Busy > Available: release/compensation
Active > Archived: admin
```

### Добавление участника

`AddBrigadeMember` выполняет цепочку:
1. Validate input и Brigade scope.
2. Если Profile integration обязательна, отсутствие Profile client → `ErrDependencyUnavailable`.
3. `Profile.CheckProfileCanJoinBrigade` должен вернуть `allowed=true`.
4. Из ответа берутся canonical `user_id/work_profile_id`.
5. Profile отдаёт effective skills.
6. Skills преобразуются в локальную `brigade_member_skills` projection.
7. Проверяется, что user ещё не имеет другой активной membership.
8. Repository транзакционно создаёт membership/history/projection rows.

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

## 12. Сценарии отказов

- Department/Profile unavailable на write validation: fail closed для создания несогласованной entity.
- Kafka duplicate: inbox/event ID prevents double проекция update.
- Kafka out-of-order: route проекция использует `revision/source_updated_at`.
- Stale profile grant: `valid_until`, `active`, `work_profile_active` должны исключать capability.
- Race двух Dispatch operations: database/Dispatch reservation + brigade state transition должны предотвращать double assignment.
- Archived brigade не должна возвращаться в candidate selection.

## 13. Связанные разделы

- [Profile](profile.md)
- [Department](department.md)
- [Dispatch](dispatch.md)
- [Ticket](ticket.md)
- [Routing](routing.md)
- [Kafka architecture](../architecture/kafka-event-architecture.md)


---

## Исходники диаграмм

Эти же диаграммы сохранены отдельно в `.eraserdiagram`, чтобы их можно было редактировать как diagram-as-code:

- [`brigade-erd.eraserdiagram`](../diagrams/brigade-erd.eraserdiagram)
- [`brigade-sequence-2.eraserdiagram`](../diagrams/brigade-sequence-2.eraserdiagram)
- [`brigade-sequence.eraserdiagram`](../diagrams/brigade-sequence.eraserdiagram)

## Дополнительная схема бизнес-логики

- [`brigade-business-logic.eraserdiagram`](../diagrams/brigade-business-logic.eraserdiagram) — основная схема бизнес-процесса.

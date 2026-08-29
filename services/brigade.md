# Brigade Service — Detailed Design

> **Source of truth:** `test` @ `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница сверена с текущими models/service/repository/migrations и runtime wiring.


## Source layout

Основные source-of-truth файлы этого bounded context:

```text
Brigade_Service/
├── models/                 domain structures, enums, input/result DTO
├── src/core/service/       business/application logic
├── src/core/repository/    persistence queries and transactional operations
├── src/core/handler/       gRPC transport mapping (если выделен отдельной папкой)
├── src/cmd/server/         bootstrap, dependencies, workers/consumers
└── scheme/                 SQL/ClickHouse migrations
```

При расхождении старого README с реализацией приоритет имеют `models`, `src/core/service`, runtime wiring в `src/cmd/server` и `scheme`.

## 1. Responsibility

Brigade Service — operational bounded context рабочих бригад. Он отвечает не просто за CRUD brigades, а за **готовность реального исполнителя к назначению на ticket**.

Он владеет:
- brigade aggregate;
- members и роли внутри brigade;
- availability каждого member;
- skill catalogue;
- brigade capabilities;
- schedule;
- service zones;
- state/history;
- local projections Profile/Routing/Ticket events.

Он **не владеет**:
- Auth user;
- WorkProfile;
- Department;
- Ticket;
- Route.

Их IDs — logical references либо projections.

## 2. Internal architecture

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
   -> local projections
```

Sync dependencies:
- Department Service;
- Profile Service.

Async dependencies:
- `profiles.events.v1`;
- `routing.events.v1`;
- `tickets.events.v1`.

Producer:
- `brigades.events.v1`.

## 3. Aggregate state model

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

`ACTIVE` и `AVAILABLE` — не одно и то же. `ACTIVE` описывает lifecycle, а `AVAILABLE/BUSY/ON_ROUTE/...` — operational state.

Member availability также отдельна:

```text
AVAILABLE
UNAVAILABLE
```

Поэтому brigade может существовать и быть active, но не быть назначаемой из-за состава, расписания, location или состояния.

## 4. Database model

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
| `id` | `UUID` | PK, gen_random_uuid() | Primary key сущности. |
| `department_id` | `UUID` | NOT NULL | Logical reference на Department; задаёт organizational boundary. |
| `name` | `VARCHAR(255)` | NOT NULL | Название бригады. |
| `description` | `TEXT` | default `''` | Описание. |
| `status` | `VARCHAR(32)` | default `INACTIVE`, CHECK | `ACTIVE\|INACTIVE\|AVAILABLE\|BUSY\|ON_ROUTE\|ON_SITE\|OFFLINE\|ARCHIVED`. |
| `specialization` | `VARCHAR(255)` | NULL | Высокоуровневая специализация; не заменяет нормализованные skills. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и retention/query patterns. |
| `updated_at` | `TIMESTAMP` | default now() | Время последнего изменения записи. |
| `deactivated_at` | `TIMESTAMP` | NULL | Когда бригада была деактивирована. |
| `archived_at` | `TIMESTAMP` | NULL | Когда ушла в окончательный archive state. |

**Индексы и query patterns**

- `brigades_department_id_idx` — department scoped lists.
- `brigades_status_idx` — operational availability filtering.
- Partial UNIQUE `(department_id, lower(name)) WHERE status <> ARCHIVED` — одинаковое active имя нельзя создать дважды, архивное имя можно переиспользовать.

### `brigade_members`

Текущий состав и operational availability отдельных участников.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `brigade_id` | `UUID` | FK → brigades, CASCADE | Логическая ссылка на Brigade Service либо локальный FK, если таблица принадлежит Brigade Service. |
| `user_id` | `UUID` | NOT NULL | Logical Auth user reference. |
| `profile_id` | `UUID` | NULL | Logical Profile reference. |
| `role` | `VARCHAR(32)` | CHECK | `LEAD\|DRIVER\|TECHNICIAN\|TRAINEE`. |
| `active` | `BOOLEAN` | default true | Soft membership lifecycle. |
| `availability_status` | `VARCHAR(32)` | default `AVAILABLE` | `AVAILABLE\|UNAVAILABLE`; отдельный от brigade status. |
| `availability_status_changed_at` | `TIMESTAMP` | default now() | Для operational freshness/audit. |
| `joined_at` | `TIMESTAMP` | default now() | Timestamp доменного события/изменения состояния. |
| `left_at` | `TIMESTAMP` | NULL | Когда membership закрыто. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и retention/query patterns. |
| `updated_at` | `TIMESTAMP` | default now() | Время последнего изменения записи. |

**Индексы и query patterns**

- Partial UNIQUE `(brigade_id,user_id) WHERE active=true` — один active membership пользователя в конкретной brigade.
- Partial UNIQUE `(brigade_id,profile_id) WHERE active=true` — защита duplicate profile membership.
- `role`, `availability_status` — readiness queries.

### `brigade_member_history`

Audit состава бригады.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `brigade_id` | `UUID` | FK → brigades | Логическая ссылка на Brigade Service либо локальный FK, если таблица принадлежит Brigade Service. |
| `member_id` | `UUID` | NULL, FK → brigade_members SET NULL | История сохраняется даже если member row исчезнет. |
| `user_id` | `UUID` | NOT NULL | Snapshot user identity. |
| `profile_id` | `UUID` | NULL | Snapshot profile reference. |
| `action` | `VARCHAR(32)` | CHECK | `ADDED\|REMOVED\|ROLE_CHANGED`. |
| `old_role` | `VARCHAR(32)` | NULL |  |
| `new_role` | `VARCHAR(32)` | NULL |  |
| `changed_by_user_id` | `UUID` | NULL | Actor. |
| `request_id` | `VARCHAR(128)` | NULL | Correlation. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и retention/query patterns. |

**Индексы и query patterns**

- `brigade_id`, `member_id`, `user_id`, `created_at`, `request_id` indexes поддерживают audit queries.

### `brigade_member_status_history`

История availability отдельных участников.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `brigade_id` | `UUID` | FK → brigades | Логическая ссылка на Brigade Service либо локальный FK, если таблица принадлежит Brigade Service. |
| `member_id` | `UUID` | NULL, FK → brigade_members SET NULL | Идентификатор связанной сущности. |
| `user_id` | `UUID` | NOT NULL | Логический/локальный идентификатор пользователя; если FK не объявлен, владелец пользователя находится в Auth Service. |
| `from_status` | `VARCHAR(32)` | NULL |  |
| `to_status` | `VARCHAR(32)` | NOT NULL |  |
| `reason` | `TEXT` | default `''` |  |
| `changed_by_user_id` | `UUID` | NULL | Идентификатор связанной сущности. |
| `request_id` | `VARCHAR(128)` | NULL | Correlation identifier входного запроса для трассировки цепочки операций. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и retention/query patterns. |

### `skills`

Глобальный каталог skills, которым владеет Brigade Service.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `code` | `VARCHAR(100)` | NOT NULL; unique lower(code) | Стабильный machine code skill. |
| `name` | `VARCHAR(255)` | NOT NULL |  |
| `description` | `TEXT` | default `''` |  |
| `active` | `BOOLEAN` | default true | Soft deactivate без разрушения истории. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и retention/query patterns. |
| `updated_at` | `TIMESTAMP` | default now() | Время последнего изменения записи. |

### `brigade_skills`

Явные capabilities целой бригады.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `brigade_id` | `UUID` | FK → brigades | Логическая ссылка на Brigade Service либо локальный FK, если таблица принадлежит Brigade Service. |
| `skill_id` | `UUID` | FK → skills RESTRICT | Идентификатор связанной сущности. |
| `active` | `BOOLEAN` | default true | Булевый флаг состояния/поведения. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и retention/query patterns. |
| `updated_at` | `TIMESTAMP` | default now() | Время последнего изменения записи. |

**Индексы и query patterns**

- Partial UNIQUE `(brigade_id,skill_id) WHERE active=true` — один active capability.

**Замечания**

Это capability aggregate-level. Он не обязан автоматически равняться union skills всех members; такая политика может быть отдельным business rule.

### `brigade_schedule`

Рабочие интервалы бригады.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `brigade_id` | `UUID` | FK → brigades | Логическая ссылка на Brigade Service либо локальный FK, если таблица принадлежит Brigade Service. |
| `day_of_week` | `SMALLINT` | 1..7 | День недели. |
| `starts_at` | `TIME` | NOT NULL | Timestamp доменного события/изменения состояния. |
| `ends_at` | `TIME` | NOT NULL; starts_at != ends_at | Timestamp доменного события/изменения состояния. |
| `timezone` | `VARCHAR(64)` | default `Europe/Moscow` | Timezone обязательна, иначе расписание неоднозначно. |
| `active` | `BOOLEAN` | default true | Булевый флаг состояния/поведения. |
| `valid_from` | `DATE` | NULL | Начало периода действия schedule. |
| `valid_to` | `DATE` | NULL; >= valid_from |  |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и retention/query patterns. |
| `updated_at` | `TIMESTAMP` | default now() | Время последнего изменения записи. |

### `brigade_status_history`

История state machine brigade.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `brigade_id` | `UUID` | FK → brigades | Логическая ссылка на Brigade Service либо локальный FK, если таблица принадлежит Brigade Service. |
| `from_status` | `VARCHAR(32)` | NULL, CHECK |  |
| `to_status` | `VARCHAR(32)` | NOT NULL, CHECK |  |
| `reason` | `TEXT` | default `''` |  |
| `changed_by_user_id` | `UUID` | NULL | Идентификатор связанной сущности. |
| `request_id` | `VARCHAR(128)` | NULL | Correlation identifier входного запроса для трассировки цепочки операций. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и retention/query patterns. |

### `brigade_zones`

PostGIS service areas конкретной brigade.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `brigade_id` | `UUID` | FK → brigades | Логическая ссылка на Brigade Service либо локальный FK, если таблица принадлежит Brigade Service. |
| `department_id` | `UUID` | NOT NULL | Denormalized logical department для scoped geo queries. |
| `name` | `VARCHAR(255)` | NOT NULL |  |
| `zone` | `GEOGRAPHY(GEOMETRY,4326)` | NOT NULL; Polygon/MultiPolygon | WGS84 зона обслуживания. |
| `priority` | `INT` | default 0 | Приоритет overlapping zones. |
| `active` | `BOOLEAN` | default true | Булевый флаг состояния/поведения. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и retention/query patterns. |
| `updated_at` | `TIMESTAMP` | default now() | Время последнего изменения записи. |

**Индексы и query patterns**

- `zone` GiST — spatial point-in-polygon queries.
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
| `occurred_at` | `TIMESTAMPTZ` | NOT NULL | Timestamp доменного события/изменения состояния. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять event contract без жёсткой табличной схемы. |
| `processed_at` | `TIMESTAMPTZ` | default now() | Время, когда consumer закончил обработку события. |

**Индексы и query patterns**

- UNIQUE `(topic,partition_id,message_offset)` — broker-position dedup.
- `event_id` PK — semantic event dedup.

### `brigade_member_skills`

Локальная projection effective skills членов brigade из Profile events.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `brigade_id` | `UUID` | FK → brigades | Логическая ссылка на Brigade Service либо локальный FK, если таблица принадлежит Brigade Service. |
| `member_id` | `UUID` | FK → brigade_members | Идентификатор связанной сущности. |
| `work_profile_id` | `UUID` | NOT NULL | Source worker profile. |
| `skill_id` | `UUID` | NOT NULL | Идентификатор связанной сущности. |
| `source_grant_id` | `UUID` | NOT NULL | ID Profile skill grant. |
| `proficiency_level` | `VARCHAR(100)` | NULL |  |
| `valid_until` | `TIMESTAMPTZ` | NULL |  |
| `active` | `BOOLEAN` | default true | Булевый флаг состояния/поведения. |
| `work_profile_active` | `BOOLEAN` | default true | Projection work-profile lifecycle. |
| `source_occurred_at` | `TIMESTAMPTZ` | NOT NULL | Event ordering/freshness. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и retention/query patterns. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и query patterns**

- UNIQUE `(member_id,source_grant_id)` — один projected grant.
- Partial `(brigade_id,skill_id) WHERE active=true` — readiness lookup.
- `work_profile_id` — rebuild/reconciliation по worker.

### `routing_inbox_events`

Dedup inbox routing events.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `event_id` | `UUID` | PK | Уникальный идентификатор события для дедупликации и идемпотентной обработки. |
| `event_type` | `VARCHAR(128)` | NOT NULL | Тип доменного/интеграционного события. |
| `topic` | `VARCHAR(255)` | NOT NULL | Kafka topic-источник или назначение события. |
| `partition_id` | `INT` | NOT NULL | Kafka partition, из которой получено событие. |
| `message_offset` | `BIGINT` | NOT NULL | Kafka offset; вместе с topic/partition используется для дедупликации. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять event contract без жёсткой табличной схемы. |
| `processed_at` | `TIMESTAMP` | default now() | Время, когда consumer закончил обработку события. |

### `brigade_route_projection`

Текущий route state бригады, полученный асинхронно от Routing.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `brigade_id` | `UUID` | PK, FK → brigades | Одна current route projection на brigade. |
| `route_id` | `UUID` | NOT NULL, UNIQUE | Route aggregate ID. |
| `ticket_id` | `UUID` | NOT NULL | Логическая ссылка на Ticket Service либо локальный FK внутри Ticket domain. |
| `route_status` | `VARCHAR(32)` | CHECK | `PLANNED\|ACTIVE\|COMPLETED\|CANCELLED`. |
| `revision` | `INT` | NOT NULL | Version для защиты от stale event. |
| `source_updated_at` | `TIMESTAMPTZ` | NOT NULL | Timestamp source aggregate. |
| `updated_at` | `TIMESTAMP` | default now() | Когда projection обновилась. |

### `ticket_inbox_events`

Dedup inbox ticket lifecycle events.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `event_id` | `UUID` | PK | Уникальный идентификатор события для дедупликации и идемпотентной обработки. |
| `event_type` | `VARCHAR(128)` | NOT NULL | Тип доменного/интеграционного события. |
| `topic` | `VARCHAR(255)` | NOT NULL | Kafka topic-источник или назначение события. |
| `partition_id` | `INT` | NOT NULL | Kafka partition, из которой получено событие. |
| `message_offset` | `BIGINT` | NOT NULL | Kafka offset; вместе с topic/partition используется для дедупликации. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять event contract без жёсткой табличной схемы. |
| `processed_at` | `TIMESTAMP` | default now() | Время, когда consumer закончил обработку события. |


## 5. Public/application methods

| Подсистема | Основные методы | Назначение |
| --- | --- | --- |
| Brigade aggregate | `CreateBrigade`, `GetBrigadeByID`, `ListBrigades`, `UpdateBrigade`, `DeactivateBrigade`, `ArchiveBrigade`, `SetBrigadeStatus`, `GetBrigadeStatusHistory` | Lifecycle aggregate и state machine. |
| Dispatch/readiness | `GetAvailableBrigades`, `CheckBrigadeCanHandleTicket` | Кандидаты и проверка operational capability. |
| Members | `AddBrigadeMember`, `RemoveBrigadeMember`, `ChangeBrigadeMemberRole`, `SetBrigadeMemberAvailability`, `List...`, history methods, `GetBrigadeByUserID` | Состав и availability. |
| Skills | `CreateSkill`, `UpdateSkill`, `DeactivateSkill`, `ListSkills`, `Add/Remove/ListBrigadeSkill` | Глобальный catalogue + brigade capabilities. |
| Schedule | `SetBrigadeSchedule`, `ListBrigadeSchedule` | Рабочие интервалы. |
| Zones | `Create/Update/Delete/ListBrigadeZone`, `CheckBrigadeCoversPoint`, `FindBrigadesByPoint` | PostGIS service areas. |


## 6. Member onboarding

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


При добавлении worker-а сервис должен проверить не только UUID format, но и business compatibility: active WorkProfile и совпадающий department. Именно поэтому direct SQL FK на Profile DB не заменяет service-level validation.

## 7. Dispatch readiness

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
3. lifecycle/operational status допускает assignment;
4. ticket location попадает в service zone, если zones обязательны;
5. brigade имеет required skills;
6. active members покрывают required roles;
7. projected worker skills ещё действительны.

Возвращение списка `Reasons` вместо только boolean полезно для UI/dispatcher explanation.

## 8. Projections and why they exist

### Profile projection

`brigade_member_skills` позволяет отвечать на skill/readiness queries без synchronous fan-out к Profile для каждого кандидата. Source of truth остаётся Profile, а Brigade хранит operational projection.

### Routing projection

`brigade_route_projection` позволяет Brigade понимать route lifecycle без прямого gRPC клиента к Routing.

### Ticket inbox

Ticket lifecycle events помогают синхронизировать brigade state после завершения/cancel заявки.

Это пример осознанного перехода от runtime coupling к **eventual consistency + local read models**.

## 9. Spatial model

`brigade_zones.zone` использует PostGIS geography SRID 4326 и GiST. Это позволяет выполнять point-in-polygon/coverage checks в БД, а не загружать GeoJSON и обходить polygons в Go.

`department_id` дублируется в zone намеренно для department-scoped geo queries.

## 10. History model

Изменения состава/status не теряются:
- `brigade_status_history`;
- `brigade_member_history`;
- `brigade_member_status_history`.

Это важно для:
- расследования неправильного assignment;
- operational analytics;
- audit;
- восстановления последовательности state transitions.

## 11. Idempotency and events

Domain write должен быть совместим с idempotency key и Transactional Outbox. Повторный Gateway request не должен создать второго member/status transition, а publish failure не должен откатить уже committed business state.

## 12. Failure modes

- Department/Profile unavailable на write validation: fail closed для создания несогласованной entity.
- Kafka duplicate: inbox/event ID prevents double projection update.
- Kafka out-of-order: route projection использует `revision/source_updated_at`.
- Stale profile grant: `valid_until`, `active`, `work_profile_active` должны исключать capability.
- Race двух Dispatch operations: database/Dispatch reservation + brigade state transition должны предотвращать double assignment.
- Archived brigade не должна возвращаться в candidate selection.

## 13. Related

- [Profile](profile.md)
- [Department](department.md)
- [Dispatch](dispatch.md)
- [Ticket](ticket.md)
- [Routing](routing.md)
- [Kafka architecture](../architecture/kafka-event-architecture.md)


---

## Diagram source files

Эти же диаграммы сохранены отдельно в `.eraserdiagram`, чтобы их можно было редактировать как diagram-as-code:

- [`brigade-erd.eraserdiagram`](../diagrams/brigade-erd.eraserdiagram)
- [`brigade-sequence-2.eraserdiagram`](../diagrams/brigade-sequence-2.eraserdiagram)
- [`brigade-sequence.eraserdiagram`](../diagrams/brigade-sequence.eraserdiagram)

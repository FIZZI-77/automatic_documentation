# Asset Service — Detailed Design

> **Source of truth:** `test` @ `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница сверена с текущими models/service/repository/migrations и runtime wiring.


## Source layout

Основные source-of-truth файлы этого bounded context:

```text
Asset_Service/
├── models/                 domain structures, enums, input/result DTO
├── src/core/service/       business/application logic
├── src/core/repository/    persistence queries and transactional operations
├── src/core/handler/       gRPC transport mapping (если выделен отдельной папкой)
├── src/cmd/server/         bootstrap, dependencies, workers/consumers
└── scheme/                 SQL/ClickHouse migrations
```

При расхождении старого README с реализацией приоритет имеют `models`, `src/core/service`, runtime wiring в `src/cmd/server` и `scheme`.

## 1. Responsibility

Asset Service — реестр физических объектов городской инфраструктуры + operational history + explainable failure-risk model.

Он объединяет четыре связанные подмодели:
1. **Registry** — что за объект и где он находится.
2. **Operational history** — incidents/repairs/inspections.
3. **Maintenance** — preventive plans.
4. **Risk** — explainable prediction на 90 дней.

Ticket может ссылаться на Asset через `asset_id`, но lifecycle Ticket и Asset остаются независимыми bounded contexts.

## 2. Asset statuses

Go model:

```text
PLANNED
ACTIVE
DAMAGED
UNDER_REPAIR
NEEDS_REPLACEMENT
DECOMMISSIONED
```

Risk:

```text
LOW
MEDIUM
HIGH
CRITICAL
```

## 3. Database model

```entity-relationship-diagram
notation crows-feet
typeface clean
assets [icon: building-2, color: blue] {
  id uuid pk
  external_id text unique
  department_id uuid
  type text
  name text
  address text
  district text
  municipality text
  geometry geometry
  status text
  installation_year int
  service_life_years int
  criticality float
  risk_score float
  risk_level text
}
asset_status_history [icon: history, color: gray] {
  id uuid pk
  asset_id uuid fk
  old_status text
  new_status text
  reason text
  changed_by uuid
}
asset_incidents [icon: alert-triangle, color: red] {
  id uuid pk
  asset_id uuid fk
  ticket_id uuid
  failure_type text
  priority text
  repeated bool
  occurred_at timestamptz
}
asset_repairs [icon: wrench, color: orange] {
  id uuid pk
  asset_id uuid fk
  incident_id uuid
  ticket_id uuid
  brigade_id uuid
  duration_minutes int
  completed_at timestamptz
}
asset_inspections [icon: clipboard-check, color: green] {
  id uuid pk
  asset_id uuid fk
  inspector_user_id uuid
  condition_score float
  defect_found bool
  inspected_at timestamptz
}
maintenance_plans [icon: calendar, color: purple] {
  id uuid pk
  asset_id uuid fk
  kind text
  interval_days int
  next_due_at timestamptz
  active bool
}
failure_predictions [icon: activity, color: red] {
  id uuid pk
  asset_id uuid fk
  risk_score float
  risk_level text
  failure_probability_90d float
  factors jsonb
  recommended_action text
}
assets.id < asset_status_history.asset_id
assets.id < asset_incidents.asset_id
assets.id < asset_repairs.asset_id
assets.id < asset_inspections.asset_id
assets.id < maintenance_plans.asset_id
assets.id < failure_predictions.asset_id
```


### `assets`

Master registry городской инфраструктуры.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, gen_random_uuid() | Internal asset ID. |
| `external_id` | `TEXT` | NULL, UNIQUE | ID из внешнего реестра/legacy system. |
| `department_id` | `UUID` | NOT NULL | Logical owner Department. |
| `type` | `TEXT` | NOT NULL | Тип объекта: инфраструктурная category. |
| `name` | `TEXT` | NOT NULL | Название/label. |
| `address` | `TEXT` | default `''` | Postal/human address. |
| `district` | `TEXT` | default `''` | District dimension для поиска/analytics. |
| `municipality` | `TEXT` | default `''` | Municipality dimension. |
| `geometry` | `geometry(Geometry,4326)` | NOT NULL | PostGIS geometry; может быть point/line/polygon в зависимости asset type. |
| `status` | `TEXT` | default ACTIVE | Operational lifecycle. |
| `model` | `TEXT` | default `''` | Модель оборудования. |
| `serial_number` | `TEXT` | default `''` | Серийный номер. |
| `installation_year` | `INT` | NULL | Используется risk model age/service-life ratio. |
| `service_life_years` | `INT` | NULL | Нормативный срок службы. |
| `warranty_until` | `TIMESTAMPTZ` | NULL | Гарантийная дата. |
| `owner` | `TEXT` | default `''` | Юридический/операционный owner. |
| `service_organization` | `TEXT` | default `''` | Обслуживающая организация. |
| `contractor` | `TEXT` | default `''` | Текущий подрядчик. |
| `inspection_interval_days` | `INT` | default 365 | Норматив inspection cadence. |
| `response_norm_minutes` | `INT` | default 60 | Норматив реакции. |
| `repair_norm_minutes` | `INT` | default 1440 | Норматив ремонта. |
| `criticality` | `DOUBLE PRECISION` | default 0.5 | 0..1 application-level validation; вес риска. |
| `risk_score` | `DOUBLE PRECISION` | default 0 | Последний calculated score 0..100. |
| `risk_level` | `TEXT` | default LOW | `LOW\|MEDIUM\|HIGH\|CRITICAL` по service model. |
| `last_repair_at` | `TIMESTAMPTZ` | NULL | Последний завершённый repair. |
| `next_inspection_at` | `TIMESTAMPTZ` | NULL | Следующая planned inspection. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и retention/query patterns. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и query patterns**

- GiST(`geometry`) — spatial nearby/intersection queries.
- `(department_id,type,status,risk_level)` — operational filters.

### `asset_status_history`

История lifecycle status.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `asset_id` | `UUID` | FK → assets | Идентификатор связанной сущности. |
| `old_status` | `TEXT` | NULL |  |
| `new_status` | `TEXT` | NOT NULL |  |
| `reason` | `TEXT` | NOT NULL |  |
| `changed_by` | `UUID` | NOT NULL |  |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и retention/query patterns. |

### `asset_incidents`

Факты отказов/инцидентов.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `asset_id` | `UUID` | FK → assets | Идентификатор связанной сущности. |
| `ticket_id` | `UUID` | NULL | Optional link на Ticket. |
| `failure_type` | `TEXT` | NOT NULL | Классификация отказа. |
| `description` | `TEXT` | NOT NULL |  |
| `source` | `TEXT` | NOT NULL | Откуда получен incident. |
| `priority` | `TEXT` | NOT NULL |  |
| `repeated` | `BOOL` | default false | Признак повторного failure, влияет на risk. |
| `occurred_at` | `TIMESTAMPTZ` | NOT NULL | Timestamp доменного события/изменения состояния. |

### `asset_repairs`

История завершённых ремонтов.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `asset_id` | `UUID` | FK → assets | Идентификатор связанной сущности. |
| `incident_id` | `UUID` | NULL | Logical/local incident link; migration не объявляет FK. |
| `ticket_id` | `UUID` | NULL | Логическая ссылка на Ticket Service либо локальный FK внутри Ticket domain. |
| `brigade_id` | `UUID` | NULL | Логическая ссылка на Brigade Service либо локальный FK, если таблица принадлежит Brigade Service. |
| `description` | `TEXT` | NOT NULL |  |
| `replaced_components` | `TEXT` | NOT NULL | Что заменено. |
| `duration_minutes` | `INT` | NOT NULL | Фактическая длительность. |
| `completed_at` | `TIMESTAMPTZ` | NOT NULL | Timestamp доменного события/изменения состояния. |

### `asset_inspections`

Результаты осмотров.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `asset_id` | `UUID` | FK → assets | Идентификатор связанной сущности. |
| `inspector_user_id` | `UUID` | NOT NULL | Идентификатор связанной сущности. |
| `kind` | `TEXT` | NOT NULL |  |
| `result` | `TEXT` | NOT NULL |  |
| `defect_found` | `BOOL` | NOT NULL | Булевый флаг состояния/поведения. |
| `condition_score` | `DOUBLE PRECISION` | NOT NULL; app validates 0..1 | Последняя condition component risk model. |
| `recommendation` | `TEXT` | NOT NULL |  |
| `inspected_at` | `TIMESTAMPTZ` | NOT NULL | Timestamp доменного события/изменения состояния. |

### `maintenance_plans`

Recurring preventive maintenance plans.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `asset_id` | `UUID` | FK → assets | Идентификатор связанной сущности. |
| `kind` | `TEXT` | NOT NULL |  |
| `interval_days` | `INT` | NOT NULL; service requires >0 |  |
| `next_due_at` | `TIMESTAMPTZ` | NOT NULL | Timestamp доменного события/изменения состояния. |
| `active` | `BOOL` | default true | Булевый флаг состояния/поведения. |
| `last_completed_at` | `TIMESTAMPTZ` | NULL | Timestamp доменного события/изменения состояния. |

**Индексы и query patterns**

- UNIQUE `(asset_id,kind)` — один plan данного типа на asset.

### `failure_predictions`

История/records объяснимого risk calculation.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `asset_id` | `UUID` | FK → assets | Идентификатор связанной сущности. |
| `risk_score` | `DOUBLE PRECISION` | NOT NULL | 0..100 calculated score. |
| `risk_level` | `TEXT` | NOT NULL |  |
| `failure_probability_90d` | `DOUBLE PRECISION` | NOT NULL | Derived probability for 90-day horizon. |
| `factors` | `JSONB` | NOT NULL | Human-readable factors/feature explanations. |
| `recommended_action` | `TEXT` | NOT NULL | Operational recommendation. |
| `calculated_at` | `TIMESTAMPTZ` | default now() | Timestamp доменного события/изменения состояния. |

### `outbox_events`

Asset domain event outbox.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `aggregate_id` | `UUID` | NOT NULL | Идентификатор связанной сущности. |
| `event_type` | `TEXT` | NOT NULL | Тип доменного/интеграционного события. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять event contract без жёсткой табличной схемы. |
| `status` | `TEXT` | default PENDING | Текущее состояние сущности/процесса; допустимые значения ограничиваются доменной state machine. |
| `attempts` | `INT` | default 0 | Количество попыток обработки/доставки; используется retry/backoff логикой. |
| `next_attempt_at` | `TIMESTAMPTZ` | default now() | Не раньше какого момента worker может повторить обработку. |
| `locked_at` | `TIMESTAMPTZ` | NULL | Время захвата записи worker-ом; помогает координировать конкурентных consumers/workers. |
| `sent_at` | `TIMESTAMPTZ` | NULL | Время успешной публикации/доставки. |
| `last_error` | `TEXT` | NULL | Последняя техническая ошибка; нужна для диагностики и retry policy. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и retention/query patterns. |


## 4. Service methods

| Метод | Назначение |
| --- | --- |
| `Create` | Создаёт asset с geometry/ownership/criticality. |
| `Get` / `List` | Read и filtered registry. |
| `Update` | Patch name/address/geometry/contractor/criticality. |
| `ChangeStatus` | Lifecycle transition + history. |
| `Nearby` | PostGIS nearby query. |
| `Incident` | Пишет incident и пересчитывает risk. |
| `Repair` | Пишет repair и пересчитывает risk. |
| `Inspection` | Пишет inspection и пересчитывает risk. |
| `CreatePlan` | Создаёт preventive maintenance plan. |
| `Due` | Список due plans. |
| `Prediction` | Current prediction; при отсутствии рассчитывает. |
| `Recalculate` | Bulk risk recalculation по department/all assets. |


## 5. Geo model

`assets.geometry` использует generic PostGIS `geometry(Geometry,4326)`, а не только Point.

Это позволяет хранить:
- точечные объекты: люк, опора, шкаф;
- линии: трубопровод/кабель;
- polygons: площадка/сооружение.

GiST index поддерживает nearby/spatial filtering.

## 6. Risk recalculation flow

```sequence-diagram
typeface clean
autoNumber on
Operator [icon: user] > Gateway [icon: gateway]: Record incident/repair/inspection
Gateway > Asset [icon: building-2]: domain command
Asset > PostgreSQL [icon: postgresql]: persist operational fact
Asset > PostgreSQL: query RiskFacts(last 90d, age, inspection, condition)
Asset > Asset: calculate explainable score
Asset > PostgreSQL: save failure_prediction + asset risk snapshot
Asset > PostgreSQL: append outbox event
Asset > Gateway: domain record + prediction
Asset --> Kafka [icon: kafka]: assets.events.v1
```


Risk пересчитывается после:
- incident;
- repair;
- inspection;
- explicit bulk recalculate.

То есть prediction является materialized derived state, а не static field, введённым operator-ом.

## 7. Risk formula from current code

Current `calculate` logic формирует score из нескольких explainable components.

### Criticality

```text
criticality * 20
```

При `criticality=1` объект получает 20 risk points только за важность.

### Age vs service life

Если заданы installation year + service life:

```text
age_ratio = age / service_life_years
contribution = min(25, age_ratio * 25)
```

При ratio >= 0.8 добавляется factor:

```text
"service life is nearly exhausted"
```

### Incidents in last 90 days

```text
min(25, incidents90 * 7 + repeat90 * 5)
```

Повторные failures дополнительно объясняются factor-ом.

### Overdue inspection

```text
min(15, days_inspection_overdue / 10)
```

### Latest condition

Если есть condition score:

```text
(1 - condition) * 15
```

При condition < 0.5 добавляется factor poor condition.

### Final

```text
score = min(100, round(score, 1 decimal))
```

Risk level:
- `<35` LOW;
- `35..59.9` MEDIUM;
- `60..74.9` HIGH;
- `>=75` CRITICAL.

Probability:

```text
P(90d) = 1 - exp(-score/55)
```

результат переводится в percent и округляется.

Это **explainable heuristic model**, а не ML. Для текущего проекта это плюс: dispatcher/engineer может понять, почему asset получил высокий risk.

## 8. Recommended actions

Code возвращает action:
- LOW: normal scheduled maintenance;
- MEDIUM: shorten inspection interval;
- HIGH: priority inspection and preventive repair;
- CRITICAL: immediate inspection and replacement planning.

Это делает prediction actionable, а не просто числом.

## 9. Eventing

Asset публикует:

```text
assets.events.v1
```

через outbox после эксплуатационных events.

Analytics consumes asset domain events и строит summary/breakdowns.

## 10. Data ownership

Logical references:
- `department_id` → Department;
- `ticket_id` → Ticket;
- `brigade_id` → Brigade;
- `inspector_user_id/changed_by` → Auth/Profile identity.

Они не являются cross-service DB foreign keys.

## 11. Maintenance plan semantics

`UNIQUE(asset_id,kind)` предотвращает duplicate recurring plan одного типа.

`next_due_at` позволяет indexed scheduler/query (в текущей migration отдельный index не виден; при большой таблице он станет полезен).

## 12. Current schema hardening opportunities

Часть invariants в current Asset migration проверяется только Go code:
- `criticality 0..1`;
- `condition_score 0..1`;
- allowed `status/risk_level`;
- positive intervals/durations.

Для defense-in-depth production schema можно добавить CHECK constraints, чтобы direct SQL/bug не записал невозможное состояние.

## 13. Failure scenarios

- Risk calculation fails после incident persistence: operation сейчас возвращает error после факта; нужна ясная transaction/retry policy, чтобы incident не «исчезал».
- Kafka down: outbox retries.
- Invalid PostGIS geometry: service/repository должен validate before insert/update.
- External ID collision: unique constraint protects registry.
- Bulk Recalculate может быть долгим для большого registry; в будущем лучше background batch job.

## 14. Related

- [Ticket](ticket.md)
- [Analytics](analytics.md)
- [Department](department.md)
- [Kafka Architecture](../architecture/kafka-event-architecture.md)


---

## Diagram source files

Эти же диаграммы сохранены отдельно в `.eraserdiagram`, чтобы их можно было редактировать как diagram-as-code:

- [`asset-erd.eraserdiagram`](../diagrams/asset-erd.eraserdiagram)
- [`asset-sequence.eraserdiagram`](../diagrams/asset-sequence.eraserdiagram)

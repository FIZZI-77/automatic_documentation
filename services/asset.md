# Asset Service — Подробное устройство

> **Источник истины:** `test` @ `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница сверена с текущими моделями, сервисной логикой, репозиториями данных, миграциями и фактической конфигурацией зависимостей при запуске.


## Структура исходного кода

Основные файлы, определяющие реализацию этого доменного контекста:

```text
Asset_Service/
├── models/                 доменные структуры, enum и входные/выходные DTO
├── src/core/service/       бизнес- и прикладная логика
├── src/core/repository/    запросы к хранилищу и транзакционные операции
├── src/core/handler/       преобразование gRPC-транспорта (если выделен отдельной папкой)
├── src/cmd/server/         инициализация, зависимости, фоновые обработчики/потребители
└── scheme/                 SQL/ClickHouse migrations
```

Если старый README расходится с реализацией, приоритет имеют `models`, `src/core/service`, фактическое подключение зависимостей при запуске в `src/cmd/server` и `scheme`.

## 1. Назначение и зона ответственности

Asset Service — сервис учёта физических объектов городской инфраструктуры, их эксплуатационной истории и расчёта объяснимого риска отказа.

Он объединяет четыре связанные части предметной области:
1. **Реестр объектов** — что за объект и где он находится.
2. **Эксплуатационная история** — инциденты / ремонты / осмотры.
3. **Обслуживание** — планы профилактического обслуживания.
4. **Риск** — объяснимый прогноз на 90 дней.

Ticket может ссылаться на Asset через `asset_id`, но жизненный цикл Ticket и Asset остаются независимыми доменными контекстами.

## 2. Статусы Asset

Модель в Go:

```text
PLANNED
ACTIVE
DAMAGED
UNDER_REPAIR
NEEDS_REPLACEMENT
DECOMMISSIONED
```

Риск:

```text
LOW
MEDIUM
HIGH
CRITICAL
```

## 3. Модель данных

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

Основной реестр городской инфраструктуры.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, gen_random_uuid() | Внутренний идентификатор объекта. |
| `external_id` | `TEXT` | NULL, UNIQUE | ID из внешнего реестра/унаследованной системы. |
| `department_id` | `UUID` | NOT NULL | Логический владелец Department. |
| `type` | `TEXT` | NOT NULL | Тип объекта: категория инфраструктурного объекта. |
| `name` | `TEXT` | NOT NULL | Отображаемое название. |
| `address` | `TEXT` | default `''` | Почтовый адрес в человекочитаемом виде. |
| `district` | `TEXT` | default `''` | Район; используется для поиска и аналитики. |
| `municipality` | `TEXT` | default `''` | Муниципальное образование; используется как аналитический признак. |
| `geometry` | `geometry(Geometry,4326)` | NOT NULL | Геометрия PostGIS; может быть точкой, линией или полигоном в зависимости от типа объекта. |
| `status` | `TEXT` | default ACTIVE | Эксплуатационный жизненный цикл. |
| `model` | `TEXT` | default `''` | Модель оборудования. |
| `serial_number` | `TEXT` | default `''` | Серийный номер. |
| `installation_year` | `INT` | NULL | Используется в расчёте отношения возраста к нормативному сроку службы. |
| `service_life_years` | `INT` | NULL | Нормативный срок службы. |
| `warranty_until` | `TIMESTAMPTZ` | NULL | Гарантийная дата. |
| `owner` | `TEXT` | default `''` | Юридический или эксплуатационный владелец. |
| `service_organization` | `TEXT` | default `''` | Обслуживающая организация. |
| `contractor` | `TEXT` | default `''` | Текущий подрядчик. |
| `inspection_interval_days` | `INT` | default 365 | Нормативный интервал между осмотрами. |
| `response_norm_minutes` | `INT` | default 60 | Норматив реакции. |
| `repair_norm_minutes` | `INT` | default 1440 | Норматив ремонта. |
| `criticality` | `DOUBLE PRECISION` | default 0.5 | 0..1 проверяется на уровне приложения; вес риска. |
| `risk_score` | `DOUBLE PRECISION` | default 0 | Последний рассчитанный балл 0..100. |
| `risk_level` | `TEXT` | default LOW | `LOW\|MEDIUM\|HIGH\|CRITICAL` согласно модели сервиса. |
| `last_repair_at` | `TIMESTAMPTZ` | NULL | Дата последнего завершённого ремонта. |
| `next_inspection_at` | `TIMESTAMPTZ` | NULL | Дата следующего планового осмотра. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- GiST(`geometry`) — пространственные запросы поиска ближайших объектов и пересечений.
- `(department_id,type,status,risk_level)` — эксплуатационные фильтры.

### `asset_status_history`

История изменения эксплуатационного статуса.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `asset_id` | `UUID` | FK → assets | Идентификатор связанной сущности. |
| `old_status` | `TEXT` | NULL |  |
| `new_status` | `TEXT` | NOT NULL |  |
| `reason` | `TEXT` | NOT NULL |  |
| `changed_by` | `UUID` | NOT NULL |  |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |

### `asset_incidents`

Факты отказов/инцидентов.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `asset_id` | `UUID` | FK → assets | Идентификатор связанной сущности. |
| `ticket_id` | `UUID` | NULL | Необязательная логическая ссылка на Ticket. |
| `failure_type` | `TEXT` | NOT NULL | Классификация отказа. |
| `description` | `TEXT` | NOT NULL |  |
| `source` | `TEXT` | NOT NULL | Источник, из которого получена информация об инциденте. |
| `priority` | `TEXT` | NOT NULL |  |
| `repeated` | `BOOL` | default false | Признак повторного отказа; влияет на итоговый риск. |
| `occurred_at` | `TIMESTAMPTZ` | NOT NULL | Метка времени доменного события или изменения состояния. |

### `asset_repairs`

История завершённых ремонтов.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `asset_id` | `UUID` | FK → assets | Идентификатор связанной сущности. |
| `incident_id` | `UUID` | NULL | Локальная логическая ссылка на инцидент; миграция не объявляет внешний ключ. |
| `ticket_id` | `UUID` | NULL | Логическая ссылка на Ticket Service либо локальный FK внутри Ticket domain. |
| `brigade_id` | `UUID` | NULL | Логическая ссылка на Brigade Service либо локальный FK, если таблица принадлежит Brigade Service. |
| `description` | `TEXT` | NOT NULL |  |
| `replaced_components` | `TEXT` | NOT NULL | Что заменено. |
| `duration_minutes` | `INT` | NOT NULL | Фактическая длительность. |
| `completed_at` | `TIMESTAMPTZ` | NOT NULL | Метка времени доменного события или изменения состояния. |

### `asset_inspections`

Результаты осмотров.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `asset_id` | `UUID` | FK → assets | Идентификатор связанной сущности. |
| `inspector_user_id` | `UUID` | NOT NULL | Идентификатор связанной сущности. |
| `kind` | `TEXT` | NOT NULL |  |
| `result` | `TEXT` | NOT NULL |  |
| `defect_found` | `BOOL` | NOT NULL | Булевый флаг состояния/поведения. |
| `condition_score` | `DOUBLE PRECISION` | NOT NULL; приложение проверяет диапазон 0..1 | Последняя оценка технического состояния; используется при расчёте риска. |
| `recommendation` | `TEXT` | NOT NULL |  |
| `inspected_at` | `TIMESTAMPTZ` | NOT NULL | Метка времени доменного события или изменения состояния. |

### `maintenance_plans`

Recurring preventive Обслуживание plans.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `asset_id` | `UUID` | FK → assets | Идентификатор связанной сущности. |
| `kind` | `TEXT` | NOT NULL |  |
| `interval_days` | `INT` | NOT NULL; service requires >0 |  |
| `next_due_at` | `TIMESTAMPTZ` | NOT NULL | Метка времени доменного события или изменения состояния. |
| `active` | `BOOL` | default true | Булевый флаг состояния/поведения. |
| `last_completed_at` | `TIMESTAMPTZ` | NULL | Метка времени доменного события или изменения состояния. |

**Индексы и типовые запросы**

- UNIQUE `(asset_id,kind)` — один plan данного типа на asset.

### `failure_predictions`

История/records объяснимого Риск calculation.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `asset_id` | `UUID` | FK → assets | Идентификатор связанной сущности. |
| `risk_score` | `DOUBLE PRECISION` | NOT NULL | 0..100 calculated score. |
| `risk_level` | `TEXT` | NOT NULL |  |
| `failure_probability_90d` | `DOUBLE PRECISION` | NOT NULL | Derived probability for 90-day horizon. |
| `factors` | `JSONB` | NOT NULL | Human-readable factors/feature explanations. |
| `recommended_action` | `TEXT` | NOT NULL | Operational recommendation. |
| `calculated_at` | `TIMESTAMPTZ` | default now() | Метка времени доменного события или изменения состояния. |

### `outbox_events`

Outbox доменных событий Asset.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `aggregate_id` | `UUID` | NOT NULL | Идентификатор связанной сущности. |
| `event_type` | `TEXT` | NOT NULL | Тип доменного/интеграционного события. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять контракт события без жёсткой табличной схемы. |
| `status` | `TEXT` | default PENDING | Текущее состояние сущности/процесса; допустимые значения ограничиваются доменной машиной состояний. |
| `attempts` | `INT` | default 0 | Количество попыток обработки/доставки; используется повторных попыток с задержкой логикой. |
| `next_attempt_at` | `TIMESTAMPTZ` | default now() | Не раньше какого момента фоновый обработчик может повторить обработку. |
| `locked_at` | `TIMESTAMPTZ` | NULL | Время захвата записи фоновый обработчик-ом; помогает координировать конкурентных потребители/фоновые обработчики. |
| `sent_at` | `TIMESTAMPTZ` | NULL | Время успешной публикации/доставки. |
| `last_error` | `TEXT` | NULL | Последняя техническая ошибка; нужна для диагностики и политики повторных попыток. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |


## 4. Методы сервиса

| Метод | Назначение |
| --- | --- |
| `Create` | Создаёт asset с geometry/владение данными/Критичность объекта. |
| `Get` / `List` | Read и filtered Реестр объектов. |
| `Update` | Patch name/address/geometry/contractor/Критичность объекта. |
| `ChangeStatus` | жизненный цикл transition + history. |
| `Nearby` | PostGIS nearby query. |
| `Incident` | Пишет incident и пересчитывает Риск. |
| `Repair` | Пишет repair и пересчитывает Риск. |
| `Inspection` | Пишет inspection и пересчитывает Риск. |
| `CreatePlan` | Создаёт preventive Обслуживание plan. |
| `Due` | Список due plans. |
| `Prediction` | Current prediction; при отсутствии рассчитывает. |
| `Recalculate` | Bulk Риск recalculation по department/all assets. |


## 5. Географическая модель

`assets.geometry` использует generic PostGIS `geometry(Geometry,4326)`, а не только Point.

Это позволяет хранить:
- точечные объекты: люк, опора, шкаф;
- линии: трубопровод/кабель;
- polygons: площадка/сооружение.

GiST index поддерживает nearby/spatial filtering.

## 6. Процесс пересчёта риска

```sequence-diagram
typeface clean
autoNumber on
Operator [icon: user] > Gateway [icon: gateway]: Зарегистрировать инцидент / ремонт / осмотр
Gateway > Asset [icon: building-2]: доменная команда
Asset > PostgreSQL [icon: postgresql]: сохранить эксплуатационный факт
Asset > PostgreSQL: получить данные риска за 90 дней, возраст и состояние
Asset > Asset: рассчитать объяснимый балл риска
Asset > PostgreSQL: сохранить прогноз отказа и текущий риск объекта
Asset > PostgreSQL: создать событие в outbox
Asset > Gateway: доменная запись и прогноз
Asset --> Kafka [icon: kafka]: assets.events.v1
```


Риск пересчитывается после:
- incident;
- repair;
- inspection;
- explicit bulk recalculate.

То есть prediction является materialized derived state, а не static field, введённым operator-ом.

## 7. Формула расчёта риска в текущем коде

Current `calculate` logic формирует score из нескольких explainable components.

### Критичность объекта

```text
criticality * 20
```

При `criticality=1` объект получает 20 баллов риска только за важность.

### Возраст относительно нормативного срока службы

Если заданы installation year + service life:

```text
age_ratio = age / service_life_years
contribution = min(25, age_ratio * 25)
```

При ratio >= 0.8 добавляется factor:

```text
"service life is nearly exhausted"
```

### Инциденты за последние 90 дней

```text
min(25, incidents90 * 7 + repeat90 * 5)
```

Повторные отказы дополнительно объясняются factor-ом.

### Просроченный осмотр

```text
min(15, days_inspection_overdue / 10)
```

### Последняя оценка технического состояния

Если есть condition score:

```text
(1 - condition) * 15
```

При condition < 0.5 добавляется factor неудовлетворительное техническое состояние.

### Итоговый расчёт

```text
score = min(100, round(score, 1 decimal))
```

Риск level:
- `<35` LOW;
- `35..59.9` MEDIUM;
- `60..74.9` HIGH;
- `>=75` CRITICAL.

Probability:

```text
P(90d) = 1 - exp(-score/55)
```

результат переводится в percent и округляется.

Это **объяснимая эвристическая модель**, а не машинное обучение. Диспетчер или инженер может увидеть, какие факторы привели объект к высокому уровню риска.

## 8. Рекомендуемые действия

Code возвращает action:
- LOW: обычное плановое обслуживание;
- MEDIUM: сократить интервал между осмотрами;
- HIGH: приоритетный осмотр и профилактический ремонт;
- CRITICAL: немедленный осмотр и планирование замены объекта.

Это делает прогноз пригодным для принятия практического решения, а не просто числом.

## 9. Событийное взаимодействие

Asset публикует:

```text
assets.events.v1
```

через outbox после эксплуатационных events.

Analytics consumes asset domain events и строит сводные показатели и разбивки.

## 10. Владение данными

Logical references:
- `department_id` → Department;
- `ticket_id` → Ticket;
- `brigade_id` → Brigade;
- `inspector_user_id/changed_by` → Auth/Profile identity.

Они не являются cross-service DB foreign keys.

## 11. Логика планов обслуживания

`UNIQUE(asset_id,kind)` предотвращает дублирующийся повторяющийся план одного типа.

`next_due_at` позволяет эффективный запрос планировщика по индексу (в текущей migration отдельный index не виден; при большой таблице он станет полезен).

## 12. Возможности усиления ограничений схемы БД

Часть invariants в current Asset migration проверяется только Go code:
- `criticality 0..1`;
- `condition_score 0..1`;
- allowed `status/risk_level`;
- positive intervals/durations.

Для дополнительной защиты production-схемы БД можно добавить CHECK constraints, чтобы прямой SQL-запрос или ошибка в приложении не записал невозможное состояние.

## Полная бизнес-логика и инварианты

Asset Service объединяет реестр инфраструктуры и эксплуатационные факты, из которых строится объяснимый прогноз риска отказа.

### Авторизация write-операций

Текущий service layer принимает `p bool` для privileged access в `Create`, `Update`, `ChangeStatus`, `Incident`, `Repair`, `Inspection`, `CreatePlan`, `Recalculate`. При `p=false` возвращается `ErrForbidden`.

Read methods `Get/List/Nearby/Prediction` не используют этот флаг в service layer; внешний access control должен сохраняться на Gateway.

### Создание объекта

`Create` требует `DepartmentID`, `Name`, `Type`, `Geometry`. `Criticality` должна быть в `0..1`. Repository сохраняет Asset и outbox. Generic PostGIS Geometry позволяет point/line/polygon.

### Изменение статуса

`ChangeStatus` принимает actor + reason. Repository обновляет Asset, пишет `asset_status_history` и событие. Эксплуатационный переход должен быть объяснимым: кто и почему его сделал.

### Incident

1. Privileged check.
2. `RecordIncident` сохраняет факт.
3. Только после успешного persistence запускается `calculate`.
4. Возвращаются incident и новая prediction.

Если calculation упал после сохранения incident, сам incident остаётся фактом. Нельзя делать вид, что эксплуатации не было; нужен retry/reconciliation derived risk.

### Repair

Сначала сохраняется завершённый repair и связанные timestamps, затем риск пересчитывается на всей актуальной истории.

### Inspection

`condition_score` строго `0..1`. После сохранения осмотра риск пересчитывается; последняя condition участвует в формуле.

### План обслуживания

`CreatePlan` требует privileged и `interval_days > 0`. Unique `(asset_id,kind)` предотвращает дубли повторяющегося плана одного типа. `Due` возвращает просроченные/наступившие планы.

### Формула риска

`calculate` использует `RiskFacts`:
- criticality;
- installation year/service life;
- incidents за 90 дней;
- repeat failures;
- overdue inspection;
- latest condition.

```text
criticality:                 criticality * 20
age/service life:            min(25, ratio * 25)
incidents/repeats 90 days:   min(25, incidents*7 + repeats*5)
inspection overdue:          min(15, overdue_days / 10)
condition:                    (1-condition) * 15
```

Итог ограничивается 100 и округляется до одного знака.

```text
<35      LOW
35-59.9  MEDIUM
60-74.9  HIGH
>=75     CRITICAL
```

Вероятность:

```text
P(90d) = 1 - exp(-score/55)
```

Это эвристическая, объяснимая модель, а не ML calibration.

### Factors и recommended action

В `factors` попадают причины: близкий конец service life, повторные failures, overdue inspection, плохая latest condition.

Рекомендации:
- LOW — обычное плановое обслуживание;
- MEDIUM — сократить interval осмотров;
- HIGH — приоритетный осмотр и профилактический repair;
- CRITICAL — немедленный осмотр и planning replacement.

```sequence-diagram
typeface clean
autoNumber on
Operator [icon: user] > Asset [icon: building]: Incident/Repair/Inspection
Asset > PostgreSQL [icon: postgresql]: сохранить эксплуатационный факт
Asset > PostgreSQL: RiskFacts
Asset > Asset: calculate score + factors
Asset > PostgreSQL: prediction + risk snapshot + outbox
Asset --> Kafka [icon: kafka]: assets.events.v1
```

### `Prediction`

Сначала читается последняя prediction. Если её нет (`ErrNotFound`), calculation запускается лениво. Новый Asset не обязан иметь prediction до первого запроса или эксплуатационного события.

### `Recalculate`

Privileged bulk operation получает IDs по Department/all и последовательно вызывает `calculate`. Возвращается число успешных пересчётов до первой ошибки. Для большого реестра это кандидат на background batch queue.

### Ключевые инварианты

- criticality/condition score — `0..1`;
- risk score — `0..100`;
- эксплуатационный факт сохраняется независимо от успеха derived calculation;
- prediction — производное состояние, а не ручной input;
- `ticket_id/brigade_id/department_id` — logical references;
- history/outbox сопровождают значимые domain changes.

## 13. Сценарии отказов

- Расчёт риска завершается ошибкой после incident persistence: операция сейчас возвращает ошибку после факта; нужна ясная политика транзакций и повторных попыток, чтобы incident не «исчезал».
- Kafka недоступна: outbox выполняет повторные попытки.
- Некорректная геометрия PostGIS: service/repository должен проверять до вставки или обновления.
- Конфликт внешнего идентификатора: ограничение UNIQUE защищает реестр от дубликатов.
- Bulk Recalculate может быть долгим для большого Реестр объектов; в будущем лучше фоновая пакетная задача.

## 14. Related

- [Ticket](ticket.md)
- [Analytics](analytics.md)
- [Department](department.md)
- [Архитектура Kafka](../architecture/kafka-event-architecture.md)


---

## Исходники диаграмм

Эти же диаграммы сохранены отдельно в `.eraserdiagram`, чтобы их можно было редактировать как diagram-as-code:

- [`asset-erd.eraserdiagram`](../diagrams/asset-erd.eraserdiagram)
- [`asset-sequence.eraserdiagram`](../diagrams/asset-sequence.eraserdiagram)

## Дополнительная схема бизнес-логики

- [`asset-business-logic.eraserdiagram`](../diagrams/asset-business-logic.eraserdiagram) — основная схема бизнес-процесса.

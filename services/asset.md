# Asset Service — подробная документация

> **Источник истины:** `automatic_system`, ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница построена по текущим models, service/repository, handlers, workers/consumers и migrations.

## 1. Назначение сервиса

Asset Service — сервис учёта физических объектов городской инфраструктуры, их эксплуатационной истории и расчёта объяснимого риска отказа.

Он объединяет четыре связанные части предметной области:
1. **Реестр объектов** — что за объект и где он находится.
2. **Эксплуатационная история** — инциденты / ремонты / осмотры.
3. **Обслуживание** — планы профилактического обслуживания.
4. **Риск** — объяснимый прогноз на 90 дней.

Ticket может ссылаться на Asset через `asset_id`, но жизненный цикл Ticket и Asset остаются независимыми доменными контекстами.

## 2. Границы ответственности

**Владеет:** Asset registry, status история, incidents, repairs, inspections, maintenance plans, predictions.

**Не владеет:** Ticket/Brigade/Department как самостоятельными доменами.

## 3. Внутреннее устройство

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

## 5. База данных

[Диаграмма вынесена в отдельный `.eraserdiagram`; см. разделы 18–19.]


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

### Почему модель сделана именно так

Registry snapshot отделён от история/facts, а prediction хранится отдельно как объяснимое производное состояние.

Логические UUID другого сервиса не превращаются в cross-service FK: такая целостность проверяется доменным вызовом, событием или reconciliation.

## 6. Машины состояний

Asset: `PLANNED`, `ACTIVE`, `DAMAGED`, `UNDER_REPAIR`, `NEEDS_REPLACEMENT`, `DECOMMISSIONED`. Risk: `LOW/MEDIUM/HIGH/CRITICAL` как отдельное derived state.

### Связанные flow-схемы

- [`asset-business-logic.eraserdiagram`](../diagrams/asset-business-logic.eraserdiagram)

## 7. Полная бизнес-логика

### 7.1. Все операции текущего Service layer

| Операция | Назначение | Проверки | Изменения / эффекты |
|---|---|---|---|
| `Create` | Создание сущности/факта | validation, auth, uniqueness/текущее состояние | локальная запись; история/outbox/derived effects где предусмотрено |
| `Get` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `List` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `Update` | Изменение состояния | текущая сущность + auth + доменные проверки | UPDATE/история/outbox/derived effects |
| `ChangeStatus` | Доменный transition | текущее состояние + auth | status/история/outbox/побочные эффекты |
| `Nearby` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `Incident` | Создание сущности/факта | validation, auth, uniqueness/текущее состояние | локальная запись; история/outbox/derived effects где предусмотрено |
| `Repair` | Создание сущности/факта | validation, auth, uniqueness/текущее состояние | локальная запись; история/outbox/derived effects где предусмотрено |
| `Inspection` | Создание сущности/факта | validation, auth, uniqueness/текущее состояние | локальная запись; история/outbox/derived effects где предусмотрено |
| `CreatePlan` | Создание сущности/факта | validation, auth, uniqueness/текущее состояние | локальная запись; история/outbox/derived effects где предусмотрено |
| `Due` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `Prediction` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `Recalculate` | Изменение состояния | текущая сущность + auth + доменные проверки | UPDATE/история/outbox/derived effects |

Asset Service объединяет реестр инфраструктуры и эксплуатационные факты, из которых строится объяснимый прогноз риска отказа.

### Авторизация write-операций

Текущий service layer принимает `p bool` для привилегированный access в `Create`, `Update`, `ChangeStatus`, `Incident`, `Repair`, `Inspection`, `CreatePlan`, `Recalculate`. При `p=false` возвращается `ErrForbidden`.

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

`CreatePlan` требует привилегированный и `interval_days > 0`. Unique `(asset_id,kind)` предотвращает дубли повторяющегося плана одного типа. `Due` возвращает просроченные/наступившие планы.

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

[Диаграмма вынесена в отдельный `.eraserdiagram`; см. разделы 18–19.]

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
- история/outbox сопровождают значимые domain changes.

## 8. Авторизация

Current handler считает привилегированный роли admin/dispatcher/worker для write methods. Read methods service layer отдельно role не проверяет.

Gateway-auth не заменяет доменные проверки: владелецship, Department/Brigade область доступа и текущее состояние проверяются там, где сервис владеет моделью.

## 9. Транзакционные границы

Operational fact сохраняется локально; risk recalculation выполняется после него. Outbox сопровождает domain changes.

ACID заканчивается на локальном хранилище сервиса. gRPC/Kafka/S3/SMTP вызовы не являются частью PostgreSQL transaction.

## 10. Конкурентный доступ

DB constraints/история локальны; bulk Recalculate последовательный; prediction можно безопасно пересчитать из facts.

## 11. Идемпотентность

Outbox + детерминированный risk calculation; явной общей idempotency table для всех Asset commands нет.

## 12. Kafka

**Публикует:** `assets.events.v1` через outbox.

Основной Asset domain не строится из внешнего Kafka consumer.

## 13. Фоновые обработчики

Outbox relay; Recalculate сейчас command, не отдельная queue.

## 14. Внешние зависимости

PostgreSQL/PostGIS; Kafka.

## 15. Работа при отказах

- Расчёт риска завершается ошибкой после incident persistence: операция сейчас возвращает ошибку после факта; нужна ясная политика транзакций и повторных попыток, чтобы incident не «исчезал».
- Kafka недоступна: outbox выполняет повторные попытки.
- Некорректная геометрия PostGIS: service/repository должен проверять до вставки или обновления.
- Конфликт внешнего идентификатора: ограничение UNIQUE защищает реестр от дубликатов.
- Bulk Recalculate может быть долгим для большого Реестр объектов; в будущем лучше фоновая пакетная задача.

## 16. Инварианты

- criticality/condition 0..1;
- risk 0..100;
- operational fact не откатывается из-за derived calculation error;
- prediction derived.

## 17. Особые случаи

Prediction лениво рассчитывается при отсутствии. Incident/Repair/Inspection сначала сохраняют факт. Risk score ограничен 100.

## 18. Sequence diagrams

Eraser DSL не встраивается в Markdown fenced-code, потому что Git Sync показывает такой блок как обычный код. Используются отдельные `.eraserdiagram`:

- [`asset-business-logic.eraserdiagram`](../diagrams/asset-business-logic.eraserdiagram)
- [`asset-sequence.eraserdiagram`](../diagrams/asset-sequence.eraserdiagram)

## 19. ERD

- [`asset-erd.eraserdiagram`](../diagrams/asset-erd.eraserdiagram) — редактируемая ERD.

Полный список таблиц, полей, ограничений и индексов остаётся в разделе 5.

## 20. Известные ограничения реализации

- Risk heuristic, не calibrated ML.
- Analytics Critical counts events, не текущий critical assets.
- Bulk Recalculate последовательный.

---

[К индексу сервисов](README.md) · [Индекс бизнес-логики](../reference/business-logic-index.md) · [Владение данными](../reference/data-владелецship.md)

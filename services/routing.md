# Routing Service — подробная документация

> **Источник истины:** `automatic_system`, ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница построена по текущим models, service/repository, handlers, workers/consumers и migrations.

## 1. Назначение сервиса

Routing Service отвечает за **road-network calculations и persisted route жизненный цикл**, но не за выбор brigade. Dispatch решает, кого назначить; Routing отвечает на вопросы «как ехать», «сколько времени», «кто ближе по дорожной сети».

Boundary:

```text
Dispatch owns assignment decision
Routing owns route calculation/persistence
Valhalla owns road graph calculation engine
```

## 2. Границы ответственности

**Владеет:** persisted Route, geometry, ETA/distance, revision, lifecycle.

**Не владеет:** выбором Brigade, текущий position, Ticket lifecycle.

## 3. Внутреннее устройство

Основные файлы, определяющие реализацию этого доменного контекста:

```text
Routing_Service/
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

Travel modes:

```text
auto
truck
bicycle
pedestrian
```

Truck constraints:
- height;
- width;
- length;
- weight;
- axle load;
- hazardous materials.

Persisted `Route` содержит исходные input values и calculation snapshot. Это важно: UI/reporting не зависят от того, изменился ли road graph Valhalla после расчёта.

Route жизненный цикл:

```text
PLANNED -> ACTIVE -> COMPLETED
   |          |
   +----------+--> CANCELLED
```

## 5. База данных

[Диаграмма вынесена в отдельный `.eraserdiagram`; см. разделы 18–19.]


### `routes`

Persisted route aggregate. Calculation result сохраняется snapshot-ом, чтобы route был воспроизводим без повторного запроса к Valhalla.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, gen_random_uuid() | Первичный ключ сущности. |
| `ticket_id` | `UUID` | NOT NULL | Logical Ticket reference. |
| `brigade_id` | `UUID` | NOT NULL | Logical Brigade reference. |
| `status` | `TEXT` | CHECK | `PLANNED\|ACTIVE\|COMPLETED\|CANCELLED`. |
| `origin` | `JSONB` | NOT NULL | Начальная точка route snapshot. |
| `destination` | `JSONB` | NOT NULL | Конечная точка. |
| `waypoints` | `JSONB` | default `[]` | Промежуточные точки. |
| `options` | `JSONB` | NOT NULL | Travel mode, departure time, vehicle constraints. |
| `calculation` | `JSONB` | NOT NULL | Valhalla result: summary/polyline/legs/snapped points/engine. |
| `revision` | `INTEGER` | default 1, >0 | Optimistic/event version route; растёт при recalculation/state changes. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- `(ticket_id,created_at DESC)` — route история по ticket.
- `(brigade_id,created_at DESC)` — route история brigade.
- `(status,created_at DESC)` — active/конечные lists.
- Partial UNIQUE `ticket_id WHERE status IN (PLANNED,ACTIVE)` — максимум один open route на ticket.

### `outbox_events`

Routing Transactional Outbox.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `aggregate_type` | `TEXT` | default `route` |  |
| `aggregate_id` | `UUID` | NOT NULL | Идентификатор связанной сущности. |
| `event_type` | `TEXT` | NOT NULL | Тип доменного/интеграционного события. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять контракт события без жёсткой табличной схемы. |
| `status` | `TEXT` | default PENDING | Текущее состояние сущности/процесса; допустимые значения ограничиваются доменной машиной состояний. |
| `attempts` | `INTEGER` | default 0 | Количество попыток обработки/доставки; используется повторных попыток с задержкой логикой. |
| `next_attempt_at` | `TIMESTAMPTZ` | default now() | Не раньше какого момента фоновый обработчик может повторить обработку. |
| `locked_at` | `TIMESTAMPTZ` | NULL | Время захвата записи фоновый обработчик-ом; помогает координировать конкурентных потребители/фоновые обработчики. |
| `sent_at` | `TIMESTAMPTZ` | NULL | Время успешной публикации/доставки. |
| `last_error` | `TEXT` | NULL | Последняя техническая ошибка; нужна для диагностики и политики повторных попыток. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |

**Индексы и типовые запросы**

- Partial pending index `(next_attempt_at,created_at) WHERE status IN(PENDING,FAILED)`.
- Processing index `locked_at WHERE status=PROCESSING` для stuck фоновый обработчик recovery.

### `ticket_inbox_events`

Dedup inbox ticket events, позволяющий Routing поддерживать собственные reactions/проекции без direct Ticket gRPC dependency.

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

Route identity отделена от recalculated fields/revision; inbox/outbox обеспечивают event consistency.

Логические UUID другого сервиса не превращаются в cross-service FK: такая целостность проверяется доменным вызовом, событием или reconciliation.

## 6. Машины состояний

`PLANNED -> ACTIVE|CANCELLED`; `ACTIVE -> COMPLETED|CANCELLED`; конечные COMPLETED/CANCELLED.

### Связанные flow-схемы

- [`routing-business-logic.eraserdiagram`](../diagrams/routing-business-logic.eraserdiagram)

## 7. Полная бизнес-логика

### 7.1. Все операции текущего Service layer

| Операция | Назначение | Проверки | Изменения / эффекты |
|---|---|---|---|
| `BuildRoute` | Проверка/вычисление | input/dependency validation | обычно read/compute |
| `BuildMatrix` | Проверка/вычисление | input/dependency validation | обычно read/compute |
| `RankCandidates` | Проверка/вычисление | input/dependency validation | обычно read/compute |
| `CreateRoute` | Создание сущности/факта | validation, auth, uniqueness/текущее состояние | локальная запись; история/outbox/derived effects где предусмотрено |
| `GetRoute` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `RecalculateRoute` | Изменение состояния | текущая сущность + auth + доменные проверки | UPDATE/история/outbox/derived effects |
| `ListRoutes` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `SetRouteStatus` | Доменный transition | текущее состояние + auth | status/история/outbox/побочные эффекты |

Routing Service изолирует дорожный расчёт и жизненный цикл persisted Route. Valhalla является вычислительным движком, но бизнес-состояние маршрута принадлежит Routing.

### `BuildRoute` и `BuildMatrix`

Обе операции валидируют input и вызывают routing engine. Они вычислительные и сами по себе не обязаны создавать persisted Route.

### `RankCandidates`

1. Список candidates не может быть пустым.
2. Destination валидируется.
3. У каждого candidate обязателен Brigade ID и валидная location.
4. Строится matrix candidate positions → destination.
5. Для каждой Brigade берутся ETA/distance/reachability.
6. Reachable всегда сортируются перед unreachable.
7. Среди reachable: ETA ASC, затем distance ASC.
8. После сортировки назначается rank.
9. `limit` обрезает результат.

```text
reachable DESC
ETA ASC
distance ASC
```

Это означает, что геометрически ближайшая Brigade не обязана быть первой: дорожное время важнее прямого расстояния.

### `CreateRoute`

1. Валидируется input.
2. При поддержке repository ищется открытый Route по Ticket.
3. Если open Route уже есть:
   - та же Brigade → возвращается существующий Route;
   - другая Brigade → `ErrConflict`.
4. Valhalla строит route.
5. Создаётся persisted Route со статусом `PLANNED`.
6. Repository сохраняет calculation + outbox.

Это делает повтор Confirm устойчивее и не даёт бесконтрольно создать несколько открытых Route одного Ticket.

### `RecalculateRoute`

- валидирует текущий position;
- загружает существующий Route;
- сохраняет destination;
- повторно вызывает engine;
- `UpdateCalculation` обновляет ETA/distance/geometry и revision.

Revision отличает новый расчёт того же route ID для downstream projections/UI.

### Статусы

Текущий `canTransition` разрешает только:

```text
PLANNED -> ACTIVE
PLANNED -> CANCELLED
ACTIVE  -> COMPLETED
ACTIVE  -> CANCELLED
```

`COMPLETED/CANCELLED` конечные.

[Диаграмма вынесена в отдельный `.eraserdiagram`; см. разделы 18–19.]

### Ticket integration

Routing consumes `tickets.events.v1`. Current code не создаёт direct gRPC clients к Location/Brigade. Dispatch передаёт выбранную Brigade и coordinates явно.

### Ошибка Valhalla

Dependency failure не должен создавать пустой persisted Route. На Dispatch Confirm такая ошибка приводит к compensation и освобождению Brigade.

### Ключевые инварианты

- один Ticket не имеет конфликтующих open routes;
- open route той же Brigade может быть переиспользован;
- unreachable candidates сортируются после reachable;
- status transition проверяется до UPDATE;
- recalculation меняет revision существующего Route, а не создаёт новый logical Route.

## 8. Авторизация

Отдельной role-модели в service layer нет; Gateway/orchestrator отвечает за actor auth. Domain checks: IDs, open-route uniqueness, переход состояния.

Gateway-auth не заменяет доменные проверки: владелецship, Department/Brigade область доступа и текущее состояние проверяются там, где сервис владеет моделью.

## 9. Транзакционные границы

Valhalla call вне PostgreSQL transaction; persisted Route + outbox фиксируются локально.

ACID заканчивается на локальном хранилище сервиса. gRPC/Kafka/S3/SMTP вызовы не являются частью PostgreSQL transaction.

## 10. Конкурентный доступ

Partial unique open route на Ticket + state predicates; revision различает recalculations.

## 11. Идемпотентность

CreateRoute возвращает существующий open route той же Brigade; ticket inbox/outbox dedup events.

## 12. Kafka

**Публикует:** `routing.events.v1`.

**Получает:** `tickets.events.v1` для local projection/context.

## 13. Фоновые обработчики

Outbox relay + Ticket consumer.

## 14. Внешние зависимости

PostgreSQL; Valhalla; Kafka.

## 15. Работа при отказах

- Valhalla timeout/unavailable → gRPC dependency error; не создавать fake route.
- Kafka недоступна → route transaction всё равно commits, outbox выполняет повторные попытки.
- Duplicate ticket event → inbox prevents repeated побочные эффекты.
- Two conтекущий create Маршруты for same ticket → DB partial unique index защищает one-open-route invariant.
- Recalculation event out of order → revision should be checked потребитель-ом.
- Persisted JSON contract `calculation/options` требует backward-compatible migrations/versioning при изменении Go structs.

## 16. Инварианты

- нет двух конфликтующих open routes на Ticket;
- конечные route не активируется;
- reachable candidates идут раньше unreachable;
- Recalculate сохраняет ID и увеличивает revision.

## 17. Особые случаи

Rank: ETA ASC, затем distance ASC среди reachable. CreateRoute может переиспользовать open route same Brigade.

## 18. Sequence diagrams

Eraser DSL не встраивается в Markdown fenced-code, потому что Git Sync показывает такой блок как обычный код. Используются отдельные `.eraserdiagram`:

- [`routing-business-logic.eraserdiagram`](../diagrams/routing-business-logic.eraserdiagram)
- [`routing-sequence-2.eraserdiagram`](../diagrams/routing-sequence-2.eraserdiagram)
- [`routing-sequence.eraserdiagram`](../diagrams/routing-sequence.eraserdiagram)

## 19. ERD

- [`routing-erd.eraserdiagram`](../diagrams/routing-erd.eraserdiagram) — редактируемая ERD.

Полный список таблиц, полей, ограничений и индексов остаётся в разделе 5.

## 20. Известные ограничения реализации

- Valhalla availability критична для route operations.
- Ticket projection eventual-consistent.
- One-open-route constraint ограничивает будущие multi-route сценарии.

---

[К индексу сервисов](README.md) · [Индекс бизнес-логики](../reference/business-logic-index.md) · [Владение данными](../reference/data-владелецship.md)

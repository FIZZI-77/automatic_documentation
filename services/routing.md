# Routing Service — Подробное устройство

> **Источник истины:** `test` @ `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница сверена с текущими моделями, сервисной логикой, репозиториями данных, миграциями и фактической конфигурацией зависимостей при запуске.


## Структура исходного кода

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

## 1. Назначение и зона ответственности

Routing Service отвечает за **road-network calculations и persisted route жизненный цикл**, но не за выбор brigade. Dispatch решает, кого назначить; Routing отвечает на вопросы «как ехать», «сколько времени», «кто ближе по дорожной сети».

Boundary:

```text
Dispatch owns assignment decision
Routing owns route calculation/persistence
Valhalla owns road graph calculation engine
```

## 2. Внутреннее устройство

```text
gRPC Handler
   ↓
Routing Service
   +--> RoutingEngine interface
   |      ↓
   |   Valhalla HTTP adapter
   |
   +--> RouteRepository
          ↓
      PostgreSQL + outbox

Kafka tickets.events.v1
   -> inbox / projection logic
```

Valhalla-specific JSON изолирован в infrastructure adapter, а core service работает с `Point`, `RouteOptions`, `CalculatedRoute`.

## 3. Доменная модель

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

## 4. Модель данных

```entity-relationship-diagram
notation crows-feet
typeface clean
routes [icon: route, color: blue] {
  id uuid pk
  ticket_id uuid
  brigade_id uuid
  status text
  origin jsonb
  destination jsonb
  waypoints jsonb
  options jsonb
  calculation jsonb
  revision int
  created_at timestamptz
  updated_at timestamptz
}
outbox_events [icon: send, color: green] {
  id uuid pk
  aggregate_id uuid
  event_type text
  payload jsonb
  status text
  attempts int
}
ticket_inbox_events [icon: inbox, color: purple] {
  event_id uuid pk
  event_type varchar
  topic varchar
  partition_id int
  message_offset bigint
  payload jsonb
}
```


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

- `(ticket_id,created_at DESC)` — route history по ticket.
- `(brigade_id,created_at DESC)` — route history brigade.
- `(status,created_at DESC)` — active/terminal lists.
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


## 5. Методы сервиса

| Метод | Назначение | Valhalla/DB |
| --- | --- | --- |
| `BuildRoute` | Stateless расчёт одного route без persistence. | Valhalla `/route`. |
| `BuildMatrix` | Матрица distance/ETA между sets sources/targets. | Valhalla `/sources_to_targets`. |
| `RankCandidates` | Ранжирует brigade candidates относительно destination. | Matrix + sort/filter reachable. |
| `CreateRoute` | Вычисляет и сохраняет новый route aggregate. | Valhalla + PostgreSQL + outbox. |
| `GetRoute` | Read persisted route. | PostgreSQL. |
| `RecalculateRoute` | Пересчитывает route от current position и увеличивает revision. | Valhalla + transaction + event. |
| `SetRouteStatus` | State transition PLANNED/ACTIVE/COMPLETED/CANCELLED. | PostgreSQL + outbox. |
| `ListRoutes` | Фильтры ticket/brigade/status. | PostgreSQL. |


## 6. Ранжирование кандидатов

```sequence-diagram
typeface clean
autoNumber on
Dispatch [icon: server] > Routing [icon: route]: RankCandidates(destination,candidates)
Routing > Valhalla [icon: map]: POST /sources_to_targets
Valhalla > Routing: matrix(distance, ETA, reachable)
Routing > Routing: sort/rank candidates
Routing > Dispatch: ranked list
```


Географически ближайшая brigade не обязательно имеет минимальный дорожный ETA. Поэтому Dispatch передаёт Routing фактические current positions, а ранжирование использует road matrix.

## 7. Сохранение маршрута

```sequence-diagram
typeface clean
autoNumber on
Dispatch > Routing: CreateRoute(ticket, brigade, origin, destination)
Routing > Valhalla [icon: map]: POST /route
Valhalla > Routing: polyline + distance + ETA + legs
Routing > PostgreSQL [icon: postgresql]: BEGIN
Routing > PostgreSQL: INSERT routes(status=PLANNED, revision=1)
Routing > PostgreSQL: INSERT outbox routing event
Routing > PostgreSQL: COMMIT
Routing > Dispatch: persisted Route
Routing --> Kafka [icon: kafka]: routing.events.v1 via relay
```


Persistence и outbox находятся после успешного calculation. Если Valhalla не смог построить route, DB aggregate не создаётся.

## 8. Пересчёт и версия маршрута

При уходе автомобиля с route или изменении условий можно пересчитать route от current position.

`revision` позволяет:
- различать старые/newer route events;
- не применять stale event в Brigade проекция;
- хранить causal ordering без глобальной transaction.

## 9. Почему Routing больше не вызывает Location/Brigade напрямую

Текущий Routing `main.go` не создаёт clients к Location и Brigade.

Правильный flow:

```text
Dispatch -> Location: get current candidates
Dispatch -> Routing: rank/build
```

Для background consistency Routing consumes Ticket events, а Brigade consumes Routing events.

Так Routing остаётся специализированным compute/persistence service, а не orchestration hub.

## 10. Kafka

Input:

```text
tickets.events.v1
```

Output:

```text
routing.events.v1
```

Output публикуется Transactional Outbox.

Ticket и Brigade используют routing events для собственных проекции/results.

## Полная бизнес-логика и инварианты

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

- валидирует current position;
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

`COMPLETED/CANCELLED` terminal.

```flow-chart
typeface clean
Planned [label: PLANNED, color: blue]
Active [label: ACTIVE, color: orange]
Completed [label: COMPLETED, color: green]
Cancelled [label: CANCELLED, color: gray]
Planned > Active
Planned > Cancelled
Active > Completed
Active > Cancelled
```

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

## 11. Сценарии отказов

- Valhalla timeout/unavailable → gRPC dependency error; не создавать fake route.
- Kafka недоступна → route transaction всё равно commits, outbox выполняет повторные попытки.
- Duplicate ticket event → inbox prevents repeated side effects.
- Two concurrent create Маршруты for same ticket → DB partial unique index защищает one-open-route invariant.
- Recalculation event out of order → revision should be checked потребитель-ом.
- Persisted JSON contract `calculation/options` требует backward-compatible migrations/versioning при изменении Go structs.

## 12. Related

- [Dispatch](dispatch.md)
- [Location](location.md)
- [Brigade](brigade.md)
- [Ticket](ticket.md)
- [Kafka architecture](../architecture/kafka-event-architecture.md)


---

## Исходники диаграмм

Эти же диаграммы сохранены отдельно в `.eraserdiagram`, чтобы их можно было редактировать как diagram-as-code:

- [`routing-erd.eraserdiagram`](../diagrams/routing-erd.eraserdiagram)
- [`routing-sequence-2.eraserdiagram`](../diagrams/routing-sequence-2.eraserdiagram)
- [`routing-sequence.eraserdiagram`](../diagrams/routing-sequence.eraserdiagram)

## Дополнительная схема бизнес-логики

- [`routing-business-logic.eraserdiagram`](../diagrams/routing-business-logic.eraserdiagram) — основная схема бизнес-процесса.

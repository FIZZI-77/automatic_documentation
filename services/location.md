# Location Service — Подробное устройство

> **Источник истины:** `test` @ `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница сверена с текущими моделями, сервисной логикой, репозиториями данных, миграциями и фактической конфигурацией зависимостей при запуске.


## Структура исходного кода

Основные файлы, определяющие реализацию этого доменного контекста:

```text
Location_Service/
├── models/                 доменные структуры, enum и входные/выходные DTO
├── src/core/service/       бизнес- и прикладная логика
├── src/core/repository/    запросы к хранилищу и транзакционные операции
├── src/core/handler/       преобразование gRPC-транспорта (если выделен отдельной папкой)
├── src/cmd/server/         инициализация, зависимости, фоновые обработчики/потребители
└── scheme/                 SQL/ClickHouse migrations
```

Если старый README расходится с реализацией, приоритет имеют `models`, `src/core/service`, фактическое подключение зависимостей при запуске в `src/cmd/server` и `scheme`.

## 1. Назначение и зона ответственности

Location Service — не просто CRUD координат. Это **real-time operational state service** с двумя разными Хранилище semantics:

```text
Redis             = latest operational truth
PostgreSQL/PostGIS = historical durable truth
```

Такое разделение оправдано разными workloads:
- Dispatch нужен быстрый current location;
- аналитике/аудиту нужна history;
- geo queries требуют spatial indexes;
- высокий поток телеметрия не должен превращать каждую read в тяжёлый SQL query.

## 2. Компоненты выполнения

```cloud-architecture-diagram
direction right
typeface clean
Transponder [icon: radio, color: blue]
LocationAPI [label: "Location Service", icon: server, color: blue]
Redis [icon: redis, color: red]
HistoryBuffer [label: "Bounded memory buffer", icon: layers, color: orange]
PostGIS [label: "PostgreSQL/PostGIS", icon: postgresql, color: green]
RedisStream [label: "Redis Stream locations:events", icon: list, color: red]
Relay [label: "Kafka relay", icon: send, color: purple]
Kafka [icon: kafka, color: purple]

Transponder > LocationAPI: POST /v1/positions
LocationAPI > Redis: atomic current state + GEO + sequence
LocationAPI > HistoryBuffer: enqueue position
HistoryBuffer > PostGIS: pgx.CopyFrom batch
LocationAPI > RedisStream: BrigadeSignalLost only
RedisStream > Relay: consumer group
Relay > Kafka: locations.events.v1
```


Внутри service есть:
- gRPC Position API;
- отдельный HTTP телеметрия endpoint;
- Redis repository;
- PostGIS history repository;
- GeoZone repository;
- bounded in-memory history buffer;
- batch history фоновый обработчик;
- lost-signal detector;
- Redis Stream → Kafka relay.

## 3. Доменная модель

`Position` содержит:
- event/device/vehicle/brigade identity;
- sequence;
- coordinates;
- speed/heading/accuracy/altitude;
- simulated flag;
- source and receive timestamps.

`CurrentLocation` добавляет:
- `SignalStatus`;
- `StaleAfter`;
- duplicate marker.

Subjects:

```text
BRIGADE
VEHICLE
DEVICE
```

Signal state:

```text
ONLINE -> STALE -> OFFLINE
```

## 4. Модель данных

```entity-relationship-diagram
notation crows-feet
typeface clean
position_history [icon: map-pin, color: blue] {
  recorded_at timestamptz pk
  id uuid pk
  event_id uuid
  device_id varchar
  vehicle_id uuid
  brigade_id uuid
  sequence bigint
  latitude float
  longitude float
  position geography
  speed_kmh float
  heading float
  accuracy_meters float
  simulated bool
  received_at timestamptz
}
geo_zones [icon: map, color: green] {
  id uuid pk
  department_id uuid
  name varchar
  zone geography
  active bool
  created_at timestamptz
}
```


### `position_history`

Durable historical телеметрия. Таблица range-partitioned по `recorded_at`.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK part, default gen_random_uuid() | Уникальный row ID внутри time partitioning scheme. |
| `event_id` | `UUID` | NOT NULL | телеметрия event identity. |
| `device_id` | `VARCHAR(128)` | NOT NULL, non-blank | Physical/logical transponder identifier. |
| `vehicle_id` | `UUID` | NOT NULL | Vehicle identity. |
| `brigade_id` | `UUID` | NOT NULL | Brigade whose vehicle/device produced point. |
| `sequence` | `BIGINT` | >0 | Monotonic per-device sequence для order validation. |
| `latitude` | `DOUBLE PRECISION` | -90..90 |  |
| `longitude` | `DOUBLE PRECISION` | -180..180 |  |
| `position` | `GEOGRAPHY(POINT,4326)` | GENERATED STORED | Spatial representation generated from lon/lat for PostGIS queries. |
| `speed_kmh` | `DOUBLE PRECISION` | >=0, default 0 |  |
| `heading` | `DOUBLE PRECISION` | 0 <= heading < 360 |  |
| `accuracy_meters` | `DOUBLE PRECISION` | >=0 | Reported GPS accuracy. |
| `altitude_meters` | `DOUBLE PRECISION` | NULL |  |
| `simulated` | `BOOLEAN` | default false | Отличает simulator traffic от real device телеметрия. |
| `recorded_at` | `TIMESTAMPTZ` | PK part | Время измерения на source/device. |
| `received_at` | `TIMESTAMPTZ` | default now() | Время приёма серверная часть-ом; позволяет измерять transport lag. |

**Индексы и типовые запросы**

- Partitioning `RANGE(recorded_at)` + monthly partitions.
- `(recorded_at,event_id)` unique — dedup в partitioned table.
- `(recorded_at,device_id,sequence)` unique — sequence uniqueness.
- `(brigade_id,recorded_at DESC)` — brigade history.
- `vehicle_id`, `device_id` history indexes.
- `received_at DESC` — ingestion diagnostics.
- GiST(position) — spatial queries.

**Замечания**

Migration содержит `ensure_position_history_partitions(months_ahead)` и default partition. Это снижает риск failed insert при отсутствии будущей monthly partition.

### `geo_zones`

Department-level PostGIS zones.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `department_id` | `UUID` | NOT NULL | Logical Department reference. |
| `name` | `VARCHAR(255)` | NOT NULL, 1..255 |  |
| `zone` | `GEOGRAPHY(GEOMETRY,4326)` | Polygon/MultiPolygon, ST_IsValid | Service/administrative boundary. |
| `active` | `BOOLEAN` | default true | Логическое отключение. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- `department_id` — выборки в заданном контексте.
- Partial UNIQUE `(department_id,lower(name)) WHERE active=true`.
- GiST(zone) — проверки попадания точки в полигон.


## 5. Модель данных Redis

Текущее оперативное состояние хранится вне SQL:

```text
location:brigade:<uuid>               Hash with last full position
location:device:<id>:brigade          device -> brigade mapping
location:vehicle:<uuid>:brigade       vehicle -> brigade mapping
locations:brigades:geo                Redis GEO index
locations:signal:last_seen            sorted set by received_at
locations:events                      Redis Stream for событие потери сигналаs
```

`SaveCurrentLocation` использует Lua, чтобы atomically:
1. проверить sequence;
2. обновить hash;
3. обновить mappings;
4. обновить GEO;
5. обновить last-seen index.

Это важно: split multi-command update без Lua мог бы оставить несогласованное оперативное состояние после частичный отказ.

## 6. Методы сервиса

| Метод | Назначение | Основное Хранилище |
| --- | --- | --- |
| `RecordPosition` | Принимает телеметрия, проверка дубликатов и порядка событий, обновляет оперативное состояние. | Redis + асинхронный буфер истории. |
| `GetCurrentLocation` | Последняя позиция brigade/vehicle/device, состояние сигнала. | Redis; необязательное резервное чтение из SQL предусмотрен архитектурной документации. |
| `GetCurrentLocations` | Пакетное получение текущего состояния для Dispatch/Routing. | Redis пакетное чтение через Redis pipeline. |
| `ListPositionHistory` | История brigade за `[From,To)`. | PostgreSQL/PostGIS. |
| `FindNearbyBrigades` | Поиск в радиусе с freshness filter. | Redis GEO для operational path / PostGIS для сложных cases. |
| `DetectLostSignals` | Фоновый ONLINE→STALE→OFFLINE scanner. | Redis sorted set + Lua + Stream. |
| `Create/Update/Delete/ListGeoZone` | CRUD department геозоны. | PostGIS. |
| `CheckPointInZones` | проверки попадания точки в полигон. | PostGIS `ST_Covers`/`ST_Contains` semantics. |


## 7. Приём телеметрии

```sequence-diagram
typeface clean
autoNumber on
Transponder [icon: radio] > Location [icon: server]: RecordPosition(event_id,sequence,coords)
Location > Redis [icon: redis]: Lua: dedup/order + current hash + mappings + GEO + last_seen
alt [label: accepted new point] {
  Location > Buffer [icon: layers]: non-blocking Add(position)
  Location > Transponder: accepted
  par [label: background history flush] {
    Buffer > PostGIS [icon: postgresql]: CopyFrom(batch)
  }
}
else [label: exact duplicate event_id] {
  Location > Transponder: Duplicate=true
}
else [label: older/equal sequence, different event] {
  Location > Transponder: ErrOutOfOrderPosition
}
```


Exact duplicate `event_id` и нарушение порядка sequence — разные cases. Duplicate можно безопасно вернуть как already accepted, а старый sequence с другим event ID является ошибкой ordering.

## 8. Буферизация истории

History sink сделан best-effort относительно current Redis state:
- handler быстро обновляет Redis;
- point кладётся в bounded FIFO;
- фоновый обработчик flushes full batches и остаток по interval;
- SQL использует `pgx.CopyFrom`.

Это снижает latency ingest path.

Но у design есть осознанный trade-off: если buffer переполнен/CopyFrom падает, current position уже принята в Redis, а конкретный historical batch может потеряться. Это нужно мониторить отдельной метрикой.

## 9. Обработка события потери сигнала

```sequence-diagram
typeface clean
autoNumber on
Scanner [icon: clock] > Redis [icon: redis]: find stale/offline candidates
Scanner > Redis: Lua transition ONLINE→STALE / STALE→OFFLINE
opt [label: transition to OFFLINE] {
  Scanner > Redis: XADD BrigadeSignalLost into locations:events
  Relay [icon: send] > Redis: XREADGROUP
  Relay > Kafka [icon: kafka]: publish locations.events.v1
  Kafka > Relay: ack
  Relay > Redis: XACK + XDEL
}
```


Location отличается от обычного PostgreSQL outbox:
- state transition находится в Redis;
- поэтому event durability привязана к Redis Stream;
- relay удаляет Stream entry только после Kafka publish confirmation.

Topic:

```text
locations.events.v1
```

В текущем коде туда отправляется **BrigadeSignalLost**, а не весь GPS stream.

## 10. Семантика PostGIS

Coordinates — WGS84 / SRID 4326.

`geo_zones` хранит Polygon/MultiPolygon.

Для boundary semantics важен выбор:
- `ST_Contains` не считает boundary внутренней точкой;
- `ST_Covers` считает.

Developer docs рекомендуют `ST_Covers`, если граница должна считаться частью зоны.

## 11. Ограничение текущей реализации Redis Sentinel

Lua update затрагивает несколько Redis keys. Это нормально для single-master/Sentinel topology.

При переходе на Redis Cluster keys могут попасть в разные hash slots, и multi-key Lua перестанет работать. Тогда понадобится hash-tag key design либо изменение atomicity model.

## Полная бизнес-логика и инварианты

Location Service разделяет оперативное состояние и долговременную историю: Redis отвечает на «где Brigade сейчас?», PostgreSQL/PostGIS — на исторические и пространственные запросы.

### `RecordPosition`

1. `PositionInput.Validate` проверяет identifiers/coordinates.
2. Repository `SaveCurrentLocation` атомарно применяет dedup/sequence и обновляет Redis state.
3. Repository возвращает флаг `Duplicate`.
4. Только новая позиция добавляется в history buffer.
5. Ошибка history buffer является best-effort failure: уже сохранённая current position не откатывается.

Это сознательная приоритизация operational correctness для Dispatch.

### Дедупликация и порядок

- `event_id` защищает от повторной доставки одного измерения.
- `sequence` не позволяет старому пакету перезаписать более новую позицию.
- `recorded_at` — время измерения устройством.
- `received_at` — время приёма платформой.

### Redis hot state

Одно событие обновляет последнюю позицию, device/vehicle mapping, GEO index, sequence, `last_seen` и signal state. Dispatch использует `AllowStale=false`, поэтому устаревшая телеметрия не должна считаться пригодной для назначения.

### History worker

- bounded memory buffer;
- batch write в PostgreSQL/PostGIS;
- periodic flush;
- graceful shutdown flush.

Текущий K8s config: capacity 10000, batch 500, flush 5s.

### Partition manager

Отдельный worker заранее создаёт будущие месячные partitions истории и периодически проверяет их наличие. Это часть runtime, а не ручная операция DBA каждый месяц.

### Потеря сигнала

Signal monitor запускает `DetectLostSignals`.

Текущий K8s config:
- `SIGNAL_STALE_AFTER=5m`;
- `SIGNAL_OFFLINE_AFTER=10m`;
- scan interval 5s.

Логическая цепочка:

```text
ONLINE -> STALE -> OFFLINE
```

На переходе в OFFLINE формируется `BrigadeSignalLost`.

### Redis Stream → Kafka

1. Lost-signal event добавляется в `locations:events`.
2. `streamrelay` читает consumer group.
3. Публикует в `locations.events.v1`.
4. Только после успешной Kafka publication выполняет `XACK/XDEL`.

```sequence-diagram
typeface clean
autoNumber on
Device [icon: radio] > Location [icon: map-pin]: POST /v1/positions
Location > Redis [icon: database]: dedup + sequence + latest + GEO
Location > Buffer [icon: layers]: enqueue history
Buffer --> PostGIS [icon: postgresql]: batch CopyFrom
SignalMonitor [icon: activity] > Redis: scan last_seen
alt [label: ONLINE -> OFFLINE] {
  Redis > Redis: XADD locations:events
  Relay [icon: repeat] > Redis: XREADGROUP
  Relay > Kafka [icon: kafka]: locations.events.v1
  Relay > Redis: XACK + XDEL
}
```

### Geo zones

Создание/изменение/удаление разрешено `admin`, `system_admin`, `dispatcher`. Validation выполняется до authorization. Пространственные проверки выполняются PostGIS.

### Redis Sentinel

При `REDIS_MASTER_NAME + REDIS_SENTINEL_ADDRS` используется `redis.NewFailoverClient`. Location спрашивает Sentinel о текущем master вместо жёсткой привязки клиента к одному pod.

Топология: initial master + 2 replicas + 3 Sentinel, quorum 2.

Ограничение текущих manifests: replicas стартуют со статическим `--replicaof redis-location-master`; после failover и пересоздания pod role-bootstrap требует дополнительного hardening/operator-based решения.

### Ключевые инварианты

- старый sequence не перезаписывает новый;
- duplicate event не создаёт вторую history row;
- проблема history storage не отменяет current Redis state;
- stale/offline позиция не используется Dispatch как fresh;
- lost-signal event создаётся на переходе, а не на каждом scan;
- event не удаляется из Redis Stream до Kafka acknowledgement.

## 12. Сценарии отказов

- Redis unavailable: нельзя silently принять последнее состояние, если его негде сохранить; policy должна быть fail/recovery.
- PostgreSQL unavailable: Текущее состояние может продолжить жить в Redis, но history degradation необходимо алертить.
- History buffer full: потеря historical point, но не оперативное состояние.
- Kafka unavailable: событие потери сигналаs остаются в Redis Stream.
- потребитель duplicate: event ID должен обеспечивать idempotency.
- Clock skew device vs серверная часть можно видеть по `recorded_at` vs `received_at`.

## 13. Связанные разделы

- [Dispatch](dispatch.md)
- [Routing](routing.md)
- [Brigade](brigade.md)
- [Архитектура Redis](../data-platform/redis.md)
- [Kafka architecture](../architecture/kafka-event-architecture.md)


---

## Исходники диаграмм

Эти же диаграммы сохранены отдельно в `.eraserdiagram`, чтобы их можно было редактировать как diagram-as-code:

- [`location-architecture.eraserdiagram`](../diagrams/location-architecture.eraserdiagram)
- [`location-erd.eraserdiagram`](../diagrams/location-erd.eraserdiagram)
- [`location-sequence-2.eraserdiagram`](../diagrams/location-sequence-2.eraserdiagram)
- [`location-sequence.eraserdiagram`](../diagrams/location-sequence.eraserdiagram)

## Дополнительная схема бизнес-логики

- [`location-business-logic.eraserdiagram`](../diagrams/location-business-logic.eraserdiagram) — основная схема бизнес-процесса.

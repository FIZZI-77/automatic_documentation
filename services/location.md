# Location Service — Detailed Design

> **Source of truth:** `test` @ `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница сверена с текущими models/service/repository/migrations и runtime wiring.


## Source layout

Основные source-of-truth файлы этого bounded context:

```text
Location_Service/
├── models/                 domain structures, enums, input/result DTO
├── src/core/service/       business/application logic
├── src/core/repository/    persistence queries and transactional operations
├── src/core/handler/       gRPC transport mapping (если выделен отдельной папкой)
├── src/cmd/server/         bootstrap, dependencies, workers/consumers
└── scheme/                 SQL/ClickHouse migrations
```

При расхождении старого README с реализацией приоритет имеют `models`, `src/core/service`, runtime wiring в `src/cmd/server` и `scheme`.

## 1. Responsibility

Location Service — не просто CRUD координат. Это **real-time operational state service** с двумя разными storage semantics:

```text
Redis             = latest operational truth
PostgreSQL/PostGIS = historical durable truth
```

Такое разделение оправдано разными workloads:
- Dispatch нужен быстрый current location;
- аналитике/аудиту нужна history;
- geo queries требуют spatial indexes;
- высокий поток telemetry не должен превращать каждую read в тяжёлый SQL query.

## 2. Runtime components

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
- отдельный HTTP telemetry endpoint;
- Redis repository;
- PostGIS history repository;
- GeoZone repository;
- bounded in-memory history buffer;
- batch history worker;
- lost-signal detector;
- Redis Stream → Kafka relay.

## 3. Domain model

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

## 4. Database model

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

Durable historical telemetry. Таблица range-partitioned по `recorded_at`.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK part, default gen_random_uuid() | Уникальный row ID внутри time partitioning scheme. |
| `event_id` | `UUID` | NOT NULL | Telemetry event identity. |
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
| `simulated` | `BOOLEAN` | default false | Отличает simulator traffic от real device telemetry. |
| `recorded_at` | `TIMESTAMPTZ` | PK part | Время измерения на source/device. |
| `received_at` | `TIMESTAMPTZ` | default now() | Время приёма backend-ом; позволяет измерять transport lag. |

**Индексы и query patterns**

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
| `id` | `UUID` | PK | Primary key сущности. |
| `department_id` | `UUID` | NOT NULL | Logical Department reference. |
| `name` | `VARCHAR(255)` | NOT NULL, 1..255 |  |
| `zone` | `GEOGRAPHY(GEOMETRY,4326)` | Polygon/MultiPolygon, ST_IsValid | Service/administrative boundary. |
| `active` | `BOOLEAN` | default true | Soft-disable. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и retention/query patterns. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и query patterns**

- `department_id` — scoped lists.
- Partial UNIQUE `(department_id,lower(name)) WHERE active=true`.
- GiST(zone) — point-in-polygon.


## 5. Redis data model

Current state хранится вне SQL:

```text
location:brigade:<uuid>               Hash with last full position
location:device:<id>:brigade          device -> brigade mapping
location:vehicle:<uuid>:brigade       vehicle -> brigade mapping
locations:brigades:geo                Redis GEO index
locations:signal:last_seen            sorted set by received_at
locations:events                      Redis Stream for lost-signal events
```

`SaveCurrentLocation` использует Lua, чтобы atomically:
1. проверить sequence;
2. обновить hash;
3. обновить mappings;
4. обновить GEO;
5. обновить last-seen index.

Это важно: split multi-command update без Lua мог бы оставить inconsistent hot state после partial failure.

## 6. Service methods

| Метод | Назначение | Основное storage |
| --- | --- | --- |
| `RecordPosition` | Принимает telemetry, dedup/order validation, обновляет hot state. | Redis + async history buffer. |
| `GetCurrentLocation` | Последняя позиция brigade/vehicle/device, signal status. | Redis; optional SQL fallback предусмотрен design docs. |
| `GetCurrentLocations` | Batch current state для Dispatch/Routing. | Redis pipeline/MGET style path. |
| `ListPositionHistory` | История brigade за `[From,To)`. | PostgreSQL/PostGIS. |
| `FindNearbyBrigades` | Поиск в радиусе с freshness filter. | Redis GEO для operational path / PostGIS для сложных cases. |
| `DetectLostSignals` | Фоновый ONLINE→STALE→OFFLINE scanner. | Redis sorted set + Lua + Stream. |
| `Create/Update/Delete/ListGeoZone` | CRUD department geo zones. | PostGIS. |
| `CheckPointInZones` | Point-in-polygon. | PostGIS `ST_Covers`/`ST_Contains` semantics. |


## 7. Telemetry ingest flow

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


Exact duplicate `event_id` и out-of-order sequence — разные cases. Duplicate можно безопасно вернуть как already accepted, а старый sequence с другим event ID является ошибкой ordering.

## 8. History buffering

History sink сделан best-effort относительно current Redis state:
- handler быстро обновляет Redis;
- point кладётся в bounded FIFO;
- worker flushes full batches и остаток по interval;
- SQL использует `pgx.CopyFrom`.

Это снижает latency ingest path.

Но у design есть осознанный trade-off: если buffer переполнен/CopyFrom падает, current position уже принята в Redis, а конкретный historical batch может потеряться. Это нужно мониторить отдельной метрикой.

## 9. Lost signal event flow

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

## 10. PostGIS semantics

Coordinates — WGS84 / SRID 4326.

`geo_zones` хранит Polygon/MultiPolygon.

Для boundary semantics важен выбор:
- `ST_Contains` не считает boundary внутренней точкой;
- `ST_Covers` считает.

Developer docs рекомендуют `ST_Covers`, если граница должна считаться частью зоны.

## 11. Redis Sentinel limitation

Lua update затрагивает несколько Redis keys. Это нормально для single-master/Sentinel topology.

При переходе на Redis Cluster keys могут попасть в разные hash slots, и multi-key Lua перестанет работать. Тогда понадобится hash-tag key design либо изменение atomicity model.

## 12. Failure modes

- Redis unavailable: нельзя silently принять latest state, если его негде сохранить; policy должна быть fail/recovery.
- PostgreSQL unavailable: current state может продолжить жить в Redis, но history degradation необходимо алертить.
- History buffer full: потеря historical point, но не hot state.
- Kafka unavailable: lost-signal events остаются в Redis Stream.
- Consumer duplicate: event ID должен обеспечивать idempotency.
- Clock skew device vs backend можно видеть по `recorded_at` vs `received_at`.

## 13. Related

- [Dispatch](dispatch.md)
- [Routing](routing.md)
- [Brigade](brigade.md)
- [Redis architecture](../data-platform/redis.md)
- [Kafka architecture](../architecture/kafka-event-architecture.md)


---

## Diagram source files

Эти же диаграммы сохранены отдельно в `.eraserdiagram`, чтобы их можно было редактировать как diagram-as-code:

- [`location-architecture.eraserdiagram`](../diagrams/location-architecture.eraserdiagram)
- [`location-erd.eraserdiagram`](../diagrams/location-erd.eraserdiagram)
- [`location-sequence-2.eraserdiagram`](../diagrams/location-sequence-2.eraserdiagram)
- [`location-sequence.eraserdiagram`](../diagrams/location-sequence.eraserdiagram)

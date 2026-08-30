# Location Service — подробная документация

> **Источник истины:** `automatic_system`, ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница построена по текущим models, service/repository, handlers, workers/consumers и migrations.

## 1. Назначение сервиса

Location Service — не просто CRUD координат. Это **real-time операционное состояние service** с двумя разными Хранилище semantics:

```text
Redis             = latest operational truth
PostgreSQL/PostGIS = historical durable truth
```

Такое разделение оправдано разными workloads:
- Dispatch нужен быстрый текущий location;
- аналитике/аудиту нужна история;
- geo queries требуют spatial indexes;
- высокий поток телеметрия не должен превращать каждую read в тяжёлый SQL query.

## 2. Границы ответственности

**Владеет:** текущий positions, device/vehicle mapping, sequence/dedup, GEO, signal state, история и geo zones.

**Не владеет:** Route, Ticket, Brigade membership.

## 3. Внутреннее устройство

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

`Position` содержит:
- event/device/vehicle/brigade identity;
- sequence;
- coordinates;
- speed/heading/accuracy/altitude;
- simulated fзадержку;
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

## 5. База данных

[Диаграмма вынесена в отдельный `.eraserdiagram`; см. разделы 18–19.]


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
| `received_at` | `TIMESTAMPTZ` | default now() | Время приёма серверная часть-ом; позволяет измерять transport задержку. |

**Индексы и типовые запросы**

- Partitioning `RANGE(recorded_at)` + monthly partitions.
- `(recorded_at,event_id)` unique — dedup в partitioned table.
- `(recorded_at,device_id,sequence)` unique — sequence uniqueness.
- `(brigade_id,recorded_at DESC)` — brigade история.
- `vehicle_id`, `device_id` история indexes.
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

### Почему модель сделана именно так

Redis оптимизирован под миллисекундный текущий/GEO read, PostGIS — под исторические и пространственные запросы.

Логические UUID другого сервиса не превращаются в cross-service FK: такая целостность проверяется доменным вызовом, событием или reconciliation.

## 6. Машины состояний

Signal: `ONLINE -> STALE -> OFFLINE`. Current config: stale после 5m, offline после 10m.

### Связанные flow-схемы

- [`location-business-logic.eraserdiagram`](../diagrams/location-business-logic.eraserdiagram)

## 7. Полная бизнес-логика

### 7.1. Все операции текущего Service layer

| Операция | Назначение | Проверки | Изменения / эффекты |
|---|---|---|---|
| `RecordPosition` | Доменная операция | validation + authorization | изменение/чтение по service logic |
| `GetCurrentLocation` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `GetCurrentLocations` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `ListPositionHistory` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `FindNearbyBrigades` | Доменная операция | validation + authorization | изменение/чтение по service logic |
| `DetectLostSignals` | Фоновая обработка | claim/due/текущее состояние | transition/event/retry |
| `CreateGeoZone` | Создание сущности/факта | validation, auth, uniqueness/текущее состояние | локальная запись; история/outbox/derived effects где предусмотрено |
| `UpdateGeoZone` | Изменение состояния | текущая сущность + auth + доменные проверки | UPDATE/история/outbox/derived effects |
| `DeleteGeoZone` | Удаление/деактивация | auth + protective invariants | локальное удаление/изменение состояния + cleanup/event |
| `ListGeoZones` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `CheckPointInZones` | Проверка/вычисление | input/dependency validation | обычно read/compute |

Location Service разделяет оперативное состояние и долговременную историю: Redis отвечает на «где Brigade сейчас?», PostgreSQL/PostGIS — на исторические и пространственные запросы.

### `RecordPosition`

1. `PositionInput.Validate` проверяет identifiers/coordinates.
2. Repository `SaveCurrentLocation` атомарно применяет dedup/sequence и обновляет Redis state.
3. Repository возвращает флаг `Duplicate`.
4. Только новая позиция добавляется в история buffer.
5. Ошибка история buffer является best-effort failure: уже сохранённая текущий position не откатывается.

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

[Диаграмма вынесена в отдельный `.eraserdiagram`; см. разделы 18–19.]

### Geo zones

Создание/изменение/удаление разрешено `admin`, `system_admin`, `dispatcher`. Validation выполняется до authorization. Пространственные проверки выполняются PostGIS.

### Redis Sentinel

При `REDIS_MASTER_NAME + REDIS_SENTINEL_ADDRS` используется `redis.NewFailoverClient`. Location спрашивает Sentinel о текущем master вместо жёсткой привязки клиента к одному pod.

Топология: initial master + 2 replicas + 3 Sentinel, quorum 2.

Ограничение текущих manifests: replicas стартуют со статическим `--replicaof redis-location-master`; после failover и пересоздания pod role-bootstrap требует дополнительного hardening/operator-based решения.

### Ключевые инварианты

- старый sequence не перезаписывает новый;
- duplicate event не создаёт вторую история row;
- проблема история storage не отменяет текущий Redis state;
- stale/offline позиция не используется Dispatch как fresh;
- lost-signal event создаётся на переходе, а не на каждом scan;
- event не удаляется из Redis Stream до Kafka acknowledgement.

## 8. Авторизация

Geo zone mutate: admin/system_admin/dispatcher. Telemetry ingest может требовать transponder API key. gRPC read actor context приходит от Gateway.

Gateway-auth не заменяет доменные проверки: владелецship, Department/Brigade область доступа и текущее состояние проверяются там, где сервис владеет моделью.

## 9. Транзакционные границы

Redis hot state обновляется атомарно; PostGIS история пишется отдельно batch worker-ом; lost-signal uses Redis Stream before Kafka.

ACID заканчивается на локальном хранилище сервиса. gRPC/Kafka/S3/SMTP вызовы не являются частью PostgreSQL transaction.

## 10. Конкурентный доступ

`event_id` + monotonic `sequence` не позволяют duplicate/old event перезаписать текущее состояние.

## 11. Идемпотентность

Telemetry idempotency — event_id/sequence; Stream consumer group + stable event identity для relay.

## 12. Kafka

**Публикует:** `locations.events.v1` для lost-signal через Redis Stream relay.

Основная телеметрия Kafka не использует.

## 13. Фоновые обработчики

History writer, partition manager, signal monitor, Redis Stream -> Kafka relay.

## 14. Внешние зависимости

Redis + Sentinel; PostgreSQL/PostGIS; Kafka; transponder clients.

## 15. Работа при отказах

- Redis unavailable: нельзя silently принять последнее состояние, если его негде сохранить; policy должна быть fail/recovery.
- PostgreSQL unavailable: Текущее состояние может продолжить жить в Redis, но история degradation необходимо алертить.
- History buffer full: потеря historical point, но не оперативное состояние.
- Kafka unavailable: событие потери сигналаs остаются в Redis Stream.
- потребитель duplicate: event ID должен обеспечивать idempotency.
- Clock skew device vs серверная часть можно видеть по `recorded_at` vs `received_at`.

## 16. Инварианты

- old sequence не перезаписывает new;
- duplicate не создаёт вторую история;
- stale/offline не считается свежим для Dispatch;
- Stream event удаляется после Kafka ack.

## 17. Особые случаи

`recorded_at` устройства != `received_at` платформы. Hot state приоритетнее история persistence для operational path.

## 18. Sequence diagrams

Eraser DSL не встраивается в Markdown fenced-code, потому что Git Sync показывает такой блок как обычный код. Используются отдельные `.eraserdiagram`:

- [`location-architecture.eraserdiagram`](../diagrams/location-architecture.eraserdiagram)
- [`location-business-logic.eraserdiagram`](../diagrams/location-business-logic.eraserdiagram)
- [`location-sequence-2.eraserdiagram`](../diagrams/location-sequence-2.eraserdiagram)
- [`location-sequence.eraserdiagram`](../diagrams/location-sequence.eraserdiagram)

## 19. ERD

- [`location-erd.eraserdiagram`](../diagrams/location-erd.eraserdiagram) — редактируемая ERD.

Полный список таблиц, полей, ограничений и индексов остаётся в разделе 5.

## 20. Известные ограничения реализации

- History best-effort.
- Static replica bootstrap после Sentinel failover требует hardening.
- Redis не заменяет archive.

---

[К индексу сервисов](README.md) · [Индекс бизнес-логики](../reference/business-logic-index.md) · [Владение данными](../reference/data-владелецship.md)

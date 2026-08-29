# Location Service

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

## Location Service

Location — hybrid hot-state + historical geo service.

Current operational state:

```text
Redis
```

Historical state:

```text
PostgreSQL/PostGIS
```

Telemetry endpoint:

```text
POST /v1/positions
```

При включённом key:

```text
X-Transponder-Key
```

Position events дедуплицируются по `event_id`.

`sequence` защищает от out-of-order updates.

Redis layout включает:

```text
location:brigade:<uuid>
location:device:<id>:brigade
location:vehicle:<uuid>:brigade
locations:brigades:geo
locations:signal:last_seen
locations:events
```

Signal statuses:

```text
ONLINE
STALE
OFFLINE
```

При переходе в OFFLINE создаётся `BrigadeSignalLost`.

Это событие сначала атомарно записывается в:

```text
Redis Stream locations:events
```

а relay публикует его в:

```text
locations.events.v1
```

после чего выполняет:

```text
XACK
XDEL
```

Важно: текущая реализация не публикует каждую GPS point в Kafka — публикуется lost-signal event.

History writer пакетно пишет PostGIS через `pgx.CopyFrom`.

---


---

## Related documentation

- [Dispatch Service](dispatch.md)
- [Redis Architecture](../data-platform/redis.md)
- [Routing Service](routing.md)

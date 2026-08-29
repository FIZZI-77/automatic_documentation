# Notification Service

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

## Notification Service

Notification — durable notification subsystem.

Source of truth:

```text
PostgreSQL
```

Live fan-out:

```text
Redis Pub/Sub
```

Channels:
- in-app;
- WebSocket;
- FCM;
- SMTP;
- pluggable SMS.

Failed delivery использует exponential backoff.

После 8 неудачных попыток delivery становится:

```text
DEAD
```

FCM использует HTTP v1 API.

WebSocket endpoint на Gateway:

```text
GET /notifications/ws
```

После reconnect client должен читать durable notifications из PostgreSQL.

Current Kafka subscription set включает:

```text
tickets.events.v1
sla.events.v1
dispatch.events.v1
departments.events.v1
brigades.events.v1
locations.events.v1
routing.events.v1
files.events.v1
reports.events.v1
```

Architectural caveat:
- `dispatch.events.v1` topic подготовлен, но current Dispatch producer не найден;
- File README прямо указывает, что File Kafka не использует.

---


---

## Related documentation

- [Redis Architecture](../data-platform/redis.md)
- [Kafka Architecture](../architecture/kafka-event-architecture.md)

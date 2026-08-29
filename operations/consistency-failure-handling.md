# Consistency & Failure Handling

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

## Consistency Model

Система использует несколько consistency models.

## Local strong consistency

Внутри одного service:

```text
domain state + history + outbox
```

пишутся одной DB transaction.

## Cross-service eventual consistency

```text
Kafka event
 -> consumer
 -> local projection
```

## Location hot-state model

```text
Redis latest state
 -> async history buffer
 -> PostgreSQL/PostGIS
```

Latest operational state в Redis приоритетен для dispatch/routing.

## Analytics

```text
Kafka
 -> ClickHouse read model
```

Analytics не является transactional source of truth.

---

## Failure Handling

## API Gateway
- request timeout;
- 503/504 normalization;
- bounded transient retries;
- отсутствие unsafe retries arbitrary writes.

## Kafka
Transactional Outbox защищает DB commit -> broker publication.

Consumers должны быть idempotent по event/message ID.

## Location
- duplicate event не применяется повторно;
- out-of-order sequence отклоняется;
- Redis Stream сохраняет lost-signal event до Kafka acknowledgement.

## Dispatch
Compensation:
- release brigade;
- cancel route;
- mark failed operation.

## SLA / Report
`FOR UPDATE SKIP LOCKED` обеспечивает multi-worker coordination.

---


---

## Related documentation

- [Kafka Architecture](../architecture/kafka-event-architecture.md)
- [Dispatch Service](../services/dispatch.md)
- [Location Service](../services/location.md)

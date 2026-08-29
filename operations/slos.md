# Suggested SLO Domains

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

## Suggested SLO Domains

## API Gateway
- availability;
- p95/p99 latency;
- 5xx rate;
- gRPC upstream error rate.

## Dispatch
- Preview latency;
- reservation success;
- AutoDispatch success;
- compensation count.

## Location
- telemetry ingestion success;
- freshness ratio;
- stale/offline brigade ratio;
- lost-signal detection delay.

## Kafka
- consumer lag;
- under-replicated partitions;
- ISR;
- outbox backlog;
- DLQ rate.

## PostgreSQL
- leader availability;
- replication lag;
- PgBouncer saturation;
- slow queries;
- backup age.

## Notification
- delivery success;
- retry backlog;
- DEAD delivery count;
- active WebSocket sessions.

---


---

## Related documentation

- [Observability Stack](../observability/README.md)
- [Reliability & High Availability](../architecture/reliability-ha.md)

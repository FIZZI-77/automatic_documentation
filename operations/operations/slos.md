# Рекомендуемые области SLO

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и манифестами Kubernetes.

## Рекомендуемые области SLO

## API Gateway
- availability;
- p95/p99 latency;
- 5xx rate;
- gRPC upstream error rate.

## Dispatch
- Preview latency;
- reservation success;
- AutoDispatch success;
- Компенсация count.

## Location
- телеметрия ingestion success;
- freshness ratio;
- stale/offline brigade ratio;
- lost-signal detection delay.

## Kafka
- потребитель lag;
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
- повторная попытка backlog;
- DEAD delivery count;
- active WebSocket sessions.

---


---

## Связанные разделы

- [Стек наблюдаемости](../observability/README.md)
- [Отказоустойчивость и высокая доступность](../architecture/reliability-ha.md)

# Analytics Service

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

## Analytics Service

Analytics — Kafka-driven ClickHouse read model.

Flow:

```text
Kafka
 -> Analytics
 -> ClickHouse
```

Read model содержит агрегаты для:
- ticket volumes;
- lifecycle durations;
- SLA breaches;
- breakdowns;
- asset summary.

Analytics является read-only относительно transactional business flow.

Replay возможен созданием нового Kafka consumer group.

## Current production limitation

Current K8s topology не подтверждает полноценный ClickHouse HA cluster.

Analytics README рекомендует при реальной production load:
- ClickHouse Keeper;
- replicated local tables;
- Distributed query tables;
- минимум 2 shards × 2 replicas.

Это future hardening, а не current implemented HA topology.

---


---

## Related documentation

- [Report Service](report.md)
- [Kafka Architecture](../architecture/kafka-event-architecture.md)

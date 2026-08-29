# Audit Service

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

## Audit Service

Audit формирует append-only audit trail.

Flow:

```text
Kafka
 -> Audit Service
 -> PostgreSQL
```

Сервис:
- независимо consumes domain events;
- deduplicates по topic + event ID;
- не находится в business write path;
- предоставляет read-only gRPC queries;
- ориентирован на admin/dispatcher access.

---


---

## Related documentation

- [Kafka Architecture](../architecture/kafka-event-architecture.md)

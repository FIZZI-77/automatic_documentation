# SLA Service

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

## SLA Service

SLA consumes:

```text
tickets.events.v1
```

и рассчитывает response/resolution deadlines.

Rule matching учитывает:
- department;
- category;
- priority.

Unset fields работают как wildcards.

SLA хранит:
- rules;
- current SLA state;
- history;
- inbox;
- outbox.

Deadline scanner безопасен для concurrent replicas через:

```text
FOR UPDATE SKIP LOCKED
```

Kafka output:

```text
sla.events.v1
```

---


---

## Related documentation

- [Ticket Service](ticket.md)
- [Kafka Architecture](../architecture/kafka-event-architecture.md)

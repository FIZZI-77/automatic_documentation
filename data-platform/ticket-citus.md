# Ticket Database — Citus

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

## Ticket Database — Citus

Ticket вынесен в distributed PostgreSQL topology.

Coordinator:

```text
Citus group 0
Patroni replicas: 3
```

Worker Group 1:

```text
Citus group 1
Patroni replicas: 2
```

Worker Group 2:

```text
Citus group 2
Patroni replicas: 2
```

Flow:

```text
Ticket
 -> PgBouncer Ticket
 -> Citus Coordinator
    -> Worker Group 1
    -> Worker Group 2
```

Base Citus StatefulSet PVC:

```text
100Gi
```

per group template.

Coordinator/worker pods используют Patroni API и postgres-exporter.

---


---

## Related documentation

- [Ticket Service](../services/ticket.md)
- [PostgreSQL Platform](postgresql-platform.md)
- [Backup & Recovery](backup-recovery.md)

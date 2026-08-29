# База данных Ticket Service на Citus

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и манифестами Kubernetes.

## База данных Ticket Service на Citus

Ticket вынесен в распределённую топологию PostgreSQL.

Coordinator:

```text
Citus group 0
Patroni replicas: 3
```

фоновый обработчик Group 1:

```text
Citus group 1
Patroni replicas: 2
```

фоновый обработчик Group 2:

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

Coordinator/фоновый обработчик pods используют Patroni API и postgres-exporter.

---


---

## Связанные разделы

- [Ticket Service](../services/ticket.md)
- [PostgreSQL Platform](postgresql-platform.md)
- [Резервное копирование и восстановление](backup-recovery.md)

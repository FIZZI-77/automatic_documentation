# База данных Ticket Service на Citus

> **Источник истины:** ветка `test`, фиксация `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и манифестами Kubernetes.

## База данных Ticket Service на Citus

Ticket вынесен в распределённую топологию PostgreSQL.

координатор:

```text
Citus group 0
Patroni replicas: 3
```

фоновый обработчик группа 1:

```text
Citus group 1
Patroni replicas: 2
```

фоновый обработчик группа 2:

```text
Citus group 2
Patroni replicas: 2
```

процесс:

```text
Ticket
 -> PgBouncer Ticket
 -> Citus Coordinator
    -> Worker Group 1
    -> Worker Group 2
```

базовый Citus StatefulSet PVC:

```text
100Gi
```

per группа шаблон.

координатор/фоновый обработчик поды используют Patroni API и postgres-exporter.

---


---

## Связанные разделы

- [Ticket Service](../services/ticket.md)
- [PostgreSQL платформа](postgresql-platform.md)
- [Резервное копирование и восстановление](backup-recovery.md)

# PostgreSQL Platform и PgBouncer

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и манифестами Kubernetes.

## PostgreSQL Platform

Production overlay вводит единую HA-платформу PostgreSQL.

Topology:

```text
postgres-platform
replicas: 3
```

Patroni обеспечивает leader election и replication.

Services:

```text
postgres-platform-nodes
postgres-platform-primary
postgres-platform-replicas
```

Pod anti-affinity размещает Patroni members на разных Kubernetes hosts.

## Владение базами данных

Platform cluster обслуживает логические базы данных следующих services:

- Auth;
- Department;
- Profile;
- Brigade;
- Location;
- Routing;
- Dispatch;
- File;
- SLA;
- Notification;
- Audit;
- Report;
- Asset.

Каждый service сохраняет логическое владение своей database.

Production standalone base Postgres StatefulSets патчатся в:

```text
replicas: 0
```

чтобы не конкурировать с HA platform.

## Текущие базовые ресурсы Patroni

```text
requests:
  cpu: 500m
  memory: 2Gi

limits:
  cpu: 4
  memory: 8Gi
```

Platform PVC:

```text
200Gi
ReadWriteOnce
storageClass: standard-rwo
```

политика сохранения PVC:

```text
whenDeleted: Retain
whenScaled: Retain
```

---

## PgBouncer

Клиенты БД проходят через PgBouncer.

Logical endpoints:

```text
pgbouncer-platform-primary
pgbouncer-platform-replicas

pgbouncer-ticket-primary
pgbouncer-ticket-replicas
```

Purpose:
- пулинг соединений;
- control of рост числа подключений к БД;
- разделение записи и чтения.

Primary endpoint используется для writes.

Replica endpoint используется сервисами с separate read pool.

---


---

## Связанные разделы

- [Ticket Citus Cluster](ticket-citus.md)
- [Резервное копирование и восстановление](backup-recovery.md)
- [Отказоустойчивость и высокая доступность](../architecture/reliability-ha.md)

# PostgreSQL Platform & PgBouncer

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

## PostgreSQL Platform

Production overlay вводит consolidated HA PostgreSQL platform.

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

## Database ownership

Platform cluster обслуживает logical databases следующих services:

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

Каждый service сохраняет logical ownership своей database.

Production standalone base Postgres StatefulSets патчатся в:

```text
replicas: 0
```

чтобы не конкурировать с HA platform.

## Current Patroni resource baseline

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

PVC retention:

```text
whenDeleted: Retain
whenScaled: Retain
```

---

## PgBouncer

Database clients проходят через PgBouncer.

Logical endpoints:

```text
pgbouncer-platform-primary
pgbouncer-platform-replicas

pgbouncer-ticket-primary
pgbouncer-ticket-replicas
```

Purpose:
- connection pooling;
- control of DB connection fan-out;
- write/read routing.

Primary endpoint используется для writes.

Replica endpoint используется сервисами с separate read pool.

---


---

## Related documentation

- [Ticket Citus Cluster](ticket-citus.md)
- [Backup & Recovery](backup-recovery.md)
- [Reliability & High Availability](../architecture/reliability-ha.md)

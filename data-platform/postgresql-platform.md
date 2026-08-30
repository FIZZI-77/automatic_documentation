# PostgreSQL платформа и PgBouncer

> **Источник истины:** ветка `test`, фиксация `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и манифестами Kubernetes.

## PostgreSQL платформа

продакшен-overlay вводит единую HA-платформу PostgreSQL.

Topology:

```text
postgres-platform
replicas: 3
```

Patroni обеспечивает лидер выбор и репликация.

сервисы:

```text
postgres-platform-nodes
postgres-platform-primary
postgres-platform-replicas
```

под anti-affinity размещает Patroni участники на разных Kubernetes узлы.

## Владение базами данных

платформа кластер обслуживает логические базы данных следующих сервисы:

- Auth;
- Department;
- Profile;
- Brigade;
- Location;
- Routing;
- Dispatch;
- файл;
- SLA;
- Notification;
- аудит;
- Report;
- Asset.

Каждый сервис сохраняет логическое владение своей database.

продакшен отдельный базовый Postgres StatefulSets патчатся в:

```text
replicas: 0
```

чтобы не конкурировать с HA платформа.

## Текущие базовые ресурсы Patroni

```text
requests:
  cpu: 500m
  memory: 2Gi

limits:
  cpu: 4
  memory: 8Gi
```

платформа PVC:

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

логический точки подключения:

```text
pgbouncer-platform-primary
pgbouncer-platform-replicas

pgbouncer-ticket-primary
pgbouncer-ticket-replicas
```

Purpose:
- пулинг соединений;
- управление of рост числа подключений к БД;
- разделение записи и чтения.

основной точка подключения используется для записи.

реплика точка подключения используется сервисами с отдельный чтение пул.

---


---

## Связанные разделы

- [Ticket Citus кластер](ticket-citus.md)
- [Резервное копирование и восстановление](backup-recovery.md)
- [Отказоустойчивость и высокая доступность](../architecture/reliability-ha.md)

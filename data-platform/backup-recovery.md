# Backup & Recovery

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

## PostgreSQL Backup and Recovery

PostgreSQL HA image использует:

```text
pgBackRest
```

Repository:

```text
S3 / MinIO
```

Bucket:

```text
postgres-backups
```

Features:
- zstd compression;
- async WAL archive;
- retention configuration.

Platform backup CronJob:

```text
17 1 * * *
```

Concurrency:

```text
Forbid
```

Daily job выполняет differential backup.

Manifests также содержат:
- backup bucket init;
- backup initialization;
- Ticket/Citus backup jobs.

Operational requirement:

**backup считается рабочим только после проверенного restore drill.**

---


---

## Related documentation

- [PostgreSQL Platform](postgresql-platform.md)
- [Ticket Citus Cluster](ticket-citus.md)
- [Production Hardening](../operations/production-hardening.md)

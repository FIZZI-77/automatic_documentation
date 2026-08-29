# Резервное копирование и восстановление

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и манифестами Kubernetes.

## Резервное копирование и восстановление PostgreSQL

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
- асинхронное архивирование WAL;
- настройки срока хранения.

Platform backup CronJob:

```text
17 1 * * *
```

Concurrency:

```text
Forbid
```

Ежедневная задача выполняет дифференциальную резервную копию.

манифесты также содержат:
- инициализация bucket для резервных копий;
- инициализация механизма резервного копирования;
- Ticket/Citus задачи резервного копирования.

Эксплуатационное требование:

**backup считается рабочим только после проверенного проверочное восстановление.**

---


---

## Связанные разделы

- [PostgreSQL Platform](postgresql-platform.md)
- [Ticket Citus Cluster](ticket-citus.md)
- [Production Hardening](../operations/production-hardening.md)

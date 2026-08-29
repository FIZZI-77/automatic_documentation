# MinIO & Object Storage

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

## MinIO

MinIO — S3-compatible object storage.

Consumers:

```text
File Service
pgBackRest
```

Use cases:
- attachments;
- user files;
- generated reports;
- PostgreSQL backups.

Production storage baseline:

```text
100Gi
```

Current repository topology не подтверждает distributed MinIO HA.

Поэтому MinIO — отдельная production availability concern.

---


---

## Related documentation

- [File Service](../services/file.md)
- [Report Service](../services/report.md)
- [Backup & Recovery](backup-recovery.md)

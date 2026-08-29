# MinIO и объектное хранилище

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и манифестами Kubernetes.

## MinIO

MinIO — S3-совместимое объектное хранилище.

потребители:

```text
File Service
pgBackRest
```

Сценарии использования:
- attachments;
- user files;
- сформированные отчёты;
- резервные копии PostgreSQL.

Production Хранилище baseline:

```text
100Gi
```

Текущая топология репозитория не подтверждает распределённую HA-конфигурацию MinIO.

Поэтому MinIO — отдельная отдельная задача обеспечения высокой доступности.

---


---

## Связанные разделы

- [File Service](../services/file.md)
- [Report Service](../services/report.md)
- [Резервное копирование и восстановление](backup-recovery.md)

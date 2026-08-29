# File Service

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

## File Service

File хранит:

```text
metadata -> PostgreSQL
binary objects -> MinIO/S3
```

Бинарные данные не проходят через gRPC.

Upload flow:

```text
CreateUpload
 -> presigned URL
 -> client PUT directly to object storage
 -> ConfirmUpload
 -> LinkFile
```

Download:

```text
GetDownloadURL -> presigned URL
```

Максимальный размер файла:

```text
25 MiB
```

Типы включают JPEG, PNG, WebP, PDF, CSV, XLSX.

**Current implementation:** File Service не использует Kafka и outbox.


---


---

## Related documentation

- [MinIO & Object Storage](../data-platform/minio.md)
- [Report Service](report.md)

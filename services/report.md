# Report Service

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

## Report Service

Report асинхронно генерирует:

```text
PDF
XLSX
CSV
```

PostgreSQL хранит:
- report jobs;
- filters;
- state;
- generated file ID;
- outbox.

State machine:

```text
PENDING -> PROCESSING -> COMPLETED
                  \
                   -> FAILED
```

Pending report можно cancel.

Failed report можно retry.

Worker использует:

```text
FOR UPDATE SKIP LOCKED
```

что позволяет безопасно запускать несколько Report replicas.

Generation flow:

```text
Report job
 -> Analytics Service
 -> generator
 -> File Service
 -> MinIO/S3
 -> mark COMPLETED
```

Sync dependencies:

```text
Report -> Analytics
Report -> File
```

Kafka:

```text
consume: tickets.events.v1
produce: reports.events.v1
```

Ticket consumes report result events.

---


---

## Related documentation

- [Analytics Service](analytics.md)
- [File Service](file.md)
- [Ticket Service](ticket.md)

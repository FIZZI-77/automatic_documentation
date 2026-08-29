# Department Service

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

## Department Service

Department является system of record для organizational departments.

Statuses:

```text
ACTIVE
INACTIVE
ARCHIVED
```

Другие сервисы хранят `department_id` как logical reference.

Cross-service FK не используются.

Основные операции:
- create;
- get;
- list;
- update;
- archive/delete semantics.

Mutation rules находятся внутри service layer.

Kafka:

```text
departments.events.v1
```

---


---

## Related documentation

- [Profile Service](profile.md)
- [Brigade Service](brigade.md)

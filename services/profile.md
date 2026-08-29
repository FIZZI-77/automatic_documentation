# Profile Service

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

## Profile Service

Profile разделяет две модели.

## UserProfile
- full name;
- phone;
- avatar file ID;
- preferred contact method.

## WorkProfile
- user profile;
- department;
- employee number;
- position;
- work status.

Statuses:

```text
ACTIVE
INACTIVE
ON_SHIFT
OFF_SHIFT
SUSPENDED
```

Profile также управляет:
- certification types;
- worker certifications;
- certification verification/rejection/revocation;
- skill grants;
- effective worker skills.

Каталог skills принадлежит Brigade Service.

Sync dependencies:

```text
Profile -> Auth
Profile -> Department
```

Kafka output:

```text
profiles.events.v1
```

Brigade поддерживает локальную projection этих events.

---


---

## Related documentation

- [Auth Service](auth.md)
- [Department Service](department.md)
- [Brigade Service](brigade.md)

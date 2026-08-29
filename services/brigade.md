# Brigade Service

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

## Brigade Service

Brigade владеет:
- brigade aggregate;
- members;
- member roles;
- member availability;
- skills catalogue;
- brigade skills;
- schedules;
- service zones;
- status history.

Brigade statuses:

```text
ACTIVE
INACTIVE
AVAILABLE
BUSY
ON_ROUTE
ON_SITE
OFFLINE
ARCHIVED
```

Member roles:

```text
LEAD
DRIVER
TECHNICIAN
TRAINEE
```

Ключевые Dispatch-facing methods:

```text
GetAvailableBrigades
CheckBrigadeCanHandleTicket
SetBrigadeStatus
```

`CheckBrigadeCanHandleTicket` учитывает:
- department;
- availability/status;
- service zone;
- required skills;
- required member roles.

Sync:

```text
Brigade -> Department
Brigade -> Profile
```

Kafka consumes:

```text
profiles.events.v1
routing.events.v1
tickets.events.v1
```

Consumer groups включают:

```text
brigade-profile-projection-v1
brigade-routing-projection-v1
brigade-ticket-lifecycle-v1
```

Kafka producer:

```text
brigades.events.v1
```

---


---

## Related documentation

- [Profile Service](profile.md)
- [Department Service](department.md)
- [Dispatch Service](dispatch.md)

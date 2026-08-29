# Ticket Service

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

## Ticket Service

Ticket владеет lifecycle заявок.

Statuses:

```text
NEW
ASSIGNED
IN_PROGRESS
DONE
CANCELED
```

Priorities:

```text
LOW
MEDIUM
HIGH
EMERGENCY
```

Основные данные:
- department;
- category;
- creator;
- assigned brigade;
- address;
- coordinates;
- priority;
- lifecycle timestamps.

Каждый state transition должен писать:

```text
TicketStatusHistory
```

Ticket persistently выполняет `AssignBrigade`, но выбор бригады и reservation orchestration принадлежат Dispatch.

Kafka producer:

```text
tickets.events.v1
```

Kafka consumers:

```text
routing.events.v1
reports.events.v1
```

---


---

## Related documentation

- [Dispatch Service](dispatch.md)
- [SLA Service](sla.md)
- [Report Service](report.md)

# Kafka & Event-Driven Architecture

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

## Kafka Architecture

Kafka работает в:

```text
KRaft mode
```

без ZooKeeper.

Topology:

```text
3 brokers/controllers
```

Broker defaults:

```text
default replication factor = 3
min.insync.replicas = 2
offsets replication factor = 3
transaction state log replication factor = 3
```

Основные domain topics:

```text
auth.events.v1
profiles.events.v1
departments.events.v1
brigades.events.v1
tickets.events.v1
routing.events.v1
locations.events.v1
sla.events.v1
notifications.events.v1
reports.events.v1
assets.events.v1
```

Integration/configuration также содержит:

```text
dispatch.events.v1
files.events.v1
```

но active producers текущим кодом не подтверждены.

Retry/DLQ создаются для:

```text
profiles.events.v1
tickets.events.v1
routing.events.v1
```

в формате:

```text
<topic>.retry
<topic>.dlq
```

## Active producers

```text
Auth
Profile
Department
Brigade
Ticket
Location
Routing
SLA
Report
Asset
```

## Active/configured consumers

| Consumer | Topics / source |
|---|---|
| Brigade | profiles, routing, tickets |
| Routing | tickets |
| Ticket | routing, reports |
| SLA | tickets |
| Report | tickets |
| Notification | configured domain set |
| Analytics | `KAFKA_TOPICS` |
| Audit | `KAFKA_TOPICS` |

---

## Transactional Outbox

Основной event publication pattern:

```text
BEGIN
  update domain state
  insert outbox_events
COMMIT

Outbox Relay
  -> read pending outbox
  -> publish Kafka
  -> mark delivered
```

Transactional Outbox подтверждён для:
- Auth;
- Profile;
- Department;
- Brigade;
- Ticket;
- Routing;
- SLA;
- Report;
- Asset.

Это устраняет классический dual-write между PostgreSQL commit и Kafka publish.

Location использует другой durable relay:

```text
Redis Stream -> Kafka
```

для lost-signal events.

File current implementation Kafka/outbox не использует.

---


---

## Related documentation

- [Service Communication](service-communication.md)
- [SLA Service](../services/sla.md)
- [Notification Service](../services/notification.md)
- [Analytics Service](../services/analytics.md)

# Kafka и событийная архитектура

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и манифестами Kubernetes.

## Архитектура Kafka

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

но active производители текущим кодом не подтверждены.

повторная попытка/DLQ создаются для:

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

## Активные производители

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

## Активные и настроенные потребители

| потребитель | Topics / source |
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

## Транзакционный Outbox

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

для событие потери сигналаs.

File Текущая реализация Kafka/outbox не использует.

---


---

## Связанные разделы

- [Взаимодействие сервисов](service-communication.md)
- [SLA Service](../services/sla.md)
- [Notification Service](../services/notification.md)
- [Analytics Service](../services/analytics.md)

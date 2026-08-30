# Kafka и событийная архитектура

> **Источник истины:** ветка `test`, фиксация `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и манифестами Kubernetes.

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

брокер defaults:

```text
default replication factor = 3
min.insync.replicas = 2
offsets replication factor = 3
transaction state log replication factor = 3
```

Основные домен topics:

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

интеграция/конфигурация также содержит:

```text
dispatch.events.v1
files.events.v1
```

но активный производители текущим кодом не подтверждены.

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

| потребитель | topics / источник |
|---|---|
| Brigade | profiles, routing, tickets |
| Routing | tickets |
| Ticket | routing, reports |
| SLA | tickets |
| Report | tickets |
| Notification | настроен домен набор |
| аналитика | `KAFKA_TOPICS` |
| аудит | `KAFKA_TOPICS` |

---

## Транзакционный outbox

Основной событие publication pattern:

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

Это устраняет классический двойная запись между PostgreSQL фиксация и Kafka publish.

Location использует другой надёжно сохраняемый relay:

```text
Redis Stream -> Kafka
```

для событие потери сигнала.

файл Текущая реализация Kafka/outbox не использует.

---


---

## Связанные разделы

- [Взаимодействие сервисов](service-communication.md)
- [SLA Service](../services/sla.md)
- [Notification Service](../services/notification.md)
- [Analytics Service](../services/analytics.md)

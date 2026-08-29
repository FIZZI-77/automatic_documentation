# Каталог событий

## Topics с активными производителями

| производитель | Topic | Delivery pattern | Main потребители |
|---|---|---|---|
| Auth | `auth.events.v1` | PostgreSQL Transactional Outbox | configured audit/analytics/notification потребители as applicable |
| Profile | `profiles.events.v1` | Transactional Outbox | Brigade проекция |
| Department | `departments.events.v1` | Transactional Outbox | Notification/Audit/Analytics as configured |
| Brigade | `brigades.events.v1` | Transactional Outbox | Notification/Audit/Analytics |
| Ticket | `tickets.events.v1` | Transactional Outbox | Brigade, Routing, SLA, Report, Notification, Analytics, Audit |
| Location | `locations.events.v1` | Redis Stream relay | Notification/Audit/Analytics as configured |
| Routing | `routing.events.v1` | Transactional Outbox | Brigade, Ticket, Notification, Audit/Analytics |
| SLA | `sla.events.v1` | Transactional Outbox | Notification, Analytics, Audit |
| Report | `reports.events.v1` | Transactional Outbox | Ticket, Notification/Audit/Analytics |
| Asset | `assets.events.v1` | Transactional Outbox | Analytics/Audit and configured потребители |

## Topics в конфигурации интеграций без подтверждённого активного производителя

- `dispatch.events.v1`
- `files.events.v1`

Do not document these as guaranteed active производители until their service bootstrap contains производитель/outbox wiring.

## Структуры дедупликации на стороне потребителя

- Brigade: `inbox_events`, `routing_inbox_events`, `ticket_inbox_events`
- Ticket: `routing_inbox_events`, `completion_report_inbox`
- Routing: `ticket_inbox_events`
- SLA: `ticket_event_inbox`
- Notification: `event_inbox`
- Audit: `UNIQUE(topic,event_id)`
- Analytics: `ReplacingMergeTree(version)` keyed by `(topic,event_id)`

## Повторные попытки / DLQ

Repository topic initialization creates `.retry` and `.dlq` variants for:
- `profiles.events.v1`
- `tickets.events.v1`
- `routing.events.v1`

See [Архитектура Kafka](../architecture/kafka-event-architecture.md).

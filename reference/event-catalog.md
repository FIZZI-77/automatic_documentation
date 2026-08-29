# Event Catalog

## Active producer topics

| Producer | Topic | Delivery pattern | Main consumers |
|---|---|---|---|
| Auth | `auth.events.v1` | PostgreSQL Transactional Outbox | configured audit/analytics/notification consumers as applicable |
| Profile | `profiles.events.v1` | Transactional Outbox | Brigade projection |
| Department | `departments.events.v1` | Transactional Outbox | Notification/Audit/Analytics as configured |
| Brigade | `brigades.events.v1` | Transactional Outbox | Notification/Audit/Analytics |
| Ticket | `tickets.events.v1` | Transactional Outbox | Brigade, Routing, SLA, Report, Notification, Analytics, Audit |
| Location | `locations.events.v1` | Redis Stream relay | Notification/Audit/Analytics as configured |
| Routing | `routing.events.v1` | Transactional Outbox | Brigade, Ticket, Notification, Audit/Analytics |
| SLA | `sla.events.v1` | Transactional Outbox | Notification, Analytics, Audit |
| Report | `reports.events.v1` | Transactional Outbox | Ticket, Notification/Audit/Analytics |
| Asset | `assets.events.v1` | Transactional Outbox | Analytics/Audit and configured consumers |

## Topics present in integration configuration but without confirmed current producer wiring

- `dispatch.events.v1`
- `files.events.v1`

Do not document these as guaranteed active producers until their service bootstrap contains producer/outbox wiring.

## Consumer-side dedup structures

- Brigade: `inbox_events`, `routing_inbox_events`, `ticket_inbox_events`
- Ticket: `routing_inbox_events`, `completion_report_inbox`
- Routing: `ticket_inbox_events`
- SLA: `ticket_event_inbox`
- Notification: `event_inbox`
- Audit: `UNIQUE(topic,event_id)`
- Analytics: `ReplacingMergeTree(version)` keyed by `(topic,event_id)`

## Retry / DLQ

Repository topic initialization creates `.retry` and `.dlq` variants for:
- `profiles.events.v1`
- `tickets.events.v1`
- `routing.events.v1`

See [Kafka Architecture](../architecture/kafka-event-architecture.md).

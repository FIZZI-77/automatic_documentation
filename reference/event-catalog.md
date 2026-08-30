# Каталог событий

## topics с активными производителями

| производитель | topic | доставка pattern | основной потребители |
|---|---|---|---|
| Auth | `auth.events.v1` | PostgreSQL Transactional Outbox | настроен аудит/аналитика/notification потребители as applicable |
| Profile | `profiles.events.v1` | Transactional Outbox | Brigade проекция |
| Department | `departments.events.v1` | Transactional Outbox | Notification/аудит/аналитика as настроен |
| Brigade | `brigades.events.v1` | Transactional Outbox | Notification/аудит/аналитика |
| Ticket | `tickets.events.v1` | Transactional Outbox | Brigade, Routing, SLA, Report, Notification, аналитика, аудит |
| Location | `locations.events.v1` | Redis Stream relay | Notification/аудит/аналитика as настроен |
| Routing | `routing.events.v1` | Transactional Outbox | Brigade, Ticket, Notification, аудит/аналитика |
| SLA | `sla.events.v1` | Transactional Outbox | Notification, аналитика, аудит |
| Report | `reports.events.v1` | Transactional Outbox | Ticket, Notification/аудит/аналитика |
| Asset | `assets.events.v1` | Transactional Outbox | аналитика/аудит and настроен потребители |

## topics в конфигурации интеграций без подтверждённого активного производителя

- `dispatch.events.v1`
- `files.events.v1`

Не следует документировать их как гарантированно активных производителей, пока инициализация соответствующего сервиса не содержит подключение producer/outbox.

## Структуры дедупликации на стороне потребителя

- Brigade: `inbox_events`, `routing_inbox_events`, `ticket_inbox_events`
- Ticket: `routing_inbox_events`, `completion_report_inbox`
- Routing: `ticket_inbox_events`
- SLA: `ticket_event_inbox`
- Notification: `event_inbox`
- аудит: `UNIQUE(topic,event_id)`
- аналитика: `ReplacingMergeTree(version)` keyed by `(topic,event_id)`

## Повторные попытки / DLQ

репозиторий данных topic initialization creates `.retry` and `.dlq` variants for:
- `profiles.events.v1`
- `tickets.events.v1`
- `routing.events.v1`

See [Архитектура Kafka](../architecture/kafka-event-architecture.md).

# Сводная схема БД

> Быстрый индекс владение данными таблиц. Полное описание каждого поля находится на странице соответствующего сервиса.

| сервис | Хранилище | таблицы / structures |
|---|---|---|
| [Auth](../services/auth.md) | PostgreSQL | `users`, `sessions`, `refresh_tokens`, `signing_keys`, `roles`, `user_roles`, `one_time_tokens`, `outbox_events`, `idempotency_keys` |
| [Profile](../services/profile.md) | PostgreSQL | `user_profiles`, `work_profiles`, `work_profile_status_history`, `certification_types`, `certification_type_skills`, `work_profile_certifications`, `work_profile_skill_grants`, `processed_events`, `outbox_events`, `idempotency_keys` |
| [Department](../services/department.md) | PostgreSQL | `departments`, `outbox_events`, `idempotency_keys` |
| [Brigade](../services/brigade.md) | PostgreSQL/PostGIS | `brigades`, `brigade_members`, `brigade_member_history`, `brigade_member_status_history`, `skills`, `brigade_skills`, `brigade_schedule`, `brigade_status_history`, `brigade_zones`, `inbox_events`, `brigade_member_skills`, `routing_inbox_events`, `brigade_route_projection`, `ticket_inbox_events`, outbox/idempotency |
| [Ticket](../services/ticket.md) | PostgreSQL/Citus | `ticket_categories`, `tickets`, `ticket_status_history`, `ticket_reports`, `ticket_report_files`, `completion_report_inbox`, `routing_inbox_events`, `outbox_events`, `idempotency_keys` |
| [Location](../services/location.md) | Redis + PostgreSQL/PostGIS | `position_history` партиции, `geo_zones`; Redis текущий-состояние ключи/Stream |
| [Routing](../services/routing.md) | PostgreSQL | `routes`, `outbox_events`, `ticket_inbox_events` |
| [Dispatch](../services/dispatch.md) | PostgreSQL | `dispatch_operations` |
| [файл](../services/file.md) | PostgreSQL + MinIO | `files`; бинарный objects in S3-compatible Хранилище |
| [SLA](../services/sla.md) | PostgreSQL | `sla_rules`, `ticket_slas`, `sla_history`, `ticket_event_inbox`, `outbox_events` |
| [Notification](../services/notification.md) | PostgreSQL + Redis | `notification_preferences`, `devices`, `notification_templates`, `notifications`, `deliveries`, `event_inbox`, `ticket_recipients` |
| [аудит](../services/audit.md) | PostgreSQL | immutable `audit_entries` |
| [аналитика](../services/analytics.md) | ClickHouse | `analytics.domain_events` |
| [Report](../services/report.md) | PostgreSQL | `reports`, `outbox_events` |
| [Asset](../services/asset.md) | PostgreSQL/PostGIS | `assets`, `asset_status_history`, `asset_incidents`, `asset_repairs`, `asset_inspections`, `maintenance_plans`, `failure_predictions`, `outbox_events` |

## Правило владения данными

Межсервисные идентификаторы являются логическими ссылками. Внешние ключи используются внутри одной базы и одного доменного контекста, но не между базами, принадлежащими разным сервисам.

Examples:

```text
Profile.work_profiles.department_id
    -> logical Department ID

Ticket.tickets.brigade_id
    -> logical Brigade ID

File.files.resource_id
    -> polymorphic logical resource ID
```

Это сохраняет независимость миграций схем, восстановления, автоматического переключения при отказе и владения данными сервисов.

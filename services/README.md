# Domain Services

Backend состоит из 15 Go/gRPC сервисов. Каждый сервис владеет своей доменной моделью и persistence boundary.

| Service | Main responsibility |
|---|---|
| [Auth](auth.md) | Identity, JWT, sessions |
| [Profile](profile.md) | User/work profiles, certifications |
| [Department](department.md) | Organizational departments |
| [Brigade](brigade.md) | Brigades, members, skills, zones |
| [Ticket](ticket.md) | Ticket lifecycle |
| [Dispatch](dispatch.md) | Assignment orchestration |
| [Location](location.md) | Live geolocation and history |
| [Routing](routing.md) | Routes, ETA, candidate ranking |
| [File](file.md) | File metadata and object storage |
| [SLA](sla.md) | Response/resolution deadlines |
| [Notification](notification.md) | Durable notifications and delivery |
| [Audit](audit.md) | Append-only audit read model |
| [Analytics](analytics.md) | ClickHouse analytical read model |
| [Report](report.md) | Async report generation |
| [Asset](asset.md) | City infrastructure registry and risk model |

See also:
- [Service Communication](../architecture/service-communication.md)
- [Kafka & Event-Driven Architecture](../architecture/kafka-event-architecture.md)

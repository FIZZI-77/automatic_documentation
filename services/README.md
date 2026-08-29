# Domain Services — Detailed Developer Documentation

Каждая service page теперь является не кратким overview, а подробным developer/design reference.

Обычно внутри страницы есть:

1. bounded context и ответственность;
2. фактическое source layout;
3. внутренние layers;
4. domain models/enums/state machines;
5. **ERD в Eraser diagram-as-code**;
6. **каждая DB table и каждое поле с объяснением назначения**;
7. indexes/constraints и зачем они нужны;
8. основные service methods и side effects;
9. sequence/flow diagrams ключевых workflows;
10. synchronous dependencies;
11. Kafka producer/consumer/outbox/inbox;
12. concurrency/idempotency/consistency;
13. security и failure modes;
14. links на отдельные `.eraserdiagram` sources.

| Service | Detailed documentation |
|---|---|
| Auth | [Auth Service](auth.md) |
| Profile | [Profile Service](profile.md) |
| Department | [Department Service](department.md) |
| Brigade | [Brigade Service](brigade.md) |
| Ticket | [Ticket Service](ticket.md) |
| Dispatch | [Dispatch Service](dispatch.md) |
| Location | [Location Service](location.md) |
| Routing | [Routing Service](routing.md) |
| File | [File Service](file.md) |
| SLA | [SLA Service](sla.md) |
| Notification | [Notification Service](notification.md) |
| Audit | [Audit Service](audit.md) |
| Analytics | [Analytics Service](analytics.md) |
| Report | [Report Service](report.md) |
| Asset | [Asset Service](asset.md) |

## Cross-service indexes

- [Correct synchronous communication graph](../architecture/service-communication.md)
- [Kafka/event architecture](../architecture/kafka-event-architecture.md)
- [Database schema index](../reference/database-schema-index.md)
- [Service method index](../reference/service-method-index.md)
- [Event catalog](../reference/event-catalog.md)
- [Data ownership](../reference/data-ownership.md)
- [Diagram sources](../diagrams/README.md)

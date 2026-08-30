# Доменные сервисы — подробная документация для разработчиков

Каждая service page теперь является не кратким overview, а подробным developer/design reference.

Обычно внутри страницы есть:

1. доменный контекст и ответственность;
2. фактическое Структура исходного кода;
3. внутренние layers;
4. domain models/enums/state machines;
5. **ERD в Eraser diagram-as-code**;
6. **каждая DB table и каждое поле с объяснением назначения**;
7. indexes/constraints и зачем они нужны;
8. основные Методы сервиса и side effects;
9. sequence/flow diagrams ключевых workflows;
10. synchronous dependencies;
11. Производитель событий Kafka/потребитель/outbox/inbox;
12. concurrency/idempotency/consistency;
13. security и Сценарии отказов;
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

## Межсервисные указатели

- [Correct synchronous communication graph](../architecture/service-communication.md)
- [Kafka/event architecture](../architecture/kafka-event-architecture.md)
- [Сводная схема БД](../reference/database-schema-index.md)
- [Индекс методов сервисов](../reference/service-method-index.md)
- [Каталог событий](../reference/event-catalog.md)
- [Владение данными](../reference/data-ownership.md)
- [Diagram sources](../diagrams/README.md)
## Единый формат страниц сервисов

Все 15 service pages имеют одинаковые 20 разделов: назначение; boundaries; внутреннее устройство; domain entities; DB; state machines; полная бизнес-логика всех operations; authorization; transactions; concurrency; idempotency; Kafka; workers; dependencies; failures; invariants; special cases; sequence diagrams; ERD; implementation limitations.

Диаграммы хранятся отдельными `.eraserdiagram`, а не fenced-code в Markdown.

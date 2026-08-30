# Доменные сервисы — подробная документация для разработчиков

Каждая сервис страница теперь является не кратким сводка, а подробным developer/design справочник.

Обычно внутри страницы есть:

1. доменный контекст и ответственность;
2. фактическое Структура исходного кода;
3. внутренние слои;
4. доменные модели/enums/машины состояний;
5. **ERD в Eraser диаграмма-as-код**;
6. **каждая DB таблица и каждое поле с объяснением назначения**;
7. индексы/ограничения и зачем они нужны;
8. основные Методы сервиса и побочные эффекты;
9. последовательность/процесс диаграммы ключевых процессы;
10. synchronous зависимости;
11. Производитель событий Kafka/потребитель/outbox/входящие события;
12. concurrency/idempotency/consistency;
13. безопасность и Сценарии отказов;
14. ссылки на отдельные `.eraserdiagram` sources.

| сервис | подробный documentation |
|---|---|
| Auth | [Auth Service](auth.md) |
| Profile | [Profile Service](profile.md) |
| Department | [Department Service](department.md) |
| Brigade | [Brigade Service](brigade.md) |
| Ticket | [Ticket Service](ticket.md) |
| Dispatch | [Dispatch Service](dispatch.md) |
| Location | [Location Service](location.md) |
| Routing | [Routing Service](routing.md) |
| файл | [File Service](file.md) |
| SLA | [SLA Service](sla.md) |
| Notification | [Notification Service](notification.md) |
| аудит | [Audit Service](audit.md) |
| аналитика | [Analytics Service](analytics.md) |
| Report | [Report Service](report.md) |
| Asset | [Asset Service](asset.md) |

## Межсервисные указатели

- [Correct synchronous communication graph](../architecture/service-communication.md)
- [Kafka/событие архитектура](../architecture/kafka-event-architecture.md)
- [Сводная схема БД](../reference/database-schema-index.md)
- [Индекс методов сервисов](../reference/service-method-index.md)
- [Каталог событий](../reference/event-catalog.md)
- [Владение данными](../reference/data-ownership.md)
- [диаграмма sources](../diagrams/README.md)
## Единый формат страниц сервисов

Все 15 сервис страницы имеют одинаковые 20 разделов: назначение; boundaries; внутреннее устройство; домен entities; DB; машины состояний; полная бизнес-логика всех операции; авторизация; транзакции; concurrency; idempotency; Kafka; фоновые обработчики; зависимости; сбои; invariants; special cases; последовательность диаграммы; ERD; реализация ограничения.

Диаграммы хранятся отдельными `.eraserdiagram`, а не блок кода в Markdown.

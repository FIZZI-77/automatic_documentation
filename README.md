# Automatic System — архитектурная документация

Полная техническая и архитектурная документация платформы **Automatic System**, подготовленная для **GitHub + Eraser Git Sync**.

**Источник истины:** ветка `test`, коммит `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`.

## Карта документации

### Архитектура

- [Обзор системы](architecture/system-overview.md)
- [Входящий трафик и API Gateway](architecture/ingress-api-gateway.md)
- [Взаимодействие сервисов](architecture/service-communication.md)
- [Kafka и событийная архитектура](architecture/kafka-event-architecture.md)
- [Продакшен-архитектура Kubernetes](architecture/kubernetes-production.md)
- [Архитектура безопасности](architecture/security.md)
- [Отказоустойчивость и высокая доступность](architecture/reliability-ha.md)
- [Ограничения архитектуры и направления развития](architecture/caveats-roadmap.md)
- [Рекомендуемые диаграммы Eraser](architecture/diagrams.md)

### Доменные сервисы

- [Индекс сервисов](services/README.md)
- [Auth](services/auth.md)
- [Profile](services/profile.md)
- [Department](services/department.md)
- [Brigade](services/brigade.md)
- [Ticket](services/ticket.md)
- [Dispatch](services/dispatch.md)
- [Location](services/location.md)
- [Routing](services/routing.md)
- [File](services/file.md)
- [SLA](services/sla.md)
- [Notification](services/notification.md)
- [Audit](services/audit.md)
- [Analytics](services/analytics.md)
- [Report](services/report.md)
- [Asset](services/asset.md)

### Платформа данных

- [Обзор платформы данных](data-platform/README.md)
- [PostgreSQL Platform и PgBouncer](data-platform/postgresql-platform.md)
- [Кластер Ticket на Citus](data-platform/ticket-citus.md)
- [Архитектура Redis](data-platform/redis.md)
- [MinIO и объектное хранилище](data-platform/minio.md)
- [Резервное копирование и восстановление](data-platform/backup-recovery.md)

### Наблюдаемость

- [Стек наблюдаемости](observability/README.md)
- [Централизованные логи / ELK](observability/logging.md)
- [Ограничения наблюдаемости в продакшене](observability/production-caveats.md)

### Эксплуатация

- [CI/CD](operations/cicd.md)
- [Согласованность данных и обработка отказов](operations/consistency-failure-handling.md)
- [Усиление продакшен-конфигурации](operations/production-hardening.md)
- [Рекомендуемые SLO](operations/slos.md)
- [Сопровождение документации](operations/documentation-maintenance.md)

### Справочник

- [Сводная схема БД](reference/database-schema-index.md)
- [Индекс методов сервисов](reference/service-method-index.md)
- [Каталог событий](reference/event-catalog.md)
- [Владение данными](reference/data-ownership.md)
- [Индекс бизнес-логики сервисов](reference/business-logic-index.md)
- [HTTP API](reference/http-api.md)
- [Карта портов](reference/ports.md)
- [Карта исходников репозитория](reference/source-map.md)
- [Исходники диаграмм Eraser](diagrams/README.md)

## Как использовать с Eraser

1. Поместите эту директорию `docs/` в репозиторий и закоммитьте изменения.
2. Подключите репозиторий к Eraser через Git Sync.
3. Выполните Pull в Eraser.
4. Используйте Markdown как основной технический справочник.
5. Открывайте `.eraserdiagram` из `diagrams/` для редактирования схем.
6. При необходимости встраивайте отрисованные диаграммы в Eraser Document как Figure.

## Правило актуальности документации

Если документация расходится с реализацией, приоритет имеют:

```text
текущий runtime-код
+ актуальные Kubernetes-манифесты
+ текущие SQL-миграции
+ фактическое подключение gRPC/Kafka-зависимостей
```

После изменения реализации необходимо обновить соответствующую страницу сервиса и связанные диаграммы.

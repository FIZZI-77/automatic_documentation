# Automatic System — архитектурная документация

Полная архитектурная документация платформы **Automatic System**, подготовленная для **GitHub + Eraser Git Sync**.

**Источник истины:** branch `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`.

## Карта документации

### Архитектура

- [Обзор системы](architecture/system-overview.md)
- [Входящий трафик и API Gateway](architecture/ingress-api-gateway.md)
- [Взаимодействие сервисов](architecture/service-communication.md)
- [Kafka и событийная архитектура](architecture/kafka-event-architecture.md)
- [Production-архитектура Kubernetes](architecture/kubernetes-production.md)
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

- [Платформа данных Index](data-platform/README.md)
- [PostgreSQL Platform и PgBouncer](data-platform/postgresql-platform.md)
- [Ticket Citus Cluster](data-platform/ticket-citus.md)
- [Архитектура Redis](data-platform/redis.md)
- [MinIO и объектное хранилище](data-platform/minio.md)
- [Резервное копирование и восстановление](data-platform/backup-recovery.md)

### Observability

- [Стек наблюдаемости](observability/README.md)
- [Централизованные логи / ELK](observability/logging.md)
- [Ограничения наблюдаемости в production](observability/production-caveats.md)

### Эксплуатация

- [CI/CD](operations/cicd.md)
- [Согласованность данных и обработка отказов](operations/consistency-failure-handling.md)
- [Production Hardening](operations/production-hardening.md)
- [Suggested SLOs](operations/slos.md)
- [Documentation Обслуживание](operations/documentation-maintenance.md)

### Справочник

- [Сводная схема БД](reference/database-schema-index.md)
- [Индекс методов сервисов](reference/service-method-index.md)
- [Каталог событий](reference/event-catalog.md)
- [Владение данными](reference/data-ownership.md)
- [Eraser Diagram Sources](diagrams/README.md)

- [HTTP API](reference/http-api.md)
- [Карта портов](reference/ports.md)
- [Карта исходников репозитория](reference/source-map.md)

## Как использовать с Eraser

1. Commit this `docs/` directory into the repository.
2. Connect the repository to Eraser through Git Sync.
3. Pull Markdown documents into the Eraser workspace.
4. Keep the main Kubernetes architecture diagram on `architecture/system-overview.md` or as a linked Eraser diagram.
5. Keep detailed sequence/event/data diagrams on `architecture/diagrams.md`.

## Правило актуальности документации

When code and old prose disagree, prefer:

```text
current runtime code
+ current Kubernetes manifests
```

Then update the documentation and architecture diagrams accordingly.

## Бизнес-логика

- [Индекс бизнес-логики сервисов](reference/business-logic-index.md)

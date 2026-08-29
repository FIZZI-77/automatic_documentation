# Индекс бизнес-логики сервисов

Этот раздел служит навигацией по прикладным правилам системы. На каждой странице сервиса есть раздел **«Полная бизнес-логика и инварианты»**, составленный по текущему `src/core/service`, транзакционным repository-методам, Kafka consumers, background workers и тестам ветки `test`.

| Сервис | Основные бизнес-процессы | Критические инварианты |
|---|---|---|
| [Auth](../services/auth.md) | Register, Login, Refresh, Logout, verification, password reset | hash-only tokens, session binding, refresh rotation, compensation |
| [Profile](../services/profile.md) | UserProfile, WorkProfile, certifications, effective skills | организационная область, статус смены, производные skills |
| [Department](../services/department.md) | lifecycle подразделений | привилегированные мутации, логические ссылки |
| [Brigade](../services/brigade.md) | состав, readiness, skills, расписание, зоны | одна активная membership, readiness перед AVAILABLE, Department consistency |
| [Ticket](../services/ticket.md) | lifecycle заявки, assignment, cancel/complete, work reports | owner/brigade access, status history, идемпотентные transitions |
| [Dispatch](../services/dispatch.md) | Preview → Reserve → Confirm, AutoDispatch | optimistic version, reservation uniqueness, compensation |
| [Location](../services/location.md) | телеметрия, current state, history, lost signal | dedup, sequence monotonicity, fresh-only Dispatch data |
| [Routing](../services/routing.md) | matrix/ranking, route lifecycle, recalculation | reachable-first ranking, one open route, строгие status transitions |
| [File](../services/file.md) | presigned upload, confirm, link, download/delete | проверка metadata, ownership, S3/DB consistency |
| [SLA](../services/sla.md) | rule matching, deadlines, warning/breach | inbox dedup, first-response latch, одно предупреждение каждого типа |
| [Notification](../services/notification.md) | event → recipients → deliveries → provider | durable DB, live best-effort, SKIP LOCKED, максимум 8 попыток |
| [Audit](../services/audit.md) | immutable event archive | отсутствие sync coupling, запрет update/delete |
| [Analytics](../services/analytics.md) | Kafka → ClickHouse → агрегаты | производная read model, eventual consistency |
| [Report](../services/report.md) | async job → claim → generate → upload | owner access, один worker на job, COMPLETED требует file |
| [Asset](../services/asset.md) | incidents, repairs, inspections, maintenance, risk | explainable derived risk, эксплуатационный факт сохраняется отдельно |

## Общие правила бизнес-логики

1. **Владение данными.** Каждый сервис изменяет только собственную базу данных.
2. **Межсервисные UUID — логические ссылки.** Они не превращаются в FK на таблицу другой базы.
3. **Критическая проверка выполняется у владельца данных.** Проекции ускоряют чтение, но не подменяют authoritative check там, где текущий код выполняет синхронную проверку.
4. **Transactional Outbox.** Domain state и намерение опубликовать событие фиксируются одной локальной транзакцией.
5. **Inbox / dedup.** Kafka consumer переносит повторную доставку одного события.
6. **Идемпотентность write-запросов.** Повтор после сетевого timeout не должен создавать вторую бизнес-операцию.
7. **Компенсации вместо distributed transaction.** Частичные внешние эффекты явно компенсируются или сверяются.
8. **История состояний.** Значимые transitions сохраняются отдельно от текущего snapshot.
9. **Конкурентная обработка фоновых задач.** Где это нужно, используется `FOR UPDATE SKIP LOCKED` или optimistic version.
10. **Read models не являются источником истины для write.** Analytics, Audit и Kafka projections не должны принимать authoritative бизнес-решение за domain service.

# Audit Service — подробная документация

> **Источник истины:** `automatic_system`, ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница построена по текущим models, service/repository, handlers, workers/consumers и migrations.

## 1. Назначение сервиса

Audit Service — независимый append-only модель для чтения. Он не принимает бизнес-решения и не находится в critical путь записи других services.

Architecture:

```text
Domain services
    |
    v
Kafka
    |
    v
Audit consumer
    |
    v
Immutable PostgreSQL audit_entries
```

Преимущество такого подхода: сбой Audit не должен останавливать Ticket/Brigade/Auth transaction. Audit догоняет stream после восстановления.

## 2. Границы ответственности

**Владеет:** immutable audit projection.

**Не владеет:** исходным business state и не участвует в synchronous commit path.

## 3. Внутреннее устройство

Основные файлы, определяющие реализацию этого доменного контекста:

```text
Audit_Service/
├── models/                 доменные структуры, enum и входные/выходные DTO
├── src/core/service/       бизнес- и прикладная логика
├── src/core/repository/    запросы к хранилищу и транзакционные операции
├── src/core/handler/       преобразование gRPC-транспорта (если выделен отдельной папкой)
├── src/cmd/server/         инициализация, зависимости, фоновые обработчики/потребители
└── scheme/                 SQL/ClickHouse migrations
```

Если старый README расходится с реализацией, приоритет имеют `models`, `src/core/service`, фактическое подключение зависимостей при запуске в `src/cmd/server` и `scheme`.

```text
Handler / transport adapter
        ↓
Service / business rules
        ↓
Repository / ports
        ↓
DB / external systems
```

Handler отвечает за транспортные данные и actor metadata, Service — за бизнес-правила и orchestration, Repository — за атомарные операции хранилища.

## 4. Доменные сущности

Доменные структуры и DTO определены в `models/`; persistence-представление подробно разобрано в разделе 5.

## 5. База данных

[Диаграмма вынесена в отдельный `.eraserdiagram`; см. разделы 18–19.]


### `audit_entries`

Append-only security/operational audit модель для чтения built from domain events.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, gen_random_uuid() | Internal audit row ID. |
| `event_id` | `TEXT` | NOT NULL | Source event identity. |
| `topic` | `TEXT` | NOT NULL | Kafka topic source. |
| `action` | `TEXT` | NOT NULL | Normalized action/event semantic. |
| `actor_id` | `UUID` | NULL | User/actor who caused original action if known. |
| `entity_type` | `TEXT` | NULL | Type of affected domain entity. |
| `entity_id` | `TEXT` | NULL | Entity ID kept as text to support heterogeneous identifiers. |
| `request_id` | `TEXT` | NULL | Edge request correlation. |
| `trace_id` | `TEXT` | NULL | OpenTelemetry trace correlation. |
| `data` | `JSONB` | NOT NULL | Sanitized event payload / audit details. |
| `occurred_at` | `TIMESTAMPTZ` | NOT NULL | When source action occurred. |
| `recorded_at` | `TIMESTAMPTZ` | default now() | When Audit persisted it. |

**Индексы и типовые запросы**

- UNIQUE `(topic,event_id)` — Kafka replay/duplicate safety.
- `recorded_at DESC` — chronological administration.
- `(actor_id,recorded_at DESC)` partial — actions user-а.
- `(entity_type,entity_id,recorded_at DESC)` — entity audit timeline.
- `(action,recorded_at DESC)` — action filtering.
- `request_id`, `trace_id` partial indexes — incident correlation.

**Замечания**

DB trigger `audit_entries_no_update` raises an exception on UPDATE or DELETE. Это database-level append-only guarantee, а не только соглашение application code.

### Почему модель сделана именно так

Денормализованная append-only fact table удобна для поиска и доказуемой неизменяемости.

Логические UUID другого сервиса не превращаются в cross-service FK: такая целостность проверяется доменным вызовом, событием или reconciliation.

## 6. Машины состояний

Append-only: после INSERT запись не имеет mutable lifecycle; UPDATE/DELETE запрещены DB trigger.

### Связанные flow-схемы

- [`audit-business-logic.eraserdiagram`](../diagrams/audit-business-logic.eraserdiagram)

## 7. Полная бизнес-логика

### 7.1. Все операции текущего Service layer

| Операция | Назначение | Проверки | Изменения / эффекты |
|---|---|---|---|
| `Consume` | Применение event | identity/type/payload | projection/inbox/read model |
| `Get` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `List` | Чтение/выборка | ID/filter + access область доступа | только чтение |

Audit Service — независимый неизменяемый журнал доменных событий. Он не находится в критическом write-path исходных сервисов.

### Приём

`Consume` передаёт event writer-порту `Store`. Repository нормализует и сохраняет audit entry с идентичностью event для дедупликации.

### Почему асинхронно

Если Ticket/Auth/Brigade должны были бы синхронно ждать Audit перед commit, outage Audit остановил бы основную бизнес-операцию. Kafka разрывает availability coupling: domain commit завершается локально, Audit догоняет поток событий позже.

### Неизменяемость

Application API предоставляет `Get/List`, а PostgreSQL migration дополнительно запрещает UPDATE/DELETE audit entries trigger-ом. Даже ошибка в service layer не должна сделать историю редактируемой.

[Диаграмма вынесена в отдельный `.eraserdiagram`; см. разделы 18–19.]

### Query model

`Get` возвращает конкретную запись. `List` поддерживает фильтры/pagination для расследования. Audit не является authoritative snapshot текущего Ticket/Brigade — он хранит хронологию фактов.

### Ключевые инварианты

- Audit outage не откатывает source transaction;
- duplicate event не создаёт вторую запись;
- audit entries не изменяются и не удаляются обычным application path;
- read methods не имеют побочные эффекты;
- чувствительные payload поля должны проходить sanitization.

## 8. Авторизация

Get/List — admin или dispatcher. Consume — внутренний Kafka consumer.

Gateway-auth не заменяет доменные проверки: владелецship, Department/Brigade область доступа и текущее состояние проверяются там, где сервис владеет моделью.

## 9. Транзакционные границы

Одна audit row сохраняется локально после того, как source transaction уже завершилась.

ACID заканчивается на локальном хранилище сервиса. gRPC/Kafka/S3/SMTP вызовы не являются частью PostgreSQL transaction.

## 10. Конкурентный доступ

Stable event identity/dedup предотвращает duplicate append.

## 11. Идемпотентность

Event identity/dedup.

## 12. Kafka

**Получает:** domain topics.

Бизнес-события не публикует.

## 13. Фоновые обработчики

Kafka consumers.

## 14. Внешние зависимости

PostgreSQL; Kafka.

## 15. Работа при отказах

- Audit PostgreSQL down → Потребитель Kafka stops/doesn't advance; source services continue.
- дублирующееся событие → unique constraint no-op.
- Bad payload → sanitizer/parser должен controlled-error, не писать secrets/raw invalid content.
- Kafka retention меньше downtime Audit → возможна потеря audit events; retention должна соответствовать recovery objective.
- Superuser DB access всё ещё способен обойти обычный application control; для compliance нужен platform-level governance.

## 16. Инварианты

- append-only;
- source transaction не зависит от Audit;
- duplicate не создаёт второй логический факт.

## 17. Особые случаи

Audit — расследовательная проекция, а не восстановительный source of truth.

## 18. Sequence diagrams

Eraser DSL не встраивается в Markdown fenced-code, потому что Git Sync показывает такой блок как обычный код. Используются отдельные `.eraserdiagram`:

- [`audit-business-logic.eraserdiagram`](../diagrams/audit-business-logic.eraserdiagram)
- [`audit-sequence.eraserdiagram`](../diagrams/audit-sequence.eraserdiagram)

## 19. ERD

- [`audit-erd.eraserdiagram`](../diagrams/audit-erd.eraserdiagram) — редактируемая ERD.

Полный список таблиц, полей, ограничений и индексов остаётся в разделе 5.

## 20. Известные ограничения реализации

- Полнота зависит от того, какие events публикуются и Kafka retention.
- Payload sanitization нужно сопровождать при эволюции contracts.

---

[К индексу сервисов](README.md) · [Индекс бизнес-логики](../reference/business-logic-index.md) · [Владение данными](../reference/data-владелецship.md)

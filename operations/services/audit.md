# Audit Service — Подробное устройство

> **Источник истины:** `test` @ `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница сверена с текущими моделями, сервисной логикой, репозиториями данных, миграциями и фактической конфигурацией зависимостей при запуске.


## Структура исходного кода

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

## 1. Назначение и зона ответственности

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

## 2. Цель безопасности

Audit должен отвечать на вопросы:
- кто выполнил действие;
- над какой entity;
- когда действие произошло;
- из какого request/trace;
- какой event был источником;
- какие безопасные details были переданы.

При этом audit log сам не должен становиться хранилищем secrets.

## 3. Модель данных

```entity-relationship-diagram
notation crows-feet
typeface clean
audit_entries [icon: shield-check, color: blue] {
  id uuid pk
  event_id text
  topic text
  action text
  actor_id uuid
  entity_type text
  entity_id text
  request_id text
  trace_id text
  data jsonb
  occurred_at timestamptz
  recorded_at timestamptz
}
```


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


## 4. Методы сервиса

| Метод | Назначение |
| --- | --- |
| `Consume` | Нормализует событие Kafka, sanitizes payload и append-ит audit row. |
| `Get` | Получает audit entry по internal ID. |
| `List` | Фильтры actor/action/entity/request/trace/topic/time с pagination. |


## 5. Приём событий

```sequence-diagram
typeface clean
autoNumber on
Kafka [icon: kafka] --> Audit [icon: shield-check]: domain event
Audit > Audit: normalize/sanitize event
Audit > PostgreSQL [icon: postgresql]: INSERT audit_entries
alt [label: first topic+event_id] {
  PostgreSQL > Audit: inserted
}
else [label: duplicate] {
  PostgreSQL > Audit: unique violation -> idempotent no-op
}
Admin [icon: user] > Gateway [icon: gateway]: audit query
Gateway > Audit: List(filter)
Audit > PostgreSQL: indexed query
Audit > Gateway: entries
```


потребитель independently commits own Kafka offsets/group progress. Replaying stream не создаёт duplicate rows из-за `(topic,event_id)`.

## 6. Неизменяемость

Migration создаёт trigger:

```text
BEFORE UPDATE OR DELETE
    -> raise "audit entries are immutable"
```

Это важнее, чем запрет методов Update/Delete в Go:
- ошибочный repository code также не изменит rows;
- администратор application-level API не может переписать history;
- audit semantics закреплены в Хранилище.

Для настоящего compliance-grade immutable logging дополнительно нужны:
- DB role separation;
- backup/WORM policy;
- защита от superuser tampering;
- retention policy.

## 7. Очистка и нормализация данных

Repository содержит отдельный `sanitizer.go`. Audit ingestion должен удалять/маскировать:
- password;
- access/refresh tokens;
- authorization headers;
- private keys;
- sensitive personal payload where unnecessary.

Принцип: audit фиксирует **действие**, а не копирует целиком секретный request.

## 8. Модель запросов

`Filter` поддерживает:
- `ActorID`;
- `Action`;
- `EntityType/EntityID`;
- `RequestID`;
- `TraceID`;
- `Topic`;
- time range;
- limit/offset.

Это позволяет перейти от user report/request ID к distributed trace и обратно к domain event.

## 9. Семантика времени

`occurred_at` и `recorded_at` специально различаются.

```text
occurred_at = source event time
recorded_at = audit ingestion time
```

Разница между ними показывает потребитель lag/outage/replay.

## Полная бизнес-логика и инварианты

Audit Service — независимый неизменяемый журнал доменных событий. Он не находится в критическом write-path исходных сервисов.

### Приём

`Consume` передаёт event writer-порту `Store`. Repository нормализует и сохраняет audit entry с идентичностью event для дедупликации.

### Почему асинхронно

Если Ticket/Auth/Brigade должны были бы синхронно ждать Audit перед commit, outage Audit остановил бы основную бизнес-операцию. Kafka разрывает availability coupling: domain commit завершается локально, Audit догоняет поток событий позже.

### Неизменяемость

Application API предоставляет `Get/List`, а PostgreSQL migration дополнительно запрещает UPDATE/DELETE audit entries trigger-ом. Даже ошибка в service layer не должна сделать историю редактируемой.

```sequence-diagram
typeface clean
Domain [icon: server] > Kafka [icon: kafka]: domain event
Kafka > Audit [icon: shield]: consume
Audit > PostgreSQL [icon: postgresql]: INSERT immutable entry
Admin [icon: user-check] > Audit: Get/List
Audit > PostgreSQL: SELECT only
```

### Query model

`Get` возвращает конкретную запись. `List` поддерживает фильтры/pagination для расследования. Audit не является authoritative snapshot текущего Ticket/Brigade — он хранит хронологию фактов.

### Ключевые инварианты

- Audit outage не откатывает source transaction;
- duplicate event не создаёт вторую запись;
- audit entries не изменяются и не удаляются обычным application path;
- read methods не имеют side effects;
- чувствительные payload поля должны проходить sanitization.

## 10. Сценарии отказов

- Audit PostgreSQL down → Потребитель Kafka stops/doesn't advance; source services continue.
- дублирующееся событие → unique constraint no-op.
- Bad payload → sanitizer/parser должен controlled-error, не писать secrets/raw invalid content.
- Kafka retention меньше downtime Audit → возможна потеря audit events; retention должна соответствовать recovery objective.
- Superuser DB access всё ещё способен обойти обычный application control; для compliance нужен platform-level governance.

## 11. Related

- [Kafka architecture](../architecture/kafka-event-architecture.md)
- [Observability](../observability/README.md)
- [Архитектура безопасности](../architecture/security.md)


---

## Исходники диаграмм

Эти же диаграммы сохранены отдельно в `.eraserdiagram`, чтобы их можно было редактировать как diagram-as-code:

- [`audit-erd.eraserdiagram`](../diagrams/audit-erd.eraserdiagram)
- [`audit-sequence.eraserdiagram`](../diagrams/audit-sequence.eraserdiagram)

## Дополнительная схема бизнес-логики

- [`audit-business-logic.eraserdiagram`](../diagrams/audit-business-logic.eraserdiagram) — основная схема бизнес-процесса.

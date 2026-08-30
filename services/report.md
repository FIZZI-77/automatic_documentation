# Report Service — подробная документация

> **Источник истины:** `automatic_system`, ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница построена по текущим models, service/repository, handlers, workers/consumers и migrations.

## 1. Назначение сервиса

Report Service — asynchronous document-generation доменный контекст.

Он не должен сам делать тяжёлые joins по operational PostgreSQL. Источник analytical datasets:

```text
Analytics Service
```

Хранение generated binary:

```text
File Service -> MinIO/S3
```

Report хранит только job state и logical `file_id`.

## 2. Границы ответственности

**Владеет:** report jobs, filters, requester/roles snapshot, status/error, file_id.

**Не владеет:** analytics dataset и binary artifact.

## 3. Внутреннее устройство

Основные файлы, определяющие реализацию этого доменного контекста:

```text
Report_Service/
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


### `reports`

Очередь и durable state generic analytical report jobs.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, gen_random_uuid() | Первичный ключ сущности. |
| `requested_by` | `UUID` | NOT NULL | User, инициировавший report. |
| `actor_roles` | `TEXT[]` | default `{}` | Snapshot roles для authorization/filter semantics фоновый обработчик-а. |
| `name` | `VARCHAR(160)` | NOT NULL | Название output document. |
| `type` | `VARCHAR(32)` | CHECK | `TICKET_OVERVIEW\|SLA_SUMMARY\|TICKET_BREAKDOWN\|DAILY_TICKETS`. |
| `format` | `VARCHAR(8)` | CHECK | `PDF\|XLSX\|CSV`. |
| `status` | `VARCHAR(16)` | default PENDING, CHECK | `PENDING\|PROCESSING\|COMPLETED\|FAILED\|CANCELED`. |
| `filter` | `JSONB` | default `{}` | Serialized analytics filter snapshot. |
| `file_id` | `UUID` | NULL | Logical File Service ID generated artifact. |
| `error` | `TEXT` | NULL | Последняя generation error. |
| `attempts` | `INTEGER` | default 0 | повторная попытка count. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |
| `completed_at` | `TIMESTAMPTZ` | NULL | Когда artifact готов. |

**Индексы и типовые запросы**

- `(requested_by,created_at DESC)` — user report история.
- Partial `reports_pending_idx(created_at) WHERE status=PENDING` — фоновый обработчик queue.

### `outbox_events`

Report completion/жизненный цикл events для Kafka.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `aggregate_id` | `UUID` | NOT NULL | Report ID. |
| `event_type` | `TEXT` | NOT NULL | Тип доменного/интеграционного события. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять контракт события без жёсткой табличной схемы. |
| `status` | `TEXT` | default PENDING | Текущее состояние сущности/процесса; допустимые значения ограничиваются доменной машиной состояний. |
| `attempts` | `INTEGER` | default 0 | Количество попыток обработки/доставки; используется повторных попыток с задержкой логикой. |
| `next_attempt_at` | `TIMESTAMPTZ` | default now() | Не раньше какого момента фоновый обработчик может повторить обработку. |
| `locked_at` | `TIMESTAMPTZ` | NULL | Время захвата записи фоновый обработчик-ом; помогает координировать конкурентных потребители/фоновые обработчики. |
| `sent_at` | `TIMESTAMPTZ` | NULL | Время успешной публикации/доставки. |
| `last_error` | `TEXT` | NULL | Последняя техническая ошибка; нужна для диагностики и политики повторных попыток. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |

**Индексы и типовые запросы**

- Partial pending index `(next_attempt_at,created_at) WHERE status IN(PENDING,FAILED)`.

### Почему модель сделана именно так

Queue state хранится в PostgreSQL, а большие bytes — File/MinIO; это позволяет retries и горизонтальные workers.

Логические UUID другого сервиса не превращаются в cross-service FK: такая целостность проверяется доменным вызовом, событием или reconciliation.

## 6. Машины состояний

`PENDING -> PROCESSING -> COMPLETED|FAILED`; `PENDING -> CANCELED`; `FAILED -> Retry -> PENDING`.

### Связанные flow-схемы

- [`report-business-logic.eraserdiagram`](../diagrams/report-business-logic.eraserdiagram)

## 7. Полная бизнес-логика

### 7.1. Все операции текущего Service layer

| Операция | Назначение | Проверки | Изменения / эффекты |
|---|---|---|---|
| `Create` | Создание сущности/факта | validation, auth, uniqueness/текущее состояние | локальная запись; история/outbox/derived effects где предусмотрено |
| `Get` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `List` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `Cancel` | Доменный transition | текущее состояние + auth | status/история/outbox/побочные эффекты |
| `Retry` | Доменный transition | текущее состояние + auth | status/история/outbox/побочные эффекты |
| `Download` | Выдать доступ к файлу | владелецship/status | presigned URL |
| `ProcessNext` | Фоновая обработка | claim/due/текущее состояние | transition/event/retry |

Report Service реализует асинхронную очередь тяжёлых PDF/XLSX/CSV задач. HTTP/gRPC create не ждёт ClickHouse, renderer и MinIO.

### Создание job

`Create` валидирует input и создаёт `PENDING` report. Сохраняются requester, actor roles snapshot, filters, type/format. Snapshot ролей нужен, потому что background worker выполняется позже без исходного request context.

### Доступ

`Get`: владелец (`RequestedBy`) либо привилегированный.

`List`: привилегированный видит общий набор; обычный actor автоматически ограничивается своими jobs.

`Cancel/Retry` сначала вызывают `Get`, поэтому владелецship нельзя обойти прямым operation ID. Невозможный repository transition преобразуется в `ErrInvalidState`.

### `Download`

- доступ проверен;
- report должен быть `COMPLETED`;
- `file_id` обязателен;
- File Service выдаёт presigned URL.

### Worker — `ProcessNext`

1. `repo.Claim` выбирает один job.
2. Пустая queue (`pgx.ErrNoRows`) → `processed=false`, не ошибка.
3. Claim переводит job в `PROCESSING`, используя `FOR UPDATE SKIP LOCKED`.
4. Analytics формирует dataset.
5. Generator создаёт artifact.
6. File integration загружает artifact и возвращает `file_id`.
7. `repo.Complete` → `COMPLETED`.
8. Любая ошибка → `repo.Fail(reason)`.

[Диаграмма вынесена в отдельный `.eraserdiagram`; см. разделы 18–19.]

### Параллельные workers

`SKIP LOCKED` не даёт двум replicas забрать один job. Horizontal scaling безопасен при условии, что recovery для зависшего PROCESSING состояния настроен repository/операционно.

### Retry

Retry возвращает существующий failed job в очередь, не создавая новый logical report ID. Это сохраняет историю одной задачи.

### Транзакционные границы

PostgreSQL, Analytics и File/MinIO не образуют общую transaction. Возможны partial failures:
- dataset/render failure → FAILED;
- upload failure → FAILED;
- upload успешен, а DB Complete упал → потенциальный orphan object; требуется reconciliation/cleanup;
- Kafka result publication защищается outbox.

### Ключевые инварианты

- Create не блокируется генерацией;
- только владелец/привилегированный управляет job;
- Download только `COMPLETED + file_id`;
- один job одновременно обрабатывает один worker;
- failure сохраняется в состоянии job;
- bytes живут в File/MinIO, а не в Report DB;
- Ticket получает completion integration через event, не cross-DB write.

## 8. Авторизация

Owner работает со своим report; admin/dispatcher привилегированный. ProcessNext — internal.

Gateway-auth не заменяет доменные проверки: владелецship, Department/Brigade область доступа и текущее состояние проверяются там, где сервис владеет моделью.

## 9. Транзакционные границы

Claim/Complete/Fail локальны. Analytics query, generation, File upload вне Report transaction.

ACID заканчивается на локальном хранилище сервиса. gRPC/Kafka/S3/SMTP вызовы не являются частью PostgreSQL transaction.

## 10. Конкурентный доступ

`FOR UPDATE SKIP LOCKED` выдаёт job одному worker; repository state guards Cancel/Retry.

## 11. Идемпотентность

Stable report ID/state; Retry переиспользует job, не создаёт новый.

## 12. Kafka

**Публикует:** `reports.events.v1` через outbox.

**Получает:** Ticket/completion events согласно текущий wiring.

## 13. Фоновые обработчики

ProcessNext worker + outbox relay + completion/Ticket consumer.

## 14. Внешние зависимости

PostgreSQL; Analytics; File/MinIO; generator; Kafka.

## 15. Работа при отказах

**Analytics unavailable**  
Job → FAILED/повторная попытка; core platform продолжает работать.

**Generation error**  
No File upload; сохраняется error.

**File upload failed**  
Report не становится COMPLETED; повторная попытка должен избегать orphan duplicate objects либо использовать deterministic/idempotent upload semantics.

**фоновый обработчик dies after claim**  
Claim repository должен возвращать stale PROCESSING rows в политики повторных попыток/recovery state.

**Kafka недоступна after completion**  
Report state commits, outbox delivers completion event later.

## 16. Инварианты

- один job -> один worker;
- Download только COMPLETED+file_id;
- владелец/привилегированный access;
- artifact хранит File Service.

## 17. Особые случаи

Actor roles snapshot-ятся в job. Retry сохраняет report ID. File upload после generation — отдельный побочный эффект.

## 18. Sequence diagrams

Eraser DSL не встраивается в Markdown fenced-code, потому что Git Sync показывает такой блок как обычный код. Используются отдельные `.eraserdiagram`:

- [`report-business-logic.eraserdiagram`](../diagrams/report-business-logic.eraserdiagram)
- [`report-sequence-2.eraserdiagram`](../diagrams/report-sequence-2.eraserdiagram)
- [`report-sequence.eraserdiagram`](../diagrams/report-sequence.eraserdiagram)

## 19. ERD

- [`report-erd.eraserdiagram`](../diagrams/report-erd.eraserdiagram) — редактируемая ERD.

Полный список таблиц, полей, ограничений и индексов остаётся в разделе 5.

## 20. Известные ограничения реализации

- Analytics eventual freshness.
- File upload + Complete не атомарны, возможен orphan.
- PROCESSING recovery policy нужно operationally тестировать.

---

[К индексу сервисов](README.md) · [Индекс бизнес-логики](../reference/business-logic-index.md) · [Владение данными](../reference/data-владелецship.md)

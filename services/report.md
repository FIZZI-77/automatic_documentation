# Report Service — Подробное устройство

> **Источник истины:** `test` @ `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница сверена с текущими моделями, сервисной логикой, репозиториями данных, миграциями и фактической конфигурацией зависимостей при запуске.


## Структура исходного кода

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

## 1. Назначение и зона ответственности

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

## 2. Зачем нужны асинхронные задачи

PDF/XLSX generation может:
- читать большой dataset;
- занимать секунды/минуты;
- временно падать из-за Analytics/File;
- требовать повторная попытка.

Поэтому HTTP request не ждёт весь pipeline:

```text
Create -> PENDING -> worker -> COMPLETED/FAILED
```

Client polling/List/Get получает status.

## 3. Типы и форматы отчётов

Types:

```text
TICKET_OVERVIEW
SLA_SUMMARY
TICKET_BREAKDOWN
DAILY_TICKETS
```

Formats:

```text
PDF
XLSX
CSV
```

Filters snapshot:
- from/to;
- department;
- category;
- priority.

## 4. Модель данных

```entity-relationship-diagram
notation crows-feet
typeface clean
reports [icon: file-text, color: blue] {
  id uuid pk
  requested_by uuid
  actor_roles text_array
  name varchar
  type varchar
  format varchar
  status varchar
  filter jsonb
  file_id uuid
  error text
  attempts int
  created_at timestamptz
  updated_at timestamptz
  completed_at timestamptz
}
outbox_events [icon: send, color: green] {
  id uuid pk
  aggregate_id uuid
  event_type text
  payload jsonb
  status text
  attempts int
  next_attempt_at timestamptz
}
```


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

- `(requested_by,created_at DESC)` — user report history.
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


## 5. Методы сервиса

| Метод | Назначение | Side effects |
| --- | --- | --- |
| `Create` | Валидирует request и ставит generic report job в очередь. | INSERT `reports(PENDING)`. |
| `Get` | Получает report с owner/privileged access check. | Read PostgreSQL. |
| `List` | User-scoped или privileged report list. | Filter by requester/status. |
| `Cancel` | Отменяет допустимый pending job. | State transition CANCELED. |
| `Retry` | Возвращает failed job в retryable state. | State reset/attempt workflow. |
| `Download` | Проверяет COMPLETED/file_id и просит File Service presigned URL. | Report → File. |
| `ProcessNext` | фоновый обработчик: claim → Analytics → generate → File upload → complete. | SKIP LOCKED + cross-service workflow. |


## 6. Формирование обычного отчёта

```sequence-diagram
typeface clean
autoNumber on
Client [icon: user] > Gateway [icon: gateway]: POST /reports/create
Gateway > Report [icon: file-text]: Create(type,format,filter,actor)
Report > PostgreSQL [icon: postgresql]: INSERT report(PENDING)
Report > Gateway: report_id
Worker [icon: cpu] > PostgreSQL: Claim next PENDING FOR UPDATE SKIP LOCKED
Worker > Analytics [icon: bar-chart-3]: Build dataset
Analytics > Worker: rows
Worker > Generator [icon: file-cog]: Generate PDF/XLSX/CSV
Generator > Worker: artifact bytes
Worker > File [icon: file]: Upload generated artifact
File > MinIO [icon: minio]: object storage
File > Worker: file_id
Worker > PostgreSQL: status=COMPLETED, file_id
Worker > PostgreSQL: outbox event
Worker --> Kafka [icon: kafka]: reports.events.v1
```


фоновый обработчик `Claim` использует `FOR UPDATE SKIP LOCKED`. Несколько replicas могут одновременно обрабатывать queue без двойного claim одной job.

## 7. Снимок прав доступа

`actor_roles` сохраняются вместе с job.

Причина: фоновый обработчик выполняется позже, когда исходный HTTP request уже закончился. Чтобы dataset generation не потерял security context, job содержит snapshot authorization context.

Для высокорисковых environments можно дополнительно revalidate current permissions перед processing/download, потому что роли могли быть отозваны после Create.

## 8. Отделение файлового хранения

Generator возвращает `Artifact`:
- name;
- content type;
- bytes.

После этого File adapter загружает artifact через File Service/S3 flow. Report DB не хранит blob.

Это сохраняет:
- маленькую OLTP database;
- unified authorization/download;
- object-Хранилище жизненный цикл.

## 9. Снимок итогового отчёта

Помимо generic analytics reports, model содержит `CompletionReport`: immutable snapshot завершённого ticket.

```sequence-diagram
typeface clean
autoNumber on
Gateway > Report: Create completion report(snapshot)
Report > Report: use immutable ticket/brigade/member names from request
Report > Generator: render completion act
Report > File: store artifact
File > Report: file_id
Report --> Kafka [icon: kafka]: reports.events.v1 completion result
Kafka --> Ticket [icon: ticket]: completion result
Ticket > TicketDB [icon: postgresql]: set completion_file_id/status
```


Комментарии в коде специально говорят, что names разрешаются Gateway **до** передачи snapshot в Report. Это означает:
- Итоговый расчёт PDF воспроизводим;
- последующее изменение Profile/Brigade name не перепишет исторический акт;
- Report не должен синхронно собирать mutable доменные данные спустя время.

Это сильный design choice для документов юридического/операционного характера.

## 10. Kafka

Input:
```text
tickets.events.v1
```

Output:
```text
reports.events.v1
```

Ticket consumes reports events для completion workflow.

Generic report job и Ticket completion report — связанные, но разные Сценарии использования; event type должен позволять потребитель-у различать их.

## 11. Состояние задачи

```text
PENDING -> PROCESSING -> COMPLETED
                    \-> FAILED

PENDING -> CANCELED
FAILED  -> retry -> PENDING/PROCESSING
```

`error` хранит diagnostic reason, но API не должен раскрывать sensitive internal stack/SQL details end user-у.

## Полная бизнес-логика и инварианты

Report Service реализует асинхронную очередь тяжёлых PDF/XLSX/CSV задач. HTTP/gRPC create не ждёт ClickHouse, renderer и MinIO.

### Создание job

`Create` валидирует input и создаёт `PENDING` report. Сохраняются requester, actor roles snapshot, filters, type/format. Snapshot ролей нужен, потому что background worker выполняется позже без исходного request context.

### Доступ

`Get`: owner (`RequestedBy`) либо privileged.

`List`: privileged видит общий набор; обычный actor автоматически ограничивается своими jobs.

`Cancel/Retry` сначала вызывают `Get`, поэтому ownership нельзя обойти прямым operation ID. Невозможный repository transition преобразуется в `ErrInvalidState`.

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

```sequence-diagram
typeface clean
autoNumber on
Client [icon: user] > Report [icon: file-text]: Create
Report > PostgreSQL [icon: postgresql]: PENDING
Worker [icon: repeat] > PostgreSQL: Claim SKIP LOCKED
Worker > Analytics [icon: chart]: dataset
Analytics > Worker: rows/aggregates
Worker > Generator [icon: file]: PDF/XLSX/CSV
Worker > File [icon: hard-drive]: upload
File > Worker: file_id
Worker > PostgreSQL: COMPLETED(file_id)
```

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
- только owner/privileged управляет job;
- Download только `COMPLETED + file_id`;
- один job одновременно обрабатывает один worker;
- failure сохраняется в состоянии job;
- bytes живут в File/MinIO, а не в Report DB;
- Ticket получает completion integration через event, не cross-DB write.

## 12. Сценарии отказов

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

## 13. Связанные разделы

- [Analytics](analytics.md)
- [File](file.md)
- [Ticket](ticket.md)
- [MinIO](../data-platform/minio.md)
- [Kafka architecture](../architecture/kafka-event-architecture.md)


---

## Исходники диаграмм

Эти же диаграммы сохранены отдельно в `.eraserdiagram`, чтобы их можно было редактировать как diagram-as-code:

- [`report-erd.eraserdiagram`](../diagrams/report-erd.eraserdiagram)
- [`report-sequence-2.eraserdiagram`](../diagrams/report-sequence-2.eraserdiagram)
- [`report-sequence.eraserdiagram`](../diagrams/report-sequence.eraserdiagram)

## Дополнительная схема бизнес-логики

- [`report-business-logic.eraserdiagram`](../diagrams/report-business-logic.eraserdiagram) — основная схема бизнес-процесса.

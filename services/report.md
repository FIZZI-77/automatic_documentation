# Report Service — Detailed Design

> **Source of truth:** `test` @ `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница сверена с текущими models/service/repository/migrations и runtime wiring.


## Source layout

Основные source-of-truth файлы этого bounded context:

```text
Report_Service/
├── models/                 domain structures, enums, input/result DTO
├── src/core/service/       business/application logic
├── src/core/repository/    persistence queries and transactional operations
├── src/core/handler/       gRPC transport mapping (если выделен отдельной папкой)
├── src/cmd/server/         bootstrap, dependencies, workers/consumers
└── scheme/                 SQL/ClickHouse migrations
```

При расхождении старого README с реализацией приоритет имеют `models`, `src/core/service`, runtime wiring в `src/cmd/server` и `scheme`.

## 1. Responsibility

Report Service — asynchronous document-generation bounded context.

Он не должен сам делать тяжёлые joins по operational PostgreSQL. Источник analytical datasets:

```text
Analytics Service
```

Хранение generated binary:

```text
File Service -> MinIO/S3
```

Report хранит только job state и logical `file_id`.

## 2. Why asynchronous jobs

PDF/XLSX generation может:
- читать большой dataset;
- занимать секунды/минуты;
- временно падать из-за Analytics/File;
- требовать retry.

Поэтому HTTP request не ждёт весь pipeline:

```text
Create -> PENDING -> worker -> COMPLETED/FAILED
```

Client polling/List/Get получает status.

## 3. Report types and formats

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

## 4. Database model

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
| `id` | `UUID` | PK, gen_random_uuid() | Primary key сущности. |
| `requested_by` | `UUID` | NOT NULL | User, инициировавший report. |
| `actor_roles` | `TEXT[]` | default `{}` | Snapshot roles для authorization/filter semantics worker-а. |
| `name` | `VARCHAR(160)` | NOT NULL | Название output document. |
| `type` | `VARCHAR(32)` | CHECK | `TICKET_OVERVIEW\|SLA_SUMMARY\|TICKET_BREAKDOWN\|DAILY_TICKETS`. |
| `format` | `VARCHAR(8)` | CHECK | `PDF\|XLSX\|CSV`. |
| `status` | `VARCHAR(16)` | default PENDING, CHECK | `PENDING\|PROCESSING\|COMPLETED\|FAILED\|CANCELED`. |
| `filter` | `JSONB` | default `{}` | Serialized analytics filter snapshot. |
| `file_id` | `UUID` | NULL | Logical File Service ID generated artifact. |
| `error` | `TEXT` | NULL | Последняя generation error. |
| `attempts` | `INTEGER` | default 0 | Retry count. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и retention/query patterns. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |
| `completed_at` | `TIMESTAMPTZ` | NULL | Когда artifact готов. |

**Индексы и query patterns**

- `(requested_by,created_at DESC)` — user report history.
- Partial `reports_pending_idx(created_at) WHERE status=PENDING` — worker queue.

### `outbox_events`

Report completion/lifecycle events для Kafka.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `aggregate_id` | `UUID` | NOT NULL | Report ID. |
| `event_type` | `TEXT` | NOT NULL | Тип доменного/интеграционного события. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять event contract без жёсткой табличной схемы. |
| `status` | `TEXT` | default PENDING | Текущее состояние сущности/процесса; допустимые значения ограничиваются доменной state machine. |
| `attempts` | `INTEGER` | default 0 | Количество попыток обработки/доставки; используется retry/backoff логикой. |
| `next_attempt_at` | `TIMESTAMPTZ` | default now() | Не раньше какого момента worker может повторить обработку. |
| `locked_at` | `TIMESTAMPTZ` | NULL | Время захвата записи worker-ом; помогает координировать конкурентных consumers/workers. |
| `sent_at` | `TIMESTAMPTZ` | NULL | Время успешной публикации/доставки. |
| `last_error` | `TEXT` | NULL | Последняя техническая ошибка; нужна для диагностики и retry policy. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и retention/query patterns. |

**Индексы и query patterns**

- Partial pending index `(next_attempt_at,created_at) WHERE status IN(PENDING,FAILED)`.


## 5. Service methods

| Метод | Назначение | Side effects |
| --- | --- | --- |
| `Create` | Валидирует request и ставит generic report job в очередь. | INSERT `reports(PENDING)`. |
| `Get` | Получает report с owner/privileged access check. | Read PostgreSQL. |
| `List` | User-scoped или privileged report list. | Filter by requester/status. |
| `Cancel` | Отменяет допустимый pending job. | State transition CANCELED. |
| `Retry` | Возвращает failed job в retryable state. | State reset/attempt workflow. |
| `Download` | Проверяет COMPLETED/file_id и просит File Service presigned URL. | Report → File. |
| `ProcessNext` | Worker: claim → Analytics → generate → File upload → complete. | SKIP LOCKED + cross-service workflow. |


## 6. Generic report generation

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


Worker `Claim` использует `FOR UPDATE SKIP LOCKED`. Несколько replicas могут одновременно обрабатывать queue без двойного claim одной job.

## 7. Authorization snapshot

`actor_roles` сохраняются вместе с job.

Причина: worker выполняется позже, когда исходный HTTP request уже закончился. Чтобы dataset generation не потерял security context, job содержит snapshot authorization context.

Для высокорисковых environments можно дополнительно revalidate current permissions перед processing/download, потому что роли могли быть отозваны после Create.

## 8. File separation

Generator возвращает `Artifact`:
- name;
- content type;
- bytes.

После этого File adapter загружает artifact через File Service/S3 flow. Report DB не хранит blob.

Это сохраняет:
- маленькую OLTP database;
- unified authorization/download;
- object-storage lifecycle.

## 9. Completion report snapshot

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
- final PDF воспроизводим;
- последующее изменение Profile/Brigade name не перепишет исторический акт;
- Report не должен синхронно собирать mutable domain data спустя время.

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

Generic report job и Ticket completion report — связанные, но разные use cases; event type должен позволять consumer-у различать их.

## 11. Job state

```text
PENDING -> PROCESSING -> COMPLETED
                    \-> FAILED

PENDING -> CANCELED
FAILED  -> retry -> PENDING/PROCESSING
```

`error` хранит diagnostic reason, но API не должен раскрывать sensitive internal stack/SQL details end user-у.

## 12. Failure scenarios

**Analytics unavailable**  
Job → FAILED/retry; core platform продолжает работать.

**Generation error**  
No File upload; сохраняется error.

**File upload failed**  
Report не становится COMPLETED; retry должен избегать orphan duplicate objects либо использовать deterministic/idempotent upload semantics.

**Worker dies after claim**  
Claim repository должен возвращать stale PROCESSING rows в retry policy/recovery state.

**Kafka down after completion**  
Report state commits, outbox delivers completion event later.

## 13. Related

- [Analytics](analytics.md)
- [File](file.md)
- [Ticket](ticket.md)
- [MinIO](../data-platform/minio.md)
- [Kafka architecture](../architecture/kafka-event-architecture.md)


---

## Diagram source files

Эти же диаграммы сохранены отдельно в `.eraserdiagram`, чтобы их можно было редактировать как diagram-as-code:

- [`report-erd.eraserdiagram`](../diagrams/report-erd.eraserdiagram)
- [`report-sequence-2.eraserdiagram`](../diagrams/report-sequence-2.eraserdiagram)
- [`report-sequence.eraserdiagram`](../diagrams/report-sequence.eraserdiagram)

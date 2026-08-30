# File Service — подробная документация

> **Источник истины:** `automatic_system`, ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница построена по текущим models, service/repository, handlers, workers/consumers и migrations.

## 1. Назначение сервиса

File Service — единственный владелец **file metadata и object-Хранилище жизненный цикл**. Он специально отделяет metadata plane от binary data plane.

```text
gRPC/REST path        carries metadata only
Object storage path  carries actual bytes
```

Это важно для больших файлов: API Gateway и Go gRPC services не становятся bandwidth proxy.

## 2. Границы ответственности

**Владеет:** File metadata, status, object key, resource link.

**Не владеет:** bytes (MinIO/S3) и доменным resource.

## 3. Внутреннее устройство

Основные файлы, определяющие реализацию этого доменного контекста:

```text
File_Service/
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

`models.File` почти повторяет metadata row, но `ObjectKey` имеет JSON `"-"` и не должен уходить наружу. Это правильная Граница безопасности: caller получает stable file ID, а internal S3 naming остаётся implementation detail.

`CreateInput` содержит:
- `OwnerUserID`;
- `Name`;
- `ContentType`;
- `Size`;
- `Checksum`.

`LinkInput` содержит только domain resource identity.

`PresignedFile` объединяет:
- metadata;
- temporary URL;
- URL expiration time.

## 5. База данных

[Диаграмма вынесена в отдельный `.eraserdiagram`; см. разделы 18–19.]


### `files`

Метаданные бинарного объекта. Сами bytes живут в S3-compatible Хранилище.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | File identity, возвращаемая другим доменные контексты как Логическая ссылка. |
| `owner_user_id` | `UUID` | NOT NULL | User, создавший/владеющий объектом. |
| `resource_type` | `VARCHAR(64)` | NULL; paired with resource_id | Тип domain resource после LinkFile, например ticket/report/profile certification. |
| `resource_id` | `UUID` | NULL; paired with resource_type | ID domain resource. CHECK требует, чтобы type/id были одновременно null или non-null. |
| `name` | `VARCHAR(255)` | NOT NULL | Original/logical filename. |
| `content_type` | `VARCHAR(127)` | NOT NULL | Validated MIME type. |
| `size` | `BIGINT` | NOT NULL, >0 | Expected/confirmed object size. |
| `checksum` | `VARCHAR(128)` | NOT NULL | Integrity fingerprint supplied/validated by flow. |
| `object_key` | `VARCHAR(512)` | NOT NULL, UNIQUE | Internal S3 key; намеренно скрыт из public model. |
| `status` | `VARCHAR(32)` | default PENDING_UPLOAD, CHECK | `PENDING_UPLOAD\|UPLOADED\|LINKED\|DELETED\|QUARANTINED`. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |
| `deleted_at` | `TIMESTAMPTZ` | NULL | логическое удаление timestamp. |

**Индексы и типовые запросы**

- `files_owner_idx(owner_user_id,created_at DESC) WHERE status<>DELETED` — личные файлы.
- `files_resource_idx(resource_type,resource_id,created_at) WHERE status=LINKED` — files конкретного domain resource.
- `object_key UNIQUE` — один metadata record на S3 object key.

### Почему модель сделана именно так

Metadata отделена от binary object, чтобы транзакционная БД не становилась blob storage.

Логические UUID другого сервиса не превращаются в cross-service FK: такая целостность проверяется доменным вызовом, событием или reconciliation.

## 6. Машины состояний

`PENDING_UPLOAD -> UPLOADED -> LINKED -> DELETED`; invalid object может стать `QUARANTINED`.

### Связанные flow-схемы

- [`file-business-logic.eraserdiagram`](../diagrams/file-business-logic.eraserdiagram)

## 7. Полная бизнес-логика

### 7.1. Все операции текущего Service layer

| Операция | Назначение | Проверки | Изменения / эффекты |
|---|---|---|---|
| `Create` | Создание сущности/факта | validation, auth, uniqueness/текущее состояние | локальная запись; история/outbox/derived effects где предусмотрено |
| `Confirm` | Доменная операция | validation + authorization | изменение/чтение по service logic |
| `Link` | Изменение состояния | текущая сущность + auth + доменные проверки | UPDATE/история/outbox/derived effects |
| `Download` | Выдать доступ к файлу | владелецship/status | presigned URL |
| `Delete` | Удаление/деактивация | auth + protective invariants | локальное удаление/изменение состояния + cleanup/event |
| `List` | Чтение/выборка | ID/filter + access область доступа | только чтение |

File Service разделяет metadata и binary object. Backend выдаёт presigned URL, а bytes идут напрямую между клиентом и MinIO/S3.

### `Create`

Input обязан содержать владелец, имя, положительный size, `size <= 25 MiB` и разрешённый content type.

1. Генерируется временный object key.
2. Metadata создаётся в PostgreSQL.
3. MinIO выдаёт presigned PUT.
4. Клиент загружает bytes напрямую.

DB row на этой стадии ещё не доказывает, что object действительно загружен.

### `Confirm`

1. Загружается File metadata.
2. Actor должен быть владелец или привилегированный.
3. File Service делает HEAD/stat объекта.
4. Сравниваются фактические size/content-type с заявленными.
5. При mismatch File quarantine-ится.
6. При совпадении File подтверждается.

[Диаграмма вынесена в отдельный `.eraserdiagram`; см. разделы 18–19.]

### `Link`

- требует `resource_type/resource_id`;
- проверяет владелецship;
- формирует нормализованный target key;
- если key отличается, сначала делает object move;
- затем сохраняет link в PostgreSQL.

`Move -> DB Link` не является одной ACID transaction. Если move успешен, а DB update упал, возможна временная рассинхронизация; это требует идемпотентного retry/reconciliation.

### `Download`

Owner/привилегированный actor получает короткоживущий presigned GET. Bytes не проксируются через gRPC.

### `Delete`

Текущий порядок: delete object в MinIO → delete metadata. DB failure после успешного S3 delete может оставить metadata на уже отсутствующий object. Для production полезен tombstone/outbox cleanup pattern.

### `List`

Privileged actor получает все найденные records. Для обычного actor сервис проверяет владелецship результатов и отклоняет выдачу, если список содержит чужой File.

### Ключевые инварианты

- bytes не хранятся в PostgreSQL;
- фактический upload проверяется после передачи object;
- владелец/привилегированный контролирует confirm/link/download/delete;
- `resource_id` — logical reference, не cross-service FK;
- presigned URL ограничивает прямой доступ по времени;
- S3 и PostgreSQL не образуют общую транзакцию, поэтому побочные эффекты должны быть идемпотентными.

## 8. Авторизация

Confirm/Link/Download/Delete/List: владелец либо привилегированный. Create получает владелец из доверенного actor context.

Gateway-auth не заменяет доменные проверки: владелецship, Department/Brigade область доступа и текущее состояние проверяются там, где сервис владеет моделью.

## 9. Транзакционные границы

PostgreSQL и S3 не имеют общей transaction; Link/Delete требуют reconciliation при partial failure.

ACID заканчивается на локальном хранилище сервиса. gRPC/Kafka/S3/SMTP вызовы не являются частью PostgreSQL transaction.

## 10. Конкурентный доступ

State/владелецship checks помогают, но S3/DB race остаётся; operations должны быть repeat-safe.

## 11. Идемпотентность

Отдельной Kafka/idempotency table нет; repeat semantics основаны на File state/object existence.

## 12. Kafka

Текущий File Service не имеет active producer/outbox. `files.events.v1` в config не означает фактическую публикацию.

## 13. Фоновые обработчики

Специализированных workers нет; orphan cleanup/reconciliation — operational task.

## 14. Внешние зависимости

PostgreSQL; MinIO/S3.

## 15. Работа при отказах

**Metadata создана, PUT не состоялся**  
Остаётся `PENDING_UPLOAD`; нужен periodic cleanup по age.

**PUT состоялся, Confirm не вызван**  
Object существует, metadata всё ещё pending; reconciliation может HEAD object и cleanup/confirm policy.

**DB commit succeeded, object delete failed**  
логическое удаление state позволяет повторная попытка object cleanup.

**MinIO unavailable**  
Metadata read может работать, но presign/upload/download path unavailable.

## 16. Инварианты

- bytes не в PostgreSQL;
- Confirm сверяет object metadata;
- владелец/привилегированный управляет file;
- presigned URL ограничен по времени.

## 17. Особые случаи

Download не проксирует bytes. List ordinary user отклоняется, если reисточник содержит чужой File.

## 18. Sequence diagrams

Eraser DSL не встраивается в Markdown fenced-code, потому что Git Sync показывает такой блок как обычный код. Используются отдельные `.eraserdiagram`:

- [`file-business-logic.eraserdiagram`](../diagrams/file-business-logic.eraserdiagram)
- [`file-sequence-2.eraserdiagram`](../diagrams/file-sequence-2.eraserdiagram)
- [`file-sequence.eraserdiagram`](../diagrams/file-sequence.eraserdiagram)

## 19. ERD

- [`file-erd.eraserdiagram`](../diagrams/file-erd.eraserdiagram) — редактируемая ERD.

Полный список таблиц, полей, ограничений и индексов остаётся в разделе 5.

## 20. Известные ограничения реализации

- S3 move/delete не атомарны с DB.
- Нет Kafka lifecycle events.
- Нужен orphan reconciliation.

---

[К индексу сервисов](README.md) · [Индекс бизнес-логики](../reference/business-logic-index.md) · [Владение данными](../reference/data-владелецship.md)

# File Service — Detailed Design

> **Source of truth:** `test` @ `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница сверена с текущими models/service/repository/migrations и runtime wiring.


## Source layout

Основные source-of-truth файлы этого bounded context:

```text
File_Service/
├── models/                 domain structures, enums, input/result DTO
├── src/core/service/       business/application logic
├── src/core/repository/    persistence queries and transactional operations
├── src/core/handler/       gRPC transport mapping (если выделен отдельной папкой)
├── src/cmd/server/         bootstrap, dependencies, workers/consumers
└── scheme/                 SQL/ClickHouse migrations
```

При расхождении старого README с реализацией приоритет имеют `models`, `src/core/service`, runtime wiring в `src/cmd/server` и `scheme`.

## 1. Responsibility

File Service — единственный владелец **file metadata и object-storage lifecycle**. Он специально отделяет metadata plane от binary data plane.

```text
gRPC/REST path        carries metadata only
Object storage path  carries actual bytes
```

Это важно для больших файлов: API Gateway и Go gRPC services не становятся bandwidth proxy.

## 2. Runtime architecture

```text
Client
  |
  | metadata
  v
Gateway -> File Service -> PostgreSQL
  |             |
  |             +--> MinIO/S3 presign
  |
  +------------------------------+
                                 |
Client ------------------------> MinIO/S3
              direct PUT/GET binary
```

Current local object storage — MinIO. Adapter концептуально S3-compatible.

## 3. Domain state machine

```text
PENDING_UPLOAD
      |
      | object successfully uploaded + confirmed
      v
UPLOADED
      |
      | attached to domain resource
      v
LINKED
      |
      +-----------------> DELETED

Any suspicious/invalid object may become QUARANTINED
```

`resource_type/resource_id` появляются только после Link.

## 4. Database model

```entity-relationship-diagram
notation crows-feet
typeface clean
files [icon: file, color: blue] {
  id uuid pk
  owner_user_id uuid
  resource_type varchar
  resource_id uuid
  name varchar
  content_type varchar
  size bigint
  checksum varchar
  object_key varchar unique
  status varchar
  created_at timestamptz
  updated_at timestamptz
  deleted_at timestamptz
}
```


### `files`

Метаданные бинарного объекта. Сами bytes живут в S3-compatible storage.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | File identity, возвращаемая другим bounded contexts как logical reference. |
| `owner_user_id` | `UUID` | NOT NULL | User, создавший/владеющий объектом. |
| `resource_type` | `VARCHAR(64)` | NULL; paired with resource_id | Тип domain resource после LinkFile, например ticket/report/profile certification. |
| `resource_id` | `UUID` | NULL; paired with resource_type | ID domain resource. CHECK требует, чтобы type/id были одновременно null или non-null. |
| `name` | `VARCHAR(255)` | NOT NULL | Original/logical filename. |
| `content_type` | `VARCHAR(127)` | NOT NULL | Validated MIME type. |
| `size` | `BIGINT` | NOT NULL, >0 | Expected/confirmed object size. |
| `checksum` | `VARCHAR(128)` | NOT NULL | Integrity fingerprint supplied/validated by flow. |
| `object_key` | `VARCHAR(512)` | NOT NULL, UNIQUE | Internal S3 key; намеренно скрыт из public model. |
| `status` | `VARCHAR(32)` | default PENDING_UPLOAD, CHECK | `PENDING_UPLOAD\|UPLOADED\|LINKED\|DELETED\|QUARANTINED`. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и retention/query patterns. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |
| `deleted_at` | `TIMESTAMPTZ` | NULL | Soft-delete timestamp. |

**Индексы и query patterns**

- `files_owner_idx(owner_user_id,created_at DESC) WHERE status<>DELETED` — личные файлы.
- `files_resource_idx(resource_type,resource_id,created_at) WHERE status=LINKED` — files конкретного domain resource.
- `object_key UNIQUE` — один metadata record на S3 object key.


## 5. Go domain model

`models.File` почти повторяет metadata row, но `ObjectKey` имеет JSON `"-"` и не должен уходить наружу. Это правильная security boundary: caller получает stable file ID, а internal S3 naming остаётся implementation detail.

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

## 6. Service methods

| Метод | Назначение | Storage side effect |
| --- | --- | --- |
| `Create` / CreateUpload | Создаёт metadata и presigned upload URL. | PostgreSQL INSERT + S3 presign; bytes ещё не загружены. |
| `Confirm` | Проверяет, что object реально появился и соответствует ожидаемым ограничениям. | S3 HEAD/stat + status `UPLOADED`. |
| `Link` | Привязывает uploaded file к domain resource. | `resource_type/resource_id`, status `LINKED`. |
| `Download` | Авторизует и выдаёт presigned GET. | No binary proxy через gRPC. |
| `Delete` | Soft-delete metadata и удаление/cleanup объекта согласно adapter policy. | status `DELETED`, object cleanup. |
| `List` | Список linked files resource-а с ownership check. | PostgreSQL read. |


## 7. Upload flow

```sequence-diagram
typeface clean
autoNumber on
Client [icon: user] > Gateway [icon: gateway]: Create upload metadata
Gateway > FileService [icon: server]: CreateUpload(name,type,size,checksum)
FileService > FileService: validate MIME/size/owner
FileService > PostgreSQL [icon: postgresql]: INSERT file(PENDING_UPLOAD)
FileService > MinIO [icon: minio]: create presigned PUT URL
FileService > Gateway: file + upload URL + expiry
Gateway > Client: presigned URL
Client > MinIO: PUT binary directly
Client > Gateway: ConfirmUpload(file_id)
Gateway > FileService: Confirm
FileService > MinIO: HEAD/stat object
FileService > FileService: verify size/content metadata
FileService > PostgreSQL: status -> UPLOADED
FileService > Gateway: confirmed file
```


Критично, что запись `PENDING_UPLOAD` создаётся **до** actual PUT. Это позволяет:
- ограничивать разрешённый размер/type;
- иметь server-generated object key;
- cleanup abandoned uploads;
- не доверять произвольному client path.

## 8. Download flow

```sequence-diagram
typeface clean
autoNumber on
Client > Gateway: Request download URL
Gateway > FileService: GetDownloadURL(file_id, actor)
FileService > PostgreSQL [icon: postgresql]: load metadata
FileService > FileService: owner/privileged/resource authorization
FileService > MinIO [icon: minio]: presign GET object_key
FileService > Gateway: temporary URL
Gateway > Client: URL + expiry
Client > MinIO: GET object directly
```


Presigned URL имеет короткий TTL. После его выдачи bytes идут напрямую из object storage, поэтому File Service не держит stream connection на весь download.

## 9. Validation and limits

README фиксирует максимальный размер:

```text
25 MiB
```

Допустимые content types включают:
- JPEG;
- PNG;
- WebP;
- PDF;
- CSV;
- XLSX.

Такая allow-list значительно безопаснее «принимаем любой MIME».

## 10. Linking semantics

`resource_type/resource_id` — logical cross-service reference. File Service не делает FK к Ticket/Profile/Report DB.

Типовые resource types:
- ticket report attachment;
- user profile avatar;
- work-profile certification;
- generated report.

Domain service сам отвечает за то, имеет ли actor право связать file с resource.

## 11. Kafka status

Current File README прямо говорит:

```text
File Service does not use Kafka or outbox
```

Поэтому `files.events.v1`, встречающийся в Notification integration configuration, не должен трактоваться как текущий active File producer.

Если позже потребуется asynchronous file-scanning/virus-check workflow, event model надо добавить явно, а не предполагать по имени topic.

## 12. Security considerations

- Не выдавать `object_key` client-у.
- Presigned URLs должны иметь короткий TTL.
- Проверять authorization на Download/List/Delete.
- MIME из client request нельзя считать единственным источником истины.
- Checksum помогает detect corrupted/wrong object.
- `QUARANTINED` можно использовать для anti-malware pipeline.
- S3 credentials доступны только service/platform, не browser.

## 13. Failure scenarios

**Metadata создана, PUT не состоялся**  
Остаётся `PENDING_UPLOAD`; нужен periodic cleanup по age.

**PUT состоялся, Confirm не вызван**  
Object существует, metadata всё ещё pending; reconciliation может HEAD object и cleanup/confirm policy.

**DB commit succeeded, object delete failed**  
Soft delete state позволяет retry object cleanup.

**MinIO unavailable**  
Metadata read может работать, но presign/upload/download path unavailable.

## 14. Related

- [Report Service](report.md)
- [Profile Service](profile.md)
- [Ticket Service](ticket.md)
- [MinIO & Object Storage](../data-platform/minio.md)


---

## Diagram source files

Эти же диаграммы сохранены отдельно в `.eraserdiagram`, чтобы их можно было редактировать как diagram-as-code:

- [`file-erd.eraserdiagram`](../diagrams/file-erd.eraserdiagram)
- [`file-sequence-2.eraserdiagram`](../diagrams/file-sequence-2.eraserdiagram)
- [`file-sequence.eraserdiagram`](../diagrams/file-sequence.eraserdiagram)

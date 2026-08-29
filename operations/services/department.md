# Department Service — Подробное устройство

> **Источник истины:** `test` @ `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница сверена с текущими моделями, сервисной логикой, репозиториями данных, миграциями и фактической конфигурацией зависимостей при запуске.


## Структура исходного кода

Основные файлы, определяющие реализацию этого доменного контекста:

```text
Department_Service/
├── models/                 доменные структуры, enum и входные/выходные DTO
├── src/core/service/       бизнес- и прикладная логика
├── src/core/repository/    запросы к хранилищу и транзакционные операции
├── src/core/handler/       преобразование gRPC-транспорта (если выделен отдельной папкой)
├── src/cmd/server/         инициализация, зависимости, фоновые обработчики/потребители
└── scheme/                 SQL/ClickHouse migrations
```

Если старый README расходится с реализацией, приоритет имеют `models`, `src/core/service`, фактическое подключение зависимостей при запуске в `src/cmd/server` и `scheme`.

## 1. Назначение и зона ответственности

Department Service — небольшой, но архитектурно важный доменный контекст. Он является **единственным владельцем справочника departments**. Остальные сервисы хранят `department_id` как UUID и не создают cross-database FK.

Это означает:

```text
Profile.work_profiles.department_id  -- logical -->
Department.departments.id

Brigade.brigades.department_id       -- logical -->
Department.departments.id

Ticket.tickets.department_id         -- logical -->
Department.departments.id
```

## 2. Внутреннее устройство

```text
gRPC handler
   ↓
DepartmentService
   ↓
Repository / idempotency / outbox
   ↓
PostgreSQL
```

Сервис не должен знать о внутренних таблицах Profile/Brigade/Ticket.

## 3. Доменная модель

`Department`:
- `ID`;
- `Name`;
- `Description`;
- `Status`;
- timestamps.

жизненный цикл:

```text
ACTIVE -> INACTIVE
ACTIVE/INACTIVE -> ARCHIVED
```

`ARCHIVED` означает, что department нельзя использовать для новых operational links. Старые данные в других сервисах сохраняются.

## 4. Модель данных

```entity-relationship-diagram
notation crows-feet
typeface clean
departments [icon: building, color: blue] {
  id uuid pk
  name varchar unique
  description text
  status varchar
  created_at timestamp
  updated_at timestamp
}
outbox_events [icon: send, color: green] {
  id uuid pk
  aggregate_id uuid
  event_type varchar
  payload jsonb
  status varchar
  attempts int
}
idempotency_keys [icon: key-round, color: orange] {
  id uuid pk
  actor_key varchar
  operation varchar
  idempotency_key varchar
  request_hash varchar
  status varchar
}
```


### `departments`

System of record для organizational units.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Department ID генерируется application/repository и распространяется как Логическая ссылка. |
| `name` | `VARCHAR(255)` | NOT NULL, UNIQUE | Уникальное человекочитаемое имя department. |
| `description` | `TEXT` | NOT NULL, default `''` | Описание области ответственности. |
| `status` | `VARCHAR(32)` | default `ACTIVE`, CHECK | `ACTIVE \| INACTIVE \| ARCHIVED`. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMP` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- `departments_status_idx` — operational filtering active/inactive/archived.
- `departments_created_at_idx`, `updated_at_idx` — pagination/sort.

### `outbox_events`

Transactional Outbox для `departments.events.v1`.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `aggregate_type` | `VARCHAR(100)` | NOT NULL |  |
| `aggregate_id` | `UUID` | NOT NULL | Идентификатор связанной сущности. |
| `event_type` | `VARCHAR(100)` | NOT NULL | Тип доменного/интеграционного события. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять контракт события без жёсткой табличной схемы. |
| `status` | `VARCHAR(50)` | PENDING/PROCESSING/SENT/FAILED | Текущее состояние сущности/процесса; допустимые значения ограничиваются доменной машиной состояний. |
| `attempts` | `INT` | default 0 | Количество попыток обработки/доставки; используется повторных попыток с задержкой логикой. |
| `last_error` | `TEXT` | NULL | Последняя техническая ошибка; нужна для диагностики и политики повторных попыток. |
| `next_attempt_at` | `TIMESTAMP` | default now() | Не раньше какого момента фоновый обработчик может повторить обработку. |
| `locked_at` | `TIMESTAMP` | NULL | Время захвата записи фоновый обработчик-ом; помогает координировать конкурентных потребители/фоновые обработчики. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `sent_at` | `TIMESTAMP` | NULL | Время успешной публикации/доставки. |

### `idempotency_keys`

Идемпотентность write operations.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Первичный ключ сущности. |
| `actor_key` | `VARCHAR(128)` | NOT NULL | Стабильный ключ инициатора для области идемпотентности. |
| `operation` | `VARCHAR(100)` | NOT NULL | Имя бизнес-операции, к которой относится idempotency key. |
| `idempotency_key` | `VARCHAR(128)` | NOT NULL | Ключ повтора запроса, присланный вызывающей стороной. |
| `request_hash` | `VARCHAR(128)` | NOT NULL | Хеш нормализованного запроса; позволяет обнаружить повторное использование ключа с другим телом запроса. |
| `status` | `VARCHAR(32)` | PROCESSING/COMPLETED/FAILED | Текущее состояние сущности/процесса; допустимые значения ограничиваются доменной машиной состояний. |
| `response` | `JSONB` | NULL | Сохранённый результат завершённой идемпотентной операции. |
| `error` | `TEXT` | NULL | Сохранённая ошибка операции или генерации. |
| `resource_type` | `VARCHAR(100)` | NULL | Тип созданного/изменённого ресурса. |
| `resource_id` | `UUID` | NULL | ID созданного/изменённого ресурса. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMP` | default now() | Время последнего изменения записи. |
| `expires_at` | `TIMESTAMP` | default +24h | Время истечения срока действия записи/токена/резерва. |


## 5. Методы сервиса

| Метод | Назначение | Правила |
| --- | --- | --- |
| `CreateDepartment` | Создаёт department. | Требует admin; новый department operationally ACTIVE по default. |
| `GetDepartmentByID` | Read-only lookup по UUID. | Используется также Profile/Brigade для validation. |
| `ListDepartments` | Фильтрация, pagination, sorting. | Фильтры по status/time; total count. |
| `UpdateDepartment` | Patch update name/description/status. | Admin-only; обновляются только переданные поля. |
| `DeleteDepartment` | Удаление/архивация согласно repository semantics. | Не должно ломать logical references в других сервисах. |


## 6. Процесс создания

```sequence-diagram
typeface clean
autoNumber on
Admin [icon: user] > Gateway [icon: gateway]: POST /departments/create
Gateway > Department [icon: server]: CreateDepartment(name,description,roles)
Department > Department: require admin + validate input
Department > PostgreSQL [icon: postgresql]: BEGIN
Department > PostgreSQL: INSERT department
Department > PostgreSQL: INSERT outbox event
Department > PostgreSQL: COMMIT
Department > Gateway: Department
Department --> Kafka [icon: kafka]: departments.events.v1 via relay
```


## 7. Зачем это нужно no внешние ключи между базами разных сервисов

Если Profile DB имел бы FK на Department DB, это связало бы:
- availability databases;
- migration order;
- backup/restore жизненный цикл;
- scaling/failover;
- владение данными.

Текущая модель вместо этого использует synchronous validation (`GetDepartmentByID`) либо в будущем может перейти на локальная проекция.

## 8. События

Department публикует domain changes в:

```text
departments.events.v1
```

через outbox. потребители могут строить проекция и уйти от direct lookup для read-heavy paths.

## 9. эксплуатационных задач

- `name` unique — rename является domain-significant operation.
- Архивация предпочтительнее физического удаления.
- При архивировании department связанные work profiles/brigades/tickets автоматически не исчезают: это отдельные доменные контексты.
- Массовая деактивация зависимых сущностей должна оформляться отдельным workflow/saga, а не SQL cascade между сервисами.
- Outbox lag должен мониториться как integration health.

## 10. Related

- [Profile Service](profile.md)
- [Brigade Service](brigade.md)
- [Ticket Service](ticket.md)
- [Kafka architecture](../architecture/kafka-event-architecture.md)


---

## Полная бизнес-логика и инварианты

Department Service — источник истины для организационной структуры, которую используют Profile, Brigade, Ticket и другие домены.

### Команды

`CreateDepartment`:
- валидирует input;
- требует привилегированную роль;
- выполняется через idempotency;
- repository создаёт Department и integration event.

`UpdateDepartment`:
- требует привилегированную роль;
- input должен содержать реальное изменение;
- также проходит через idempotency.

`DeleteDepartment`:
- требует привилегированную роль;
- использует доменную repository-операцию, а не прямое каскадное удаление чужих данных.

`GetDepartmentByID`/`ListDepartments` — read operations и используются в том числе другими сервисами для authoritative validation.

```sequence-diagram
typeface clean
autoNumber on
Admin [icon: user-check] > Department [icon: building]: create/update/delete
Department > PostgreSQL [icon: postgresql]: transaction + outbox
Department --> Kafka [icon: kafka]: departments.events.v1
Profile [icon: user] > Department: EnsureDepartmentActive
Brigade [icon: users] > Department: GetDepartmentByID
```

### Межсервисная целостность

Profile/Brigade хранят `department_id` как UUID без cross-service FK. Перед критическими изменениями они синхронно проверяют Department Service.

Это даёт:
- независимые миграции БД;
- независимое восстановление;
- отсутствие распределённых FK;
- явную доменную проверку доступности/статуса Department.

### Идемпотентность

Create/update/delete используют idempotency records: повтор сетевого запроса с тем же idempotency key не должен создавать вторую бизнес-операцию.

### Ключевые инварианты

- Department управляется только своим сервисом;
- другие сервисы не изменяют таблицу Department напрямую;
- статус Department является частью бизнес-валидации создания Brigade/WorkProfile;
- локальная DB transaction Department не распространяется на БД других сервисов;
- событие публикуется через outbox после локального commit.

## Исходники диаграмм

Эти же диаграммы сохранены отдельно в `.eraserdiagram`, чтобы их можно было редактировать как diagram-as-code:

- [`department-erd.eraserdiagram`](../diagrams/department-erd.eraserdiagram)
- [`department-sequence.eraserdiagram`](../diagrams/department-sequence.eraserdiagram)

## Дополнительная схема бизнес-логики

- [`department-business-logic.eraserdiagram`](../diagrams/department-business-logic.eraserdiagram) — основная схема бизнес-процесса.

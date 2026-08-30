# Department Service — подробная документация

> **Источник истины:** `automatic_system`, ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница построена по текущим models, service/repository, handlers, workers/consumers и migrations.

## 1. Назначение сервиса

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

## 2. Границы ответственности

**Владеет:** Department registry и lifecycle.

**Не владеет:** Profile/Brigade/Ticket; `department_id` в них — логическая ссылка.

## 3. Внутреннее устройство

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

## 5. База данных

[Диаграмма вынесена в отдельный `.eraserdiagram`; см. разделы 18–19.]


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

### Почему модель сделана именно так

Справочник остаётся самостоятельным bounded context; outbox/idempotency отделены от основной таблицы.

Логические UUID другого сервиса не превращаются в cross-service FK: такая целостность проверяется доменным вызовом, событием или reconciliation.

## 6. Машины состояний

`ACTIVE`, `INACTIVE`, `ARCHIVED`. Новые critical bindings должны использовать ACTIVE; ARCHIVED — конечные administrative state.

### Связанные flow-схемы

- [`department-business-logic.eraserdiagram`](../diagrams/department-business-logic.eraserdiagram)

## 7. Полная бизнес-логика

### 7.1. Все операции текущего Service layer

| Операция | Назначение | Проверки | Изменения / эффекты |
|---|---|---|---|
| `CreateDepartment` | Создание сущности/факта | validation, auth, uniqueness/текущее состояние | локальная запись; история/outbox/derived effects где предусмотрено |
| `GetDepartmentByID` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `ListDepartments` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `UpdateDepartment` | Изменение состояния | текущая сущность + auth + доменные проверки | UPDATE/история/outbox/derived effects |
| `DeleteDepartment` | Удаление/деактивация | auth + protective invariants | локальное удаление/изменение состояния + cleanup/event |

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

[Диаграмма вынесена в отдельный `.eraserdiagram`; см. разделы 18–19.]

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

## 8. Авторизация

Create/Update/Delete разрешены `admin` или `dispatcher` (`hasPrivilegedRole`). Read methods используются и другими сервисами для validation.

Gateway-auth не заменяет доменные проверки: владелецship, Department/Brigade область доступа и текущее состояние проверяются там, где сервис владеет моделью.

## 9. Транзакционные границы

Department + outbox фиксируются локально; никакой общей transaction с Profile/Brigade нет.

ACID заканчивается на локальном хранилище сервиса. gRPC/Kafka/S3/SMTP вызовы не являются частью PostgreSQL transaction.

## 10. Конкурентный доступ

Unique constraints + idempotency защищают create/update. Cross-service consumers переносят eventual задержку.

## 11. Идемпотентность

Write-команды используют idempotency infrastructure.

## 12. Kafka

**Публикует:** `departments.events.v1` через outbox.

**Получает:** business consumers нет.

## 13. Фоновые обработчики

Outbox relay.

## 14. Внешние зависимости

PostgreSQL.

## 15. Работа при отказах

Failure paths сложных операций разобраны в разделе 7. Общий принцип: частичный внешний побочный эффект нельзя маскировать под одну несуществующую distributed transaction.

## 16. Инварианты

- Department identity уникален;
- неактивный Department не принимается в новых critical links;
- история references не каскадно удаляются из других сервисов.

## 17. Особые случаи

Historical rows могут продолжать ссылаться на INACTIVE/ARCHIVED Department.

## 18. Sequence diagrams

Eraser DSL не встраивается в Markdown fenced-code, потому что Git Sync показывает такой блок как обычный код. Используются отдельные `.eraserdiagram`:

- [`department-business-logic.eraserdiagram`](../diagrams/department-business-logic.eraserdiagram)
- [`department-sequence.eraserdiagram`](../diagrams/department-sequence.eraserdiagram)

## 19. ERD

- [`department-erd.eraserdiagram`](../diagrams/department-erd.eraserdiagram) — редактируемая ERD.

Полный список таблиц, полей, ограничений и индексов остаётся в разделе 5.

## 20. Известные ограничения реализации

- Нет cross-service FK; integrity — доменная.
- Archive semantics должны быть совместимы с historical references.

---

[К индексу сервисов](README.md) · [Индекс бизнес-логики](../reference/business-logic-index.md) · [Владение данными](../reference/data-владелецship.md)

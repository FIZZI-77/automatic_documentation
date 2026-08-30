# Dispatch Service — подробная документация

> **Источник истины:** `automatic_system`, ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница построена по текущим models, service/repository, handlers, workers/consumers и migrations.

## 1. Назначение сервиса

Dispatch Service — **process manager/orchestrator**. Его задача — безопасно согласовать четыре независимых доменные контексты и получить один business outcome: назначенная на ticket brigade с route.

Он не владеет:
- ticket жизненный цикл;
- brigade aggregate;
- текущий coordinates;
- route calculation.

Он владеет только состоянием самого dispatch process.

Синхронные зависимости:

```text
Dispatch -> Ticket
Dispatch -> Brigade
Dispatch -> Location
Dispatch -> Routing
```

## 2. Границы ответственности

**Владеет:** только `dispatch_operations` и orchestration state.

**Не владеет:** Ticket, Brigade, Location, Route; изменяет их только через API владельцев.

## 3. Внутреннее устройство

Основные файлы, определяющие реализацию этого доменного контекста:

```text
Dispatch_Service/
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


### `dispatch_operations`

Координационная запись assignment workflow. Это process state, а не копия Ticket.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, gen_random_uuid() | Первичный ключ сущности. |
| `ticket_id` | `UUID` | NOT NULL | Ticket, для которого идёт dispatch attempt. |
| `brigade_id` | `UUID` | NULL | Выбранная/reserved brigade. |
| `route_id` | `UUID` | NULL | Route созданный в confirm phase. |
| `mode` | `VARCHAR(16)` | NOT NULL | `MANUAL` или `AUTOMATIC` в Модель в Go. |
| `status` | `VARCHAR(32)` | CHECK | `PENDING\|RESERVED\|CONFIRMING\|ASSIGNED\|FAILED\|CANCELLED\|EXPIRED`. |
| `version` | `INT` | default 1, >0 | Optimistic concurrency token; caller передаёт `ExpectedVersion`. |
| `requested_by` | `UUID` | NOT NULL | Dispatcher/actor user. |
| `failure_reason` | `TEXT` | NULL | Причина конечные FAILED. |
| `expires_at` | `TIMESTAMPTZ` | NOT NULL | TTL reservation/operation. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- Partial UNIQUE `ticket_id WHERE status IN(PENDING,RESERVED,CONFIRMING)` — один open dispatch process на ticket.
- Partial UNIQUE `brigade_id WHERE status IN(RESERVED,CONFIRMING)` — одна active reservation на brigade.
- `(status,expires_at)` — expiry/recovery scanner.

### Почему модель сделана именно так

Одна operation table хранит только orchestration snapshot, version, TTL и foreign logical IDs; authoritative чужие сущности не дублируются.

Логические UUID другого сервиса не превращаются в cross-service FK: такая целостность проверяется доменным вызовом, событием или reconciliation.

## 6. Машины состояний

`PENDING -> RESERVED -> CONFIRMING -> ASSIGNED`; конечные: `FAILED`, `CANCELLED`, `EXPIRED`. Confirm/Cancel требуют `ExpectedVersion`.

### Связанные flow-схемы

- [`dispatch-business-logic.eraserdiagram`](../diagrams/dispatch-business-logic.eraserdiagram)
- [`dispatch-flow.eraserdiagram`](../diagrams/dispatch-flow.eraserdiagram)

## 7. Полная бизнес-логика

### 7.1. Все операции текущего Service layer

| Операция | Назначение | Проверки | Изменения / эффекты |
|---|---|---|---|
| `Preview` | Ranking без побочные эффекты | Ticket NEW, candidates, fresh locations | read downstream only |
| `Reserve` | Резерв Brigade | TTL, Ticket NEW, capability | Brigade BUSY + RESERVED |
| `AutoDispatch` | Автовыбор кандидата | reachable list | первая успешная Reserve+Confirm |
| `Confirm` | Финальное assignment | RESERVED + ExpectedVersion | Route + Ticket.Assign + ASSIGNED/compensation |
| `Get` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `List` | Чтение/выборка | ID/filter + access область доступа | только чтение |
| `Cancel` | Доменный transition | текущее состояние + auth | status/история/outbox/побочные эффекты |

Dispatch Service реализует координационную saga без распределённой транзакции. Он не изменяет чужие таблицы напрямую: Ticket, Brigade, Location и Routing остаются владельцами своих данных.

### `Preview`: кандидаты без побочных эффектов

1. Требуется `ticket_id`; `limit > 100` отклоняется.
2. `getNewTicket` вызывает Ticket Service и требует статус `NEW`.
3. Из Ticket берутся Department и destination coordinates.
4. `Brigade.GetAvailableBrigades` возвращает первичный набор.
5. При отсутствии Brigade возвращается пустой список, а не системная ошибка.
6. `Location.GetCurrentLocations(... AllowStale=false)` получает только свежие позиции.
7. Brigade без текущий position не передаётся в ranking.
8. `Routing.RankCandidates` получает destination + candidate positions.
9. Возвращаются rank, ETA, distance, reachable и координаты.

Preview сознательно ничего не резервирует и не переводит Brigade в `BUSY`.

### `Reserve`: повторная проверка перед write

1. Требуются Ticket, Brigade и actor IDs.
2. TTL ограничен диапазоном 15 секунд — 15 минут.
3. Создаётся `dispatch_operations` в `PENDING`.
4. Ticket повторно проверяется как `NEW`.
5. `CheckBrigadeCanHandleTicket` повторно проверяет Brigade на актуальном состоянии.
6. `can_handle=false` → conflict с reasons.
7. Brigade переводится в `BUSY` с причиной `dispatch reservation`.
8. Repository выполняет CAS-переход `PENDING -> RESERVED` по `version`.

Эта повторная проверка обязательна: Preview может устареть за миллисекунды из-за другого dispatcher-а.

### `AutoDispatch`

1. Вызывает Preview.
2. Если reachable candidates нет — `ErrNotFound`.
3. Создаёт automatic operation.
4. Перебирает ranked candidates.
5. `reachable=false` пропускается.
6. Для каждого кандидата вызывается `reserveExisting`.
7. Ошибка одного candidate не завершает поиск, пока есть следующие.
8. Первая успешная reservation сразу передаётся в Confirm.
9. Если все candidates исчерпаны, operation получает `FAILED`.

### `Confirm`

Precondition:
- operation существует;
- status=`RESERVED`;
- `ExpectedVersion` совпадает;
- `brigade_id` заполнен.

Затем:
1. Ticket снова обязан быть `NEW`.
2. Получается свежая текущий location Brigade.
3. Routing создаёт persisted Route.
4. Route ID валидируется.
5. `BeginConfirm` выполняет CAS-переход с текущей version.
6. Ticket получает `AssignBrigade`.
7. При успехе `FinishConfirm` переводит Dispatch operation в `ASSIGNED`.

[Диаграмма вынесена в отдельный `.eraserdiagram`; см. разделы 18–19.]

### Компенсация

Если downstream step ломается после reservation:
- созданный Route переводится в `CANCELLED`;
- Brigade освобождается в `AVAILABLE`;
- operation получает `FAILED + failure_reason`.

`failAndRelease` сначала пытается записать конечные state. Ошибка этого transition не игнорируется, иначе saga потеряет собственное состояние.

### `Cancel`

Cancel разрешён только для `PENDING/RESERVED`, и `ExpectedVersion` должен совпасть. После конечные update зарезервированная Brigade освобождается. `CONFIRMING` не отменяется обычным Cancel: после начала confirm применяется finish/compensation path.

### Инварианты БД

- одна открытая dispatch operation на Ticket;
- одна активная reservation на Brigade;
- optimistic `version` защищает Confirm/Cancel;
- конечные operation не возвращается в рабочий state;
- `expires_at` позволяет recovery scanner-у находить зависшие операции.

### Неоднозначность сетевых timeout

Timeout не гарантирует, что downstream write не произошёл. Поэтому повтор должен опираться на idempotency/request metadata и фактическое текущее состояние доменов, а unique/CAS constraints остаются последней защитой от двойного назначения.

## 8. Авторизация

Handler разрешает business operations только `admin` или `dispatcher`. Service отдельно проверяет Ticket/Brigade/текущий version.

Gateway-auth не заменяет доменные проверки: владелецship, Department/Brigade область доступа и текущее состояние проверяются там, где сервис владеет моделью.

## 9. Транзакционные границы

Каждый operation CAS — локальная DB transaction; Brigade/Routing/Ticket образуют saga без общей ACID transaction.

ACID заканчивается на локальном хранилище сервиса. gRPC/Kafka/S3/SMTP вызовы не являются частью PostgreSQL transaction.

## 10. Конкурентный доступ

Optimistic `version` + unique/open reservation constraints не дают двум callers одновременно подтвердить assignment.

## 11. Идемпотентность

Operation ID/version + downstream idempotency metadata. Повтор должен сверяться с текущее состояние.

## 12. Kafka

Configured `dispatch.events.v1` существует, но текущего producer/outbox wiring нет. Основной workflow synchronous gRPC.

## 13. Фоновые обработчики

Основной workflow synchronous; `expires_at` поддерживает recovery/expiry semantics.

## 14. Внешние зависимости

PostgreSQL; Ticket; Brigade; Location; Routing.

## 15. Работа при отказах

**Brigade became busy between Preview and Reserve**  
Нормальный conflict → попробовать следующую candidate.

**Location stale at Confirm**  
Fail + освободить бригаду.

**Routing created route, Ticket assignment failed**  
отменить маршрут + освободить бригаду + FAILED.

**Process crashed in CONFIRMING**  
Нужен recovery/runbook по stale `updated_at/version`; DB state сохраняет enough context (`route_id`, `brigade_id`).

**Client повторные попытки Confirm**  
Expected version/transition guards должны сделать operation idempotent/conflict-safe.

## 16. Инварианты

- одна reservation не подтверждается дважды;
- Confirm только из RESERVED и correct version;
- failure после побочный эффект вызывает compensation;
- Dispatch не пишет чужие БД.

## 17. Особые случаи

Preview не имеет побочные эффекты и быстро устаревает; Reserve всегда повторяет capability check; Confirm компенсирует созданный Route и BUSY Brigade при ошибке.

## 18. Sequence diagrams

Eraser DSL не встраивается в Markdown fenced-code, потому что Git Sync показывает такой блок как обычный код. Используются отдельные `.eraserdiagram`:

- [`dispatch-business-logic.eraserdiagram`](../diagrams/dispatch-business-logic.eraserdiagram)
- [`dispatch-flow.eraserdiagram`](../diagrams/dispatch-flow.eraserdiagram)
- [`dispatch-sequence-2.eraserdiagram`](../diagrams/dispatch-sequence-2.eraserdiagram)
- [`dispatch-sequence.eraserdiagram`](../diagrams/dispatch-sequence.eraserdiagram)

## 19. ERD

- [`dispatch-erd.eraserdiagram`](../diagrams/dispatch-erd.eraserdiagram) — редактируемая ERD.

Полный список таблиц, полей, ограничений и индексов остаётся в разделе 5.

## 20. Известные ограничения реализации

- Нет active dispatch Kafka producer.
- Saga зависит от compensation/idempotency.
- Recovery stuck/expired operations нужно operationally тестировать.

---

[К индексу сервисов](README.md) · [Индекс бизнес-логики](../reference/business-logic-index.md) · [Владение данными](../reference/data-владелецship.md)

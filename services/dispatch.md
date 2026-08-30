# Dispatch Service — подробная документация

> **Источник истины:** `automatic_system`, ветка `test`, фиксация `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница построена по текущим модели, сервис/репозиторий данных, обработчики, фоновые обработчики/потребители событий и миграции.

## 1. Назначение сервиса

Dispatch Service — **координатор процесса назначения**. Его задача — безопасно согласовать четыре независимых доменных контекста и получить единый бизнес-результат: заявке назначена бригада и создан маршрут.

Он не владеет:
- ticket жизненный цикл;
- brigade агрегат;
- текущий coordinates;
- маршрут расчёт.

Он владеет только состоянием самого dispatch process.

Синхронные зависимости:

```text
Dispatch -> Ticket
Dispatch -> Brigade
Dispatch -> Location
Dispatch -> Routing
```

## 2. Границы ответственности

**Владеет:** только `dispatch_operations` и оркестрация состояние.

**Не владеет:** Ticket, Brigade, Location, маршрут; изменяет их только через API владельцев.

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

обработчик отвечает за транспортные данные и метаданные инициатора, сервис — за бизнес-правила и оркестрация, репозиторий данных — за атомарные операции хранилища.

## 4. Доменные сущности

Доменные структуры и DTO определены в `models/`; представление данных в хранилище подробно разобрано в разделе 5.

## 5. База данных

[Диаграмма вынесена в отдельный `.eraserdiagram`; см. разделы 18–19.]


### `dispatch_operations`

Запись состояния процесса назначения. Это состояние оркестрации, а не копия Ticket.

| Поле | Тип | Ограничения / по умолчанию | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, gen_random_uuid() | Первичный ключ сущности. |
| `ticket_id` | `UUID` | NOT NULL | Ticket, для которого выполняется попытка назначения. |
| `brigade_id` | `UUID` | NULL | Выбранная или зарезервированная Brigade. |
| `route_id` | `UUID` | NULL | Маршрут, созданный на этапе Confirm. |
| `mode` | `VARCHAR(16)` | NOT NULL | `MANUAL` или `AUTOMATIC` в Модель в Go. |
| `status` | `VARCHAR(32)` | CHECK | `PENDING\|RESERVED\|CONFIRMING\|ASSIGNED\|FAILED\|CANCELLED\|EXPIRED`. |
| `version` | `INT` | по умолчанию 1, >0 | Токен оптимистической блокировки; вызывающая сторона передаёт `ExpectedVersion`. |
| `requested_by` | `UUID` | NOT NULL | Пользователь-диспетчер или другой инициатор операции. |
| `failure_reason` | `TEXT` | NULL | Причина конечные неуспешный. |
| `expires_at` | `TIMESTAMPTZ` | NOT NULL | TTL reservation/операция. |
| `created_at` | `TIMESTAMPTZ` | по умолчанию now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMPTZ` | по умолчанию now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- частичное ограничение уникальности `ticket_id WHERE status IN(PENDING,RESERVED,CONFIRMING)` — один незавершённый процесс назначения на Ticket.
- частичное ограничение уникальности `brigade_id WHERE status IN(RESERVED,CONFIRMING)` — одно активное резервирование на бригаду.
- `(status,expires_at)` — поиск истёкших операций и восстановление зависших операций.

### Почему модель сделана именно так

Одна операция таблица хранит только оркестрация снимок состояния, version, TTL и foreign логический IDs; authoritative чужие сущности не дублируются.

Логические UUID другого сервиса не превращаются в межсервисный внешний ключ: такая целостность проверяется доменным вызовом, событием или сверка и восстановление согласованности.

## 6. Машины состояний

`PENDING -> RESERVED -> CONFIRMING -> ASSIGNED`; конечные: `FAILED`, `CANCELLED`, `EXPIRED`. Confirm/Cancel требуют `ExpectedVersion`.

### Связанные процесс-схемы

- [`dispatch-business-logic.eraserdiagram`](../diagrams/dispatch-business-logic.eraserdiagram)
- [`dispatch-flow.eraserdiagram`](../diagrams/dispatch-flow.eraserdiagram)

## 7. Полная бизнес-логика

### 7.1. Все операции текущего сервис слой

| Операция | Назначение | Проверки | Изменения / эффекты |
|---|---|---|---|
| `Preview` | Ранжирование без побочных эффектов | Ticket в `NEW`, кандидаты и актуальные позиции | Только чтение из зависимых сервисов |
| `Reserve` | Резерв Brigade | TTL, Ticket NEW, capability | Brigade занятый + RESERVED |
| `AutoDispatch` | Автовыбор кандидата | reachable list | первая успешная Reserve+Confirm |
| `Confirm` | Финальное assignment | RESERVED + ExpectedVersion | маршрут + Ticket.Assign + ASSIGNED/компенсирующие действия |
| `Get` | Чтение/выборка | ID/фильтр + доступ область доступа | только чтение |
| `List` | Чтение/выборка | ID/фильтр + доступ область доступа | только чтение |
| `Cancel` | Доменный переход | текущее состояние + авторизация | статус, история, outbox и побочные эффекты |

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
9. Возвращаются rank, ETA, расстояние, reachable и координаты.

Preview сознательно ничего не резервирует и не переводит Brigade в `BUSY`.

### `Reserve`: повторная проверка перед запись

1. Требуются Ticket, Brigade и actor IDs.
2. TTL ограничен диапазоном 15 секунд — 15 минут.
3. Создаётся `dispatch_operations` в `PENDING`.
4. Ticket повторно проверяется как `NEW`.
5. `CheckBrigadeCanHandleTicket` повторно проверяет Brigade на актуальном состоянии.
6. `can_handle=false` → conflict с reasons.
7. Brigade переводится в `BUSY` с причиной `dispatch reservation`.
8. репозиторий данных выполняет CAS-переход `PENDING -> RESERVED` по `version`.

Эта повторная проверка обязательна: Preview может устареть за миллисекунды из-за другого диспетчер-а.

### `AutoDispatch`

1. Вызывает Preview.
2. Если reachable candidates нет — `ErrNotFound`.
3. Создаёт автоматический операция.
4. Перебирает ranked candidates.
5. `reachable=false` пропускается.
6. Для каждого кандидата вызывается `reserveExisting`.
7. Ошибка одного candidate не завершает поиск, пока есть следующие.
8. Первая успешная reservation сразу передаётся в Confirm.
9. Если все candidates исчерпаны, операция получает `FAILED`.

### `Confirm`

Precondition:
- операция существует;
- статус=`RESERVED`;
- `ExpectedVersion` совпадает;
- `brigade_id` заполнен.

Затем:
1. Ticket снова обязан быть `NEW`.
2. Получается свежая текущий location Brigade.
3. Routing создаёт сохранённый маршрут.
4. маршрут ID валидируется.
5. `BeginConfirm` выполняет CAS-переход с текущей version.
6. Ticket получает `AssignBrigade`.
7. При успехе `FinishConfirm` переводит Dispatch операция в `ASSIGNED`.

[Диаграмма вынесена в отдельный `.eraserdiagram`; см. разделы 18–19.]

### Компенсация

Если downstream шаг ломается после reservation:
- созданный маршрут переводится в `CANCELLED`;
- Brigade освобождается в `AVAILABLE`;
- операция получает `FAILED + failure_reason`.

`failAndRelease` сначала пытается записать конечные состояние. Ошибка этого переход не игнорируется, иначе saga потеряет собственное состояние.

### `Cancel`

Cancel разрешён только для `PENDING/RESERVED`, и `ExpectedVersion` должен совпасть. После конечные обновление зарезервированная Brigade освобождается. `CONFIRMING` не отменяется обычным Cancel: после начала confirm применяется finish/компенсирующие действия path.

### Инварианты БД

- одна открытая dispatch операция на Ticket;
- одна активная reservation на Brigade;
- optimistic `version` защищает Confirm/Cancel;
- конечные операция не возвращается в рабочий состояние;
- `expires_at` позволяет фоновый обработчик восстановления-у находить зависшие операции.

### Неоднозначность сетевых timeout

Timeout не гарантирует, что downstream запись не произошёл. Поэтому повтор должен опираться на idempotency/метаданные запроса и фактическое текущее состояние доменов, а уникальный/CAS ограничения остаются последней защитой от двойного назначения.

## 8. Авторизация

обработчик разрешает бизнес-операции только `admin` или `dispatcher`. сервис отдельно проверяет Ticket/Brigade/текущий version.

Gateway-auth не заменяет доменные проверки: владение, Department/Brigade область доступа и текущее состояние проверяются там, где сервис владеет моделью.

## 9. Транзакционные границы

Каждый операция CAS — локальная транзакция БД; Brigade/Routing/Ticket образуют saga без общей ACID транзакция.

ACID заканчивается на локальном хранилище сервиса. gRPC/Kafka/S3/SMTP вызовы не являются частью PostgreSQL транзакция.

## 10. Конкурентный доступ

Optimistic `version` + уникальный/открытый reservation ограничения не дают двум callers одновременно подтвердить assignment.

## 11. Идемпотентность

операция ID/version + downstream метаданные идемпотентности. Повтор должен сверяться с текущее состояние.

## 12. Kafka

настроен `dispatch.events.v1` существует, но текущего производитель событий/outbox wiring нет. Основной процесс synchronous gRPC.

## 13. Фоновые обработчики

Основной процесс synchronous; `expires_at` поддерживает recovery/expiry семантика.

## 14. Внешние зависимости

PostgreSQL; Ticket; Brigade; Location; Routing.

## 15. Работа при отказах

**Бригада стала занятой между `Preview` и `Reserve`**  
Нормальный conflict → попробовать следующую candidate.

**Location stale at Confirm**  
Fail + освободить бригаду.

**Routing created маршрут, Ticket assignment неуспешный**  
отменить маршрут + освободить бригаду + неуспешный.

**Process crashed in CONFIRMING**  
Нужен recovery/runbook по stale `updated_at/version`; DB состояние сохраняет enough context (`route_id`, `brigade_id`).

**клиент повторные попытки Confirm**  
Expected version/переход guards должны сделать операция idempotent/conflict-safe.

## 16. Инварианты

- одна reservation не подтверждается дважды;
- Confirm только из RESERVED и correct version;
- сбой после побочный эффект вызывает компенсирующие действия;
- Dispatch не пишет чужие БД.

## 17. Особые случаи

Preview не имеет побочные эффекты и быстро устаревает; Reserve всегда повторяет capability проверка; Confirm компенсирует созданный маршрут и занятый Brigade при ошибке.

## 18. Диаграммы последовательностей

Eraser DSL не встраивается в Markdown блок кода, потому что Git синхронный показывает такой блок как обычный код. Используются отдельные `.eraserdiagram`:

- [`dispatch-business-logic.eraserdiagram`](../diagrams/dispatch-business-logic.eraserdiagram)
- [`dispatch-flow.eraserdiagram`](../diagrams/dispatch-flow.eraserdiagram)
- [`dispatch-sequence-2.eraserdiagram`](../diagrams/dispatch-sequence-2.eraserdiagram)
- [`dispatch-sequence.eraserdiagram`](../diagrams/dispatch-sequence.eraserdiagram)

## 19. ERD

- [`dispatch-erd.eraserdiagram`](../diagrams/dispatch-erd.eraserdiagram) — редактируемая ERD.

Полный список таблиц, полей, ограничений и индексов остаётся в разделе 5.

## 20. Известные ограничения реализации

- Нет активный dispatch Kafka производитель событий.
- Saga зависит от компенсирующие действия/idempotency.
- Recovery stuck/expired операции нужно operationally тестировать.

---

[К индексу сервисов](README.md) · [Индекс бизнес-логики](../reference/business-logic-index.md) · [Владение данными](../reference/data-ownership.md)

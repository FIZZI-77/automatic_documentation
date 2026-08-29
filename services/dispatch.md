# Dispatch Service — Подробное устройство

> **Источник истины:** `test` @ `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Страница сверена с текущими моделями, сервисной логикой, репозиториями данных, миграциями и фактической конфигурацией зависимостей при запуске.


## Структура исходного кода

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

## 1. Назначение и зона ответственности

Dispatch Service — **process manager/orchestrator**. Его задача — безопасно согласовать четыре независимых доменные контексты и получить один business outcome: назначенная на ticket brigade с route.

Он не владеет:
- ticket жизненный цикл;
- brigade aggregate;
- current coordinates;
- route calculation.

Он владеет только состоянием самого dispatch process.

Синхронные зависимости:

```text
Dispatch -> Ticket
Dispatch -> Brigade
Dispatch -> Location
Dispatch -> Routing
```

## 2. Зачем нужен отдельный Dispatch Service

Без отдельного orchestrator логика assignment была бы размазана между Ticket, Brigade и Gateway:

```text
Gateway chooses brigade?
Ticket calls Routing?
Brigade changes Ticket?
```

Текущая архитектура вместо этого создаёт explicit process state и Компенсация logic.

## 3. машиной состояний

```flowchart-diagram
typeface clean
Pending [label: PENDING, color: blue]
Reserved [label: RESERVED, color: purple]
Confirming [label: CONFIRMING, color: orange]
Assigned [label: ASSIGNED, color: green]
Failed [label: FAILED, color: red]
Cancelled [label: CANCELLED, color: gray]
Expired [label: EXPIRED, color: gray]
Pending > Reserved: reserve brigade
Reserved > Confirming: begin confirm
Confirming > Assigned: ticket assigned
Pending > Cancelled
Reserved > Cancelled
Pending > Expired: TTL
Reserved > Expired: TTL/recovery
Pending > Failed
Reserved > Failed
Confirming > Failed: compensation
```


`version` используется как optimistic concurrency control. `ConfirmInput`/`CancelInput` требуют `ExpectedVersion`, поэтому два параллельных caller-а не должны одновременно завершить одну reservation.

## 4. Модель данных

```entity-relationship-diagram
notation crows-feet
typeface clean
dispatch_operations [icon: git-branch, color: blue] {
  id uuid pk
  ticket_id uuid
  brigade_id uuid
  route_id uuid
  mode varchar
  status varchar
  version int
  requested_by uuid
  failure_reason text
  expires_at timestamptz
  created_at timestamptz
  updated_at timestamptz
}
```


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
| `failure_reason` | `TEXT` | NULL | Причина terminal FAILED. |
| `expires_at` | `TIMESTAMPTZ` | NOT NULL | TTL reservation/operation. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и политик хранения и типовых запросов. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- Partial UNIQUE `ticket_id WHERE status IN(PENDING,RESERVED,CONFIRMING)` — один open dispatch process на ticket.
- Partial UNIQUE `brigade_id WHERE status IN(RESERVED,CONFIRMING)` — одна active reservation на brigade.
- `(status,expires_at)` — expiry/recovery scanner.


## 5. Методы сервиса

| Метод | Назначение | Внешние вызовы |
| --- | --- | --- |
| `Preview` | Формирует ranked candidates без reservation. | Ticket → Brigade → Location → Routing. |
| `Reserve` | Резервирует выбранную brigade на TTL. | Ticket validation, Brigade capability + status BUSY, DB operation. |
| `AutoDispatch` | Preview + перебор reachable candidates + Reserve + Confirm. | Все четыре downstream services. |
| `Confirm` | Создаёт route и фиксирует Ticket assignment. | Ticket, Location, Routing, PostgreSQL; Компенсация Brigade/Routing. |
| `Get` | Получает одну dispatch operation. | PostgreSQL. |
| `List` | Фильтрует operations. | PostgreSQL. |
| `Cancel` | Отменяет PENDING/RESERVED operation и освобождает brigade. | PostgreSQL + Brigade. |


## 6. Процесс Preview

```sequence-diagram
typeface clean
autoNumber on
Client [icon: user] > Gateway [icon: gateway]: POST /dispatch/preview
Gateway > Dispatch [icon: server]: Preview(ticket_id, skills, limit)
Dispatch > Ticket [icon: ticket]: GetTicket
Ticket > Dispatch: NEW ticket + destination
Dispatch > Brigade [icon: users]: GetAvailableBrigades(department,skills,point)
Brigade > Dispatch: candidate brigade IDs
Dispatch > Location [icon: map-pin]: GetCurrentLocations(candidate IDs)
Location > Dispatch: fresh positions
Dispatch > Routing [icon: route]: RankCandidates(destination, positions)
Routing > Dispatch: ranked ETA/distance
Dispatch > Gateway: candidates
Gateway > Client: preview
```


Preview сознательно не меняет state других сервисов. Это read/compute phase:
1. ticket должен быть NEW;
2. Brigade отдаёт eligible candidates;
3. Location фильтрует candidates без fresh телеметрия;
4. Routing считает дорожный ETA;
5. Dispatch возвращает ranked result.

## 7. Резервирование

Manual Reserve:
1. создаёт `dispatch_operations`;
2. повторно проверяет Ticket;
3. вызывает `CheckBrigadeCanHandleTicket`;
4. переводит Brigade в BUSY;
5. атомарно ставит operation в RESERVED.

TTL ограничен кодом:

```text
minimum 15 seconds
maximum 15 minutes
```

Это защищает от вечной reservation при исчезнувшем dispatcher client.

## 8. Confirm и компенсирующие действия

```sequence-diagram
typeface clean
autoNumber on
Client > Gateway: Confirm reservation
Gateway > Dispatch: Confirm(operation_id, expected_version)
Dispatch > PostgreSQL [icon: postgresql]: Load operation
Dispatch > Ticket: GetTicket and require NEW
Dispatch > Location: GetCurrentLocation(brigade)
Dispatch > Routing: CreateRoute
Routing > Dispatch: route_id
Dispatch > PostgreSQL: BeginConfirm(version CAS)
Dispatch > Ticket: AssignBrigade
alt [label: assignment succeeds] {
  Ticket > Dispatch: ASSIGNED ticket
  Dispatch > PostgreSQL: FinishConfirm -> ASSIGNED
  Dispatch > Gateway: operation
}
else [label: any downstream step fails] {
  Dispatch > Routing: cancel route if created
  Dispatch > Brigade: SetBrigadeStatus(AVAILABLE)
  Dispatch > PostgreSQL: SetFailed(reason)
  Dispatch > Gateway: error
}
```


Это **orchestration saga-like flow без distributed transaction**.

Поскольку PostgreSQL databases разных сервисов нельзя объединить в одну ACID transaction, Dispatch выполняет compensating actions:
- отменяет уже созданный route;
- возвращает brigade в AVAILABLE;
- фиксирует failure reason.

## 9. Автоматическое назначение

Auto mode:
1. вызывает Preview;
2. проходит candidates по rank;
3. игнорирует unreachable;
4. пытается reserve;
5. при конфликте пробует следующую brigade;
6. первую успешную reservation сразу Confirm;
7. если candidates закончились — operation FAILED.

Это корректная стратегия при racing dispatchers: candidate, который был available на Preview, может стать busy до Reserve.

## 10. Ограничения БД и логика сервиса

Сервисная проверка alone недостаточна из-за races. Поэтому DB содержит:
- one-open-operation-per-ticket;
- one-reserved-operation-per-brigade.

Эти partial unique indexes являются последним concurrency guard.

## 11. Использование Kafka

Текущий `Dispatch_Service/src/cmd/server/main.go` не подключает Производитель событий Kafka/outbox.

При этом `dispatch.events.v1` упоминается в integration config Notification Service. Поэтому:
- topic contract существует;
- active производитель в текущем runtime не подтверждён.

Документация/диаграммы не должны показывать Dispatch как гарантированного Производитель событий Kafka до появления wiring.

## 12. Сценарии отказов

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

## 13. Связанные разделы

- [Ticket](ticket.md)
- [Brigade](brigade.md)
- [Location](location.md)
- [Routing](routing.md)
- [Согласованность данных и обработка отказов](../operations/consistency-failure-handling.md)


---

## Исходники диаграмм

Эти же диаграммы сохранены отдельно в `.eraserdiagram`, чтобы их можно было редактировать как diagram-as-code:

- [`dispatch-erd.eraserdiagram`](../diagrams/dispatch-erd.eraserdiagram)
- [`dispatch-flow.eraserdiagram`](../diagrams/dispatch-flow.eraserdiagram)
- [`dispatch-sequence-2.eraserdiagram`](../diagrams/dispatch-sequence-2.eraserdiagram)
- [`dispatch-sequence.eraserdiagram`](../diagrams/dispatch-sequence.eraserdiagram)

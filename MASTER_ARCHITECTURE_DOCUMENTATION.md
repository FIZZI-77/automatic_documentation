# Automatic System — Продакшен-архитектура и документация

> Документ подготовлен для размещения в **Eraser** рядом с итоговой Kubernetes architecture diagram.  
> Источник истины: ветка `test` репозитория `FIZZI-77/automatic_system`.  
> Сверено с application bootstrap, API Gateway Маршруты, Kafka фоновые обработчики/outbox, `docker-compose.yml`, `runtime.env.example`, `k8s/base`, `k8s/overlays/prod`, `k8s/mesh`, observability и CI/CD.  
> коммит, использованный при разборе: `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`.

---

# 1. Краткое описание системы

Automatic System — распределённая микросервисная платформа для управления городскими заявками, работниками и бригадами, диспетчеризацией, геопозиционированием, маршрутами, SLA, файлами, уведомлениями, аудитом, аналитикой, отчётами и объектами городской инфраструктуры.

Основная серверная часть написана на **Go**. Внешний API предоставляется через **API Gateway**, принимающий HTTP/REST и вызывающий внутренние **gRPC/Protobuf** сервисы.

Продакшен-архитектура разделена на две принципиальные области:

- **Сетка прикладных сервисов** — Frontend, API Gateway и Go-сервисы без локального состояния с sidecar-контейнерами Istio и строгий mTLS.
- **Инфраструктура с состоянием** — PostgreSQL/Patroni, Citus, PgBouncer, Kafka KRaft, Redis, MinIO, ClickHouse и Valhalla. Компоненты с состоянием намеренно находятся вне Istio mesh.

Система сочетает:
- синхронные вызовы gRPC;
- асинхронные события Kafka;
- Transactional Outbox;
- PostgreSQL/PostGIS;
- Redis;
- ClickHouse;
- S3-совместимое объектное хранилище;
- трассировка и метрики OpenTelemetry;
- Prometheus/Grafana;
- централизованный сбор логов.

Главный архитектурный принцип: **каждый сервис владеет собственными данными и бизнес-правилами**. Межсервисные UUID являются логическими ссылками, а не внешними ключами между базами разных сервисов.

---

# 2. Общий поток выполнения

```text
Пользователь / браузер
      |
      v
Istio Ingress Gateway
      |
      +--------------------> Frontend
      |
      v
API Gateway
      |
      | HTTP REST -> gRPC
      v
Go-микросервисы
      |
      +------ синхронные зависимости gRPC
      |
      +------ PostgreSQL / Redis / MinIO / ClickHouse / Valhalla
      |
      +------ транзакционный outbox / event relay
                    |
                    v
                  Kafka
                    |
                    v
          асинхронные потребители
```

Основное пространство имён Kubernetes:

```text
automatic-system
```

Production overlay включает:

```text
istio-injection=enabled
```

для пространства имён, после чего с состоянием Deployments/StatefulSets явно патчатся:

```text
sidecar.istio.io/inject=false
```

---

# 3. Ingress и пограничный слой

Istio манифесты ingress расположены в:

```text
k8s/mesh/ingress
```

Gateway принимает:
- HTTP :80;
- HTTPS :443;
- HTTP перенаправляется на HTTPS.

Для локальная service mesh определены:

```text
https://city.localhost
https://api.city.localhost
```

Маршруты:

```text
city.localhost
 -> frontend:3000

api.city.localhost
 -> api-gateway:8081
```

Browser -> ingress использует TLS и HTTP/2 через ALPN.  
Ingress -> API Gateway использует h2c.  
Ingress -> Frontend остаётся HTTP/1.1.

Важно: `k8s/overlays/prod/kustomization.yaml` включает mesh политики, но **не включает `k8s/mesh/ingress` напрямую**. Поэтому Istio установка и настройка ingress являются отдельным отдельный шаг развёртывания платформы.

---

# 4. API Gateway

API Gateway — внешний прикладной шлюз и единая точка доступа к серверная часть.

Он отвечает за:
- HTTP/REST;
- JWT validation;
- контекст инициатора;
- request ID;
- метаданные идемпотентности;
- Redis ограничение частоты запросов;
- CORS;
- gRPC-клиенты;
- нормализация ошибок;
- журналирование запросов;
- HTTP DTO <-> protobuf mapping.

Gateway не должен владеть доменные данные или переносить к себе бизнес-логику сервисов.

Порт приложения:

```text
8081
```

Gateway поддерживает HTTP/1.1 и h2c.

## gRPC-клиенты

| Service | порт |
|---|---:|
| Auth | 50051 |
| Ticket | 50052 |
| Department | 50053 |
| Brigade | 50054 |
| Profile | 50055 |
| Location | 50056 |
| Routing | 50057 |
| Dispatch | 50058 |
| File | 50059 |
| SLA | 50060 |
| Notification | 50061 |
| Audit | 50062 |
| Analytics | 50063 |
| Report | 50064 |
| Asset | 50065 |

Цепочка клиентских перехватчики включает:
- OpenTelemetry;
- передача request-id;
- передача ключа идемпотентности;
- повторная попытка перехватчик для временный failures.

## ограничение частоты запросов

Общее ограничение:

```text
300 requests/minute
burst 100
```

Публичные методы Auth:

```text
20 requests/minute
burst 10
```

Защищённые методы Auth:

```text
30 requests/minute
burst 10
```

Эндпоинты проверки состояния исключены из общий ограничитель:

```text
GET /health
GET /livez
GET /readyz
```

## JWT

Gateway проверяет access JWT локально открытый RSA-ключ.

Issuer:

```text
auth-jwt
```

Audience:

```text
api-gateway
```

User ID и роли для защищённых операций должны поступать из проверенного контекст проверенного токена, а не считаться доверенными значениями тело запроса.

---

# 5. Каталог сервисов

| Сервис | Назначение | Хранилище | Синхронные зависимости | Роль в Kafka |
|---|---|---|---|---|
| Auth | Идентификация, JWT, сессии | PostgreSQL | — | производитель |
| Profile | Пользовательские и рабочие профили, сертификаты, эффективные навыки | PostgreSQL | Auth, Department | производитель |
| Department | Реестр подразделений | PostgreSQL | — | производитель |
| Brigade | Бригады, участники, навыки, расписания и зоны | PostgreSQL | Department, Profile | производитель + потребитель |
| Ticket | Жизненный цикл заявок и категории | PostgreSQL/Citus | — | производитель + потребитель |
| Location | Текущие позиции, история и геозоны | Redis + PostgreSQL/PostGIS | — | производитель |
| Routing | Маршруты, ETA, ранжирование | PostgreSQL + Valhalla | Valhalla HTTP | производитель + потребитель |
| Dispatch | Выбор бригады и оркестрация назначения | PostgreSQL | Ticket, Brigade, Location, Routing | нет активного производителя |
| File | Метаданные файлов и жизненный цикл объектов | PostgreSQL + MinIO | — | Kafka не используется |
| SLA | SLA правила и сроки | PostgreSQL | — | потребитель + производитель |
| Notification | Надёжно сохраняемые уведомления + оперативная рассылка | PostgreSQL + Redis | SMTP/FCM | потребитель |
| Audit | Неизменяемая модель аудита | PostgreSQL | — | потребитель |
| Analytics | Аналитическая модель для чтения | ClickHouse | — | потребитель |
| Report | Асинхронное формирование PDF/XLSX/CSV | PostgreSQL | Analytics, File | потребитель + производитель |
| Asset | Реестр инфраструктурных объектов и модель риска отказа | PostgreSQL/PostGIS | — | производитель |

---

# 6. Фактический граф синхронных зависимостей

Текущий код подтверждает только следующие прямые межсервисные зависимости.

```text
Profile
  -> Auth
  -> Department

Brigade
  -> Department
  -> Profile

Dispatch
  -> Ticket
  -> Brigade
  -> Location
  -> Routing

Report
  -> Analytics
  -> File
```

Устаревшие связи, которые **не должны** изображаться как текущие sync gRPC:

```text
Ticket -> Department
Ticket -> Brigade

Routing -> Location
Routing -> Brigade
```

Логическая зависимость может существовать через UUID, проекции и Kafka, но это не прямой gRPC-вызов.

---

# 7. Auth Service

Auth — основной источник данных для identity/security.

Владеет:
- users;
- пароль хеши;
- роли;
- сессии;
- access token issuance;
- refresh tokens;
- email подтверждение;
- пароль сброс.

Access token:
- JWT;
- RSA signature;
- short-lived;
- не хранится в DB.

Refresh token:
- long-lived;
- в DB хранится только хеш;
- связан с session;
- используется rotation.

Login flow:

```text
учётные данные
 -> bcrypt verification
 -> create session
 -> load roles
 -> issue access JWT
 -> issue refresh token
 -> persist refresh hash
```

Refresh:

```text
refresh token
 -> hash lookup
 -> session validation
 -> rotate refresh token
 -> issue new access JWT
```

пароль сброс:
- one-time token хранится как хеш;
- после успешного сброс отзываются все sessions и refresh tokens.

JWT private key хранится только в Auth. Gateway использует public key/JWKS.

Производитель событий Kafka:

```text
auth.events.v1
```

через Transactional Outbox.

---

# 8. Profile Service

Profile разделяет две модели.

## UserProfile
- полное имя;
- phone;
- avatar file ID;
- предпочтительный контактный метод.

## WorkProfile
- user profile;
- department;
- сотрудник номер;
- position;
- рабочий status.

Statuses:

```text
ACTIVE
INACTIVE
ON_SHIFT
OFF_SHIFT
SUSPENDED
```

Profile также управляет:
- certification types;
- фоновый обработчик certifications;
- certification подтверждение/отклонение/отзыв;
- назначения навыков;
- effective фоновый обработчик skills.

Каталог skills принадлежит Brigade Service.

Синхронные зависимости:

```text
Profile -> Auth
Profile -> Department
```

Выходные события Kafka:

```text
profiles.events.v1
```

Brigade поддерживает локальную проекция этих events.

---

# 9. Department Service

Department является основной источник данных для организационный departments.

Statuses:

```text
ACTIVE
INACTIVE
ARCHIVED
```

Другие сервисы хранят `department_id` как Логическая ссылка.

Cross-service FK не используются.

Основные операции:
- create;
- get;
- list;
- update;
- архив/delete semantics.

Mutation rules находятся внутри service layer.

Kafka:

```text
departments.events.v1
```

---

# 10. Brigade Service

Brigade владеет:
- brigade aggregate;
- участники;
- member роли;
- member availability;
- skills каталог;
- brigade skills;
- schedules;
- service zones;
- status history.

Brigade statuses:

```text
ACTIVE
INACTIVE
AVAILABLE
BUSY
ON_ROUTE
ON_SITE
OFFLINE
ARCHIVED
```

Member роли:

```text
LEAD
DRIVER
TECHNICIAN
TRAINEE
```

Ключевые Dispatch-facing methods:

```text
GetAvailableBrigades
CheckBrigadeCanHandleTicket
SetBrigadeStatus
```

`CheckBrigadeCanHandleTicket` учитывает:
- department;
- availability/status;
- service zone;
- обязательный skills;
- обязательный member роли.

Sync:

```text
Brigade -> Department
Brigade -> Profile
```

Kafka consumes:

```text
profiles.events.v1
routing.events.v1
tickets.events.v1
```

потребитель группы включают:

```text
brigade-profile-projection-v1
brigade-routing-projection-v1
brigade-ticket-lifecycle-v1
```

Производитель событий Kafka:

```text
brigades.events.v1
```

---

# 11. Ticket Service

Ticket владеет жизненный цикл заявок.

Statuses:

```text
NEW
ASSIGNED
IN_PROGRESS
DONE
CANCELED
```

Priorities:

```text
LOW
MEDIUM
HIGH
EMERGENCY
```

Основные данные:
- department;
- категория;
- creator;
- assigned brigade;
- адрес;
- coordinates;
- priority;
- жизненный цикл timestamps.

Каждый переход состояния должен писать:

```text
TicketStatusHistory
```

Ticket persistently выполняет `AssignBrigade`, но выбор бригады и reservation orchestration принадлежат Dispatch.

Производитель событий Kafka:

```text
tickets.events.v1
```

Потребители Kafka:

```text
routing.events.v1
reports.events.v1
```

---

# 12. Dispatch Service

Dispatch — orchestration service назначения бригад.

Основные операции:

```text
Preview
Reserve
Confirm
AutoDispatch
Get
List
Cancel
```

## Preview

```text
Dispatch
 -> Ticket.GetTicket
 -> Brigade.GetAvailableBrigades
 -> Location.GetCurrentLocations
 -> Routing.RankCandidates
```

Результат:
- brigade ID;
- расстояние;
- ETA;
- достижимость;
- текущая позиция.

## Reserve

```text
Dispatch
 -> Brigade.CheckBrigadeCanHandleTicket
 -> Brigade.SetBrigadeStatus(BUSY)
 -> persist reservation
```

TTL ограничен диапазоном:

```text
15 seconds .. 15 minutes
```

## Confirm

```text
Dispatch
 -> Ticket.GetTicket
 -> Location.GetCurrentLocation
 -> Routing.CreateRoute
 -> Ticket.AssignBrigade
```

При failure выполняется Компенсация:
- отменить маршрут;
- освободить бригаду;
- mark operation failed.

## AutoDispatch

```text
Preview
 -> iterate reachable candidates
 -> reserve
 -> confirm first successful candidate
```

Current Dispatch bootstrap **не подключает Производитель событий Kafka/outbox**.

topic `dispatch.events.v1` существует в integration конфигурация и Notification на него подписан, но active Dispatch производитель текущим кодом не подтверждён.

---

# 13. Location Service

Location — гибридный сервис: оперативное состояние хранится отдельно от исторических геоданных.

Current оперативное состояние:

```text
Redis
```

исторический state:

```text
PostgreSQL/PostGIS
```

телеметрия точка подключения:

```text
POST /v1/positions
```

При включённом key:

```text
X-Transponder-Key
```

Position events дедуплицируются по `event_id`.

`sequence` защищает от с нарушенным порядком updates.

Redis layout включает:

```text
location:brigade:<uuid>
location:device:<id>:brigade
location:vehicle:<uuid>:brigade
locations:brigades:geo
locations:signal:last_seen
locations:events
```

сигнал statuses:

```text
ONLINE
STALE
OFFLINE
```

При переходе в OFFLINE создаётся `BrigadeSignalLost`.

Это событие сначала атомарно записывается в:

```text
Redis Stream locations:events
```

а relay публикует его в:

```text
locations.events.v1
```

после чего выполняет:

```text
XACK
XDEL
```

Важно: текущая реализация не публикует каждую GPS точка в Kafka — публикуется событие потери сигнала.

History writer пакетно пишет PostGIS через `pgx.CopyFrom`.

---

# 14. Routing Service

Routing отвечает за:
- дорожный Маршруты;
- ETA;
- расстояние матрица;
- candidate ранжирование;
- сохранённый route жизненный цикл.

External engine:

```text
Routing -> Valhalla
```

вызов Valhallas:

```text
POST /route
POST /sources_to_targets
```

Поддерживается грузовой транспорт расчёт стоимости маршрута.

Route status:

```text
PLANNED -> ACTIVE -> COMPLETED
    \         \
     \         -> CANCELLED
      -> CANCELLED
```

Routing **не назначает brigade**. Это Назначение и зона ответственности Dispatch.

Kafka:

```text
consume: tickets.events.v1
produce: routing.events.v1
```

---

# 15. File Service

File хранит:

```text
metadata -> PostgreSQL
binary objects -> MinIO/S3
```

Бинарные данные не проходят через gRPC.

загрузка flow:

```text
CreateUpload
 -> presigned URL
 -> client PUT directly to object storage
 -> ConfirmUpload
 -> LinkFile
```

скачивание:

```text
GetDownloadURL -> presigned URL
```

Максимальный размер файла:

```text
25 MiB
```

Типы включают JPEG, PNG, WebP, PDF, CSV, XLSX.

**Текущая реализация:** File Service не использует Kafka и outbox.


---

# 16. SLA Service

SLA consumes:

```text
tickets.events.v1
```

и рассчитывает response/resolution deadlines.

Rule matching учитывает:
- department;
- категория;
- priority.

Unset fields работают как wildcards.

SLA хранит:
- rules;
- текущее состояние SLA;
- history;
- inbox;
- outbox.

Deadline scanner безопасен для concurrent replicas через:

```text
FOR UPDATE SKIP LOCKED
```

Выходные события Kafka:

```text
sla.events.v1
```

---

# 17. Notification Service

Notification — Надёжно сохраняемые уведомления subsystem.

Источник истины:

```text
PostgreSQL
```

оперативная рассылка:

```text
Redis Pub/Sub
```

Channels:
- in-app;
- WebSocket;
- FCM;
- SMTP;
- pluggable SMS.

Failed delivery использует exponential backoff.

После 8 неудачных попыток delivery становится:

```text
DEAD
```

FCM использует HTTP v1 API.

WebSocket точка подключения на Gateway:

```text
GET /notifications/ws
```

После повторного подключения client должен читать надёжно сохраняемый notifications из PostgreSQL.

Current Kafka подписка набор включает:

```text
tickets.events.v1
sla.events.v1
dispatch.events.v1
departments.events.v1
brigades.events.v1
locations.events.v1
routing.events.v1
files.events.v1
reports.events.v1
```

Architectural caveat:
- `dispatch.events.v1` topic подготовлен, но current Dispatch производитель не найден;
- File README прямо указывает, что File Kafka не использует.

---

# 18. Audit Service

Audit формирует только добавление audit trail.

Flow:

```text
Kafka
 -> Audit Service
 -> PostgreSQL
```

Сервис:
- независимо consumes доменные события;
- устраняет дубликаты по topic + event ID;
- не находится в business путь записи;
- предоставляет gRPC-запросы только для чтения;
- ориентирован на admin/dispatcher access.

---

# 19. Analytics Service

Analytics — Kafka-driven ClickHouse модель для чтения.

Flow:

```text
Kafka
 -> Analytics
 -> ClickHouse
```

модель для чтения содержит агрегаты для:
- ticket volumes;
- жизненный цикл durations;
- SLA breaches;
- breakdowns;
- asset summary.

Analytics работает только на чтение и не участвует в транзакционном бизнес-процессе.

Replay возможен созданием нового Потребитель Kafka группа.

## Текущее ограничение продакшен-среды

Current K8s topology не подтверждает полноценный ClickHouse HA cluster.

Analytics README рекомендует при реальной production нагрузка:
- ClickHouse Keeper;
- реплицированный local tables;
- распределённый query tables;
- минимум 2 шарды × 2 replicas.

Это будущее hardening, а не current реализованный HA topology.

---

# 20. Report Service

Report асинхронно генерирует:

```text
PDF
XLSX
CSV
```

PostgreSQL хранит:
- задания формирования отчётов;
- filters;
- state;
- сформированный file ID;
- outbox.

машиной состояний:

```text
PENDING -> PROCESSING -> COMPLETED
                  \
                   -> FAILED
```

Pending report можно cancel.

Failed report можно повторная попытка.

фоновый обработчик использует:

```text
FOR UPDATE SKIP LOCKED
```

что позволяет безопасно запускать несколько Report replicas.

Generation flow:

```text
Report job
 -> Analytics Service
 -> generator
 -> File Service
 -> MinIO/S3
 -> mark COMPLETED
```

Синхронные зависимости:

```text
Report -> Analytics
Report -> File
```

Kafka:

```text
consume: tickets.events.v1
produce: reports.events.v1
```

Ticket consumes report result events.

---

# 21. Asset Service

Asset — Реестр объектов городской infrastructure.

Владеет:
- asset cards;
- geometry;
- statuses;
- incidents;
- repairs;
- inspections;
- Обслуживание plans;
- прогнозы риска отказа прогнозы.

Хранилище:

```text
PostgreSQL/PostGIS
```

Поддерживает географический nearby search.

Риск model учитывает:
- Критичность объекта;
- установка возраст;
- нормативный срок службы;
- incidents in 90 days;
- repeat failures;
- Просроченный осмотр;
- Последняя оценка технического состояния score.

Риск levels:

```text
LOW
MEDIUM
HIGH
CRITICAL
```

Prediction содержит:
- Риск score;
- probability;
- explaining factors;
- recommended action.

Выходные события Kafka:

```text
assets.events.v1
```

через Transactional Outbox.

---

# 22. Архитектура Kafka

Kafka работает в:

```text
KRaft mode
```

без ZooKeeper.

Topology:

```text
3 brokers/controllers
```

брокер defaults:

```text
default replication factor = 3
min.insync.replicas = 2
offsets replication factor = 3
transaction state log replication factor = 3
```

Основные domain topics:

```text
auth.events.v1
profiles.events.v1
departments.events.v1
brigades.events.v1
tickets.events.v1
routing.events.v1
locations.events.v1
sla.events.v1
notifications.events.v1
reports.events.v1
assets.events.v1
```

Integration/конфигурация также содержит:

```text
dispatch.events.v1
files.events.v1
```

но active производители текущим кодом не подтверждены.

повторная попытка/DLQ создаются для:

```text
profiles.events.v1
tickets.events.v1
routing.events.v1
```

в формате:

```text
<topic>.retry
<topic>.dlq
```

## Активные производители

```text
Auth
Profile
Department
Brigade
Ticket
Location
Routing
SLA
Report
Asset
```

## Активные и настроенные потребители

| потребитель | topics / source |
|---|---|
| Brigade | profiles, routing, tickets |
| Routing | tickets |
| Ticket | routing, reports |
| SLA | tickets |
| Report | tickets |
| Notification | configured domain набор |
| Analytics | `KAFKA_TOPICS` |
| Audit | `KAFKA_TOPICS` |

---

# 23. Транзакционный Outbox

Основной event publication pattern:

```text
BEGIN
  update domain state
  insert outbox_events
COMMIT

Outbox Relay
  -> read pending outbox
  -> publish Kafka
  -> mark delivered
```

Transactional Outbox подтверждён для:
- Auth;
- Profile;
- Department;
- Brigade;
- Ticket;
- Routing;
- SLA;
- Report;
- Asset.

Это устраняет классический dual-write между PostgreSQL коммит и Kafka publish.

Location использует другой надёжно сохраняемый relay:

```text
Redis Stream -> Kafka
```

для событие потери сигнала.

File Текущая реализация Kafka/outbox не использует.

---

# 24. PostgreSQL Platform

Production overlay вводит единую HA-платформу PostgreSQL.

Topology:

```text
postgres-platform
replicas: 3
```

Patroni обеспечивает лидер выбор и репликация.

Services:

```text
postgres-platform-nodes
postgres-platform-primary
postgres-platform-replicas
```

под anti-affinity размещает Patroni участники на разных Kubernetes узлы.

## Владение базами данных

Platform cluster обслуживает логические базы данных следующих services:

- Auth;
- Department;
- Profile;
- Brigade;
- Location;
- Routing;
- Dispatch;
- File;
- SLA;
- Notification;
- Audit;
- Report;
- Asset.

Каждый service сохраняет логическое владение своей database.

Production отдельный base Postgres StatefulSets патчатся в:

```text
replicas: 0
```

чтобы не конкурировать с HA platform.

## Текущие базовые ресурсы Patroni

```text
requests:
  cpu: 500m
  memory: 2Gi

limits:
  cpu: 4
  memory: 8Gi
```

Platform PVC:

```text
200Gi
ReadWriteOnce
storageClass: standard-rwo
```

политика сохранения PVC:

```text
whenDeleted: Retain
whenScaled: Retain
```

---

# 25. PgBouncer

Клиенты БД проходят через PgBouncer.

логический точки подключения:

```text
pgbouncer-platform-primary
pgbouncer-platform-replicas

pgbouncer-ticket-primary
pgbouncer-ticket-replicas
```

Purpose:
- пулинг соединений;
- control of рост числа подключений к БД;
- разделение записи и чтения.

Primary точка подключения используется для writes.

Replica точка подключения используется сервисами с отдельный read пул.

---

# 26. База данных Ticket Service на Citus

Ticket вынесен в распределённую топологию PostgreSQL.

координатор:

```text
Citus group 0
Patroni replicas: 3
```

фоновый обработчик группа 1:

```text
Citus group 1
Patroni replicas: 2
```

фоновый обработчик группа 2:

```text
Citus group 2
Patroni replicas: 2
```

Flow:

```text
Ticket
 -> PgBouncer Ticket
 -> Citus Coordinator
    -> Worker Group 1
    -> Worker Group 2
```

Base Citus StatefulSet PVC:

```text
100Gi
```

per группа template.

координатор/фоновый обработчик поды используют Patroni API и postgres-exporter.

---

# 27. Архитектура Redis

Redis используется для разных эксплуатационных задач.

## Gateway Redis

```text
API Gateway -> Redis
```

Purpose:

```text
rate limiting
```

## Notification Redis

```text
Notification -> Redis
```

Purpose:

```text
live Pub/Sub fan-out
```

PostgreSQL остаётся надёжный источник уведомлений.

## Location Redis HA

Topology:

```text
1 master
2 replicas
3 Sentinel
```

Purpose:
- последние позиции;
- географический-индекс;
- состояние sequence;
- состояние сигнала;
- текущее оперативное состояние;
- Redis Stream для доставки событий потери сигнала.

---

# 28. MinIO

MinIO — S3-совместимое объектное хранилище.

потребители:

```text
File Service
pgBackRest
```

Сценарии использования:
- attachments;
- user файлы;
- сформированные отчёты;
- резервные копии PostgreSQL.

Production Хранилище базовый набор:

```text
100Gi
```

Текущая топология репозитория не подтверждает распределённую HA-конфигурацию MinIO.

Поэтому MinIO — отдельная отдельная задача обеспечения высокой доступности.

---

# 29. Резервное копирование и восстановление PostgreSQL

PostgreSQL HA образ использует:

```text
pgBackRest
```

Repository:

```text
S3 / MinIO
```

Bucket:

```text
postgres-backups
```

Features:
- zstd сжатие;
- асинхронное архивирование WAL;
- настройки срока хранения.

Platform backup CronJob:

```text
17 1 * * *
```

Concurrency:

```text
Forbid
```

Ежедневная задача выполняет дифференциальную резервную копию.

манифесты также содержат:
- инициализация bucket для резервных копий;
- инициализация механизма резервного копирования;
- Ticket/Citus задачи резервного копирования.

Эксплуатационное требование:

**backup считается рабочим только после проверенного проверочное восстановление.**

---

# 30. Service Mesh на Istio

пространство имён-уровня пространства имён PeerAuthentication:

```text
mtls.mode = STRICT
```

Прикладные workloads находятся внутри mesh.

Инфраструктура с состоянием — вне mesh.

## Явные правила для инфраструктуры без Istio TLS

DestinationRules отключают Istio TLS для:
- PgBouncer platform;
- PgBouncer ticket;
- MinIO;
- Gateway Redis;
- Location Redis;
- Location Sentinel;
- Notification Redis.

Это намеренное архитектурное решение: нативные протоколы с состоянием-компонентов не помещаются под wildcard `ISTIO_MUTUAL`.

## Базовые ограничения пула соединений приложений

```text
TCP connect timeout: 3s
max TCP connections: 100

HTTP/2 max requests: 1000
max requests per connection: 100
max retries: 3
```

## Текущее состояние авторизации в mesh

Current Istio AuthorizationPolicy работает в:

```text
AUDIT
```

для выявление неаутентифицированного межсервисного трафика.

Принудительное применение отложен, потому что workloads пока не имеют уникальные per-service Kubernetes ServiceAccounts.

Для корректного SPIFFE-based Принудительное применение нужны отдельные идентификаторы сервисов.

## Принцип повторных попыток

Операции записи бизнес-данных нельзя безусловно повторная попытка-ить на mesh уровне.

В сценарий canary-развёртывания повторные попытки ограничены Эндпоинты проверки состояния, потому что idempotency бизнес-операции нельзя предполагать автоматически.

---

# 31. Сетевая безопасность

Production-манифесты сетевых политик включают:
- default-deny ingress;
- default-deny egress;
- сегментированные правила внутреннего взаимодействия;
- API Gateway ingress;
- разрешения на сбор метрик.

Base также имеет:
- default-deny-ingress;
- allow-internal-ingress;
- allow-api-gateway-ingress.

Граница безопасности состоит из двух слоёв:

```text
Kubernetes NetworkPolicy
+
Istio mTLS / policies
```

---

# 32. Безопасность workloads в Kubernetes

Base манифесты используют настройки усиления безопасности для production:
- явный ресурс requests/лимиты;
- RuntimeDefault seccomp;
- отключённые Linux capabilities;
- запрет повышения привилегий;
- отключение ServiceAccount token там, где он не нужен;
- готовность/работоспособность/запуск проверки;
- пошаговое обновление поды;
- политика сохранения PVC;
- ограничения времени выполнения Job и TTL.

Patroni намеренно имеет Kubernetes ServiceAccount token, потому что использует Kubernetes как механизм DCS и обнаружения участников.

---

# 33. Высокая доступность

## API Gateway

Production:

```text
replicas = 2
```

HPA:

```text
minReplicas: 2
maxReplicas: 6

CPU target: 70%
memory target: 80%
```

Стабилизация при масштабировании вверх:

```text
30s
```

Стабилизация при масштабировании вниз:

```text
300s
```

PDB:

```text
minAvailable: 1
```

Распределение поды по топологии:

```text
topologyKey: kubernetes.io/hostname
maxSkew: 1
```

## Остальные прикладные сервисы

Prod overlay не задаёт аналогичный HPA/PDB базовый набор для всех серверная часть services.

Они наследуют базовое количество replicas.

То есть текущая HA-конфигурация без состояния-сервисов наиболее полно реализован для API Gateway.

## Kafka

```text
3 KRaft brokers
RF=3
min ISR=2
```

Production добавляет Kafka PDB.

## Redis

Location Redis использует репликация + Sentinel.

Production добавляет PDB для кворум Sentinel.

## PostgreSQL

Platform:

```text
Patroni x3
```

Ticket:

```text
Coordinator x3
Worker Group 1 x2
Worker Group 2 x2
```


---

# 34. Наблюдаемость

Все серверная часть services и API Gateway инициализируют OpenTelemetry.

OTel Collector принимает:

```text
OTLP gRPC :4317
OTLP HTTP :4318
```

Processors:
- ограничитель памяти;
- атрибуты Kubernetes;
- обогащение ресурсными атрибутами;
- фильтрация spans проверок состояния;
- нормализация зависимостей;
- batching.

Collector формирует:
- метрики на основе spans;
- метрики графа сервисов;
- exemplars.

Health-check spans фильтруются.

Dependency transform выставляет `peer.service` для PostgreSQL и Kafka.

## Jaeger

Traces отправляются в Jaeger через OTLP.

Collector включает очередь отправки и повтор отправки при ошибке.

## Prometheus

Prometheus собирает:
- метрики приложений;
- OTel метрики, производные от трассировок;
- Istio sidecars;
- Istio control plane;
- PostgreSQL exporters;
- Patroni;
- PgBouncer exporter;
- Redis exporter;
- Kafka exporter;
- MinIO;
- ClickHouse;
- kube-state-metrics;
- node-exporter;
- kubelet;
- cAdvisor;
- etcd metrics.

## Grafana

Преднастроенные источники данных:
- Prometheus;
- Jaeger.

Поддерживаются exemplar links metrics -> traces.

## Kiali

Kiali конфигурация существует в:

```text
k8s/mesh/kiali-values.yaml
k8s/mesh/kiali-values-prod.yaml
```

Но Kiali не входит непосредственно в prod Kustomization aggregate и устанавливается отдельно как компонент платформы.

---

# 35. Централизованные логи

Repository содержит манифесты для:

```text
Elasticsearch
Filebeat
Kibana
```

Filebeat читает Kubernetes логи поды:

```text
/var/log/pods/*/*/*.log*
```

и:
- разбирает контейнерные логи;
- декодирует JSON;
- нормализует уровень логирования;
- добавляет Kubernetes metadata;
- удаляет noise от health/metrics;
- отправляет events в Elasticsearch.

Index pattern:

```text
logs-automatic-system-YYYY.MM.dd
```

## Текущее состояние в production

`k8s/base/logging` существует, но `k8s/overlays/prod/kustomization.yaml` его сейчас не включает.

Следовательно ELK — **реализованный компонент репозитория, but отдельный/не входит в текущую продакшен-сборку**.

---

# 36. Ограничения наблюдаемости в production

Current base observability README предупреждает, что хранилище телеметрии ещё не production-retained.

Нужны постоянные хранилища для:
- Prometheus;
- Grafana state;
- Jaeger history.

Кроме того текущие base configs содержат метки локального окружения:

```text
Prometheus environment = local-ha
OTel cluster = automatic-system-local
Filebeat environment = local-ha
```

Если использовать их в prod без patches, метаданные телеметрии будет неверной.

Нужен отдельный отдельный production overlay наблюдаемости.

---

# 37. CI/CD

Workflow:

```text
.github/workflows/ci.yml
```

CI проверки качества для Go:
- `gofmt`;
- `go vet`;
- `go test -race`.

Проверяется:
- Go workspace;
- Docker Compose;
- Kustomize overlays;
- production образ tags;
- сборка всех application образы;
- migrator образы;
- ClickHouse init образ.

Реестр объектов:

```text
ghcr.io/fizzi-77/
```

Immutable tag:

```text
sha-<commit-sha>
```

функциональная ветки среда развёртывания:

```text
development
```

основной/master:

```text
production
```

Deployment выполняется фазами:

```text
1. namespace
2. secrets
3. infrastructure
4. wait infrastructure ready
5. delete/recreate migration Jobs
6. wait migrations Complete
7. deploy applications
8. wait rollout
9. production NetworkPolicy
```

Secrets создаются отдельно:
- runtime-secrets;
- приватный ключ JWT;
- публичный ключ JWT.

GitHub Environments предоставляют:
- `KUBECONFIG_B64`;
- `RUNTIME_ENV_B64`;
- `JWT_PRIVATE_KEY_B64`;
- `JWT_PUBLIC_KEY_B64`.

Текущая модель продвижения релиза пересобирает образы для production коммит.

Следующий зрелости шаг:

```text
build once
verify digest
promote exact same digest
```

---

# 38. Модель согласованности данных

Система использует несколько моделей согласованности данных.

## Строгая локальная согласованность

Внутри одного сервиса:

```text
доменное состояние + история + outbox
```

записываются в одной транзакции БД.

## Межсервисная согласованность в конечном счёте

```text
событие Kafka
 -> потребитель
 -> локальная проекция
```

## Модель оперативного состояния Location

```text
последнее состояние Redis
 -> async буфер истории
 -> PostgreSQL/PostGIS
```

Актуальное оперативное состояние в Redis приоритетно для dispatch/routing.

## Analytics

```text
Kafka
 -> модель для чтения ClickHouse
```

Analytics не является транзакционным источником истины.

---

# 39. Обработка отказов

## API Gateway
- таймаут запроса;
- нормализация ошибок 503/504;
- ограниченные повторные попытки при временных сбоях;
- отсутствие небезопасных повторных попыток произвольных операций записи.

## Kafka
Transactional Outbox защищает переход от фиксации транзакции БД к публикации события в Kafka.

Потребители должны быть идемпотентными по event/message ID.

## Location
- дублирующееся событие не применяется повторно;
- нарушение порядка sequence отклоняется;
- Redis Stream сохраняет событие потери сигнала до подтверждения Kafka.

## Dispatch
Компенсация:
- освободить бригаду;
- отменить маршрут;
- пометить операцию как неуспешную.

## SLA / Report
`FOR UPDATE SKIP LOCKED` обеспечивает координацию нескольких фоновых обработчиков.

---

# 40. HTTP API Gateway

Все группы кроме Публичные методы Auth, JWKS и health защищены JWT middleware.

## Проверка состояния

```text
GET /health
GET /livez
GET /readyz
```

## Публичные методы Auth

```text
POST /auth/register
POST /auth/login
POST /auth/refresh
POST /auth/verify-email
POST /auth/request-password-reset
POST /auth/reset-password
GET  /.well-known/jwks.json
```

## Защищённые методы Auth

```text
POST /auth/logout
POST /auth/logout-all
GET  /auth/me
POST /auth/change-password
POST /auth/send-verification-email
```

## Заявки

```text
POST /tickets/create
POST /tickets/get
POST /tickets/list
POST /tickets/update
POST /tickets/assign-brigade
POST /tickets/change-status
POST /tickets/cancel
POST /tickets/complete
POST /tickets/status-history
POST /tickets/reports/create
POST /tickets/reports/list
```

## Категории заявок

```text
POST /ticket-categories/create
POST /ticket-categories/get
POST /ticket-categories/list
POST /ticket-categories/update
POST /ticket-categories/delete
```

## Подразделения

```text
POST /departments/create
POST /departments/get
POST /departments/list
POST /departments/update
POST /departments/delete
```

## Бригады

```text
POST /brigades/create
POST /brigades/get
POST /brigades/list
POST /brigades/update
POST /brigades/deactivate
POST /brigades/archive
POST /brigades/set-status
POST /brigades/status-history
POST /brigades/get-by-user
POST /brigades/available
POST /brigades/can-handle-ticket
```

## Участники бригад

```text
POST /brigade-members/add
POST /brigade-members/remove
POST /brigade-members/change-role
POST /brigade-members/set-availability
POST /brigade-members/list
POST /brigade-members/history
POST /brigade-members/status-history
```

## Навыки / навыки бригад

```text
POST /skills/create
POST /skills/update
POST /skills/deactivate
POST /skills/list

POST /brigade-skills/add
POST /brigade-skills/remove
POST /brigade-skills/list
```

## Расписание и зоны бригад

```text
POST /brigade-schedules/set
POST /brigade-schedules/list

POST /brigade-zones/create
POST /brigade-zones/update
POST /brigade-zones/delete
POST /brigade-zones/list
POST /brigade-zones/covers-point
POST /brigade-zones/find-by-point
```

## Пользовательские профили

```text
POST /user-profiles/create
POST /user-profiles/get
POST /user-profiles/get-by-user
GET  /user-profiles/me
POST /user-profiles/list
POST /user-profiles/update
```

## Рабочие профили

```text
POST /work-profiles/create
POST /work-profiles/get
POST /work-profiles/get-by-user
POST /work-profiles/list
POST /work-profiles/update
POST /work-profiles/deactivate
POST /work-profiles/change-department
POST /work-profiles/set-status
POST /work-profiles/status-history
```

## Проверки профилей / сертификаты / навыки

```text
POST /profile-checks/resolve-working-department
POST /profile-checks/can-join-brigade

POST /certification-types/create
POST /certification-types/update
POST /certification-types/list

POST /certification-type-skills/add
POST /certification-type-skills/remove
POST /certification-type-skills/list

POST /work-profile-certifications/upload
POST /work-profile-certifications/verify
POST /work-profile-certifications/reject
POST /work-profile-certifications/revoke
POST /work-profile-certifications/expire
POST /work-profile-certifications/list

POST /work-profile-skills/grant-manual
POST /work-profile-skills/revoke
POST /work-profile-skills/list-effective
POST /work-profile-skills/batch-list-effective
POST /work-profile-skills/has-skills
```

## Location / геозоны

```text
POST /locations/record
POST /locations/current
POST /locations/current-batch
POST /locations/history
POST /locations/nearby

POST /geo-zones/create
POST /geo-zones/update
POST /geo-zones/delete
POST /geo-zones/list
POST /geo-zones/check-point
```

## Routing

```text
POST /routing/build
POST /routing/matrix
POST /routing/rank-candidates
POST /routing/create
POST /routing/get
POST /routing/recalculate
POST /routing/set-status
POST /routing/list
```

## Dispatch

```text
POST /dispatch/preview
POST /dispatch/reserve
POST /dispatch/confirm
POST /dispatch/auto
POST /dispatch/get
POST /dispatch/list
POST /dispatch/cancel
```

## Файлы

```text
POST /files/uploads/create
POST /files/uploads/confirm
POST /files/link
POST /files/download-url
POST /files/list
POST /files/delete
```

## SLA

```text
POST /sla/rules/create
POST /sla/rules/update
POST /sla/rules/delete
POST /sla/rules/get
POST /sla/rules/list
POST /sla/tickets/get
POST /sla/tickets/list
POST /sla/history/list
```

## Уведомления

```text
GET  /notifications/ws
POST /notifications/list
POST /notifications/read
POST /notifications/read-all
POST /notifications/preferences/get
POST /notifications/preferences/update
POST /notifications/devices/register
POST /notifications/devices/delete
POST /notifications/templates/upsert
POST /notifications/templates/list
POST /notifications/deliveries/list
```

## Audit

```text
POST /audit/get
POST /audit/list
```

## Analytics

```text
POST /analytics/tickets/overview
POST /analytics/sla/summary
POST /analytics/tickets/breakdown
POST /analytics/tickets/daily
POST /analytics/assets/summary
```

## Отчёты

```text
POST /reports/create
POST /reports/completion/create
POST /reports/get
POST /reports/list
POST /reports/cancel
POST /reports/retry
POST /reports/download-url
```

## Объекты инфраструктуры

```text
POST /assets/create
POST /assets/get
POST /assets/update
POST /assets/list
POST /assets/status
POST /assets/nearby
POST /assets/incidents
POST /assets/repairs
POST /assets/inspections
POST /assets/prediction
POST /assets/maintenance/create
POST /assets/maintenance/due
POST /assets/risks/recalculate
```

---

# 41. Карта портов

| компонент | порт |
|---|---:|
| Frontend | 3000 |
| API Gateway | 8081 |
| Auth gRPC | 50051 |
| Ticket gRPC | 50052 |
| Department gRPC | 50053 |
| Brigade gRPC | 50054 |
| Profile gRPC | 50055 |
| Location gRPC | 50056 |
| Location HTTP ingest | 8080 |
| Routing gRPC | 50057 |
| Dispatch gRPC | 50058 |
| File gRPC | 50059 |
| SLA gRPC | 50060 |
| Notification gRPC | 50061 |
| Audit gRPC | 50062 |
| Analytics gRPC | 50063 |
| Report gRPC | 50064 |
| Report internal HTTP | 8084 |
| Asset gRPC | 50065 |
| PostgreSQL | 5432 |
| PgBouncer | 6432 |
| Patroni API | 8008 |
| PostgreSQL exporter | 9187 |
| Kafka | 9092 |
| Redis | 6379 |
| Redis Sentinel | 26379 |
| MinIO API | 9000 |
| Valhalla | 8002 |
| OTel gRPC | 4317 |
| OTel HTTP | 4318 |
| Prometheus | 9090 |
| Jaeger UI | 16686 |

---

# 42. Известные ограничения архитектуры

Этот раздел отделяет фактическую implementation от красивой target diagram.

## Старая документация по взаимодействиям частично устарела

Старые документация показывают direct вызовы:

```text
Ticket -> Department/Brigade
Routing -> Location/Brigade
```

Current код их не создаёт.

## Корневой Kubernetes README частично устарел относительно HA-реализации

`k8s/README.md` всё ещё называет Patroni/Istio/Citus будущим развитием, но current ветка уже содержит production HA overlay и mesh манифесты.

Current Источник истины для production topology:
- `k8s/overlays/prod`;
- `k8s/mesh`;
- application код.

## Istio Ingress разворачивается отдельно

Prod aggregate включает политики, но не ingress ресурсы.

## Kiali устанавливается отдельно

Kiali values есть, но prod aggregate его автоматически не ставит.

## ELK подключается отдельно

Logging манифесты есть, но prod Kustomization сейчас их не включает.

## Долговременное хранение данных наблюдаемости пока не завершено

Prometheus/Grafana/Jaeger current Хранилище не следует считать production incident архив.

## Метки окружения требуют актуализации

Base телеметрия/logging configs используют `local-ha` / `automatic-system-local`.

## HA для без состояния-сервисов реализована не полностью

API Gateway имеет полноценные HPA/PDB/topology-spread настройки.

Остальные серверная часть Deployments пока не получают одинаковый HA базовый набор.

## ClickHouse пока не имеет HA-топологии

Current deployment не реализует Keeper + реплицированный шарды.

## MinIO пока не работает в распределённой HA-конфигурации

MinIO является потенциальным single с состоянием dependency для файлы/backups.

## Изоляция сервисных идентификаторов Istio пока не принудительная

AuthorizationPolicy остаётся AUDIT до per-service ServiceAccounts.

---

# 43. Рекомендуемое усиление продакшен-конфигурации

1. Отдельный Kubernetes ServiceAccount для каждого service.
2. Istio AuthorizationPolicy Принудительное применение по SPIFFE идентификаторы.
3. HPA/PDB/Распределение поды по топологии для critical серверная часть Deployments.
4. Production persistent observability Хранилище.
5. Отдельный prod observability overlay.
6. Включить стек централизованных логов в prod или вынести logs во внешний серверная часть.
7. распределённый MinIO или external S3.
8. ClickHouse Keeper + реплицированный topology при подтверждённой нагрузке.
9. Регулярные восстановление проверки Platform/PostgreSQL/Citus.
10. Promotion-by-digest вместо rebuild production artifacts.
11. Явная production ingress host/certificate конфигурация.
12. SLO и alert rules для user workflows.
13. Failover/хаос тесты:
   - Patroni лидер потеря;
   - Kafka брокер потеря;
   - Redis master failover;
   - PgBouncer restart;
   - Valhalla unavailable;
   - MinIO unavailable;
   - OTel Collector unavailable.

---

# 44. Рекомендуемые области SLO

## API Gateway
- availability;
- p95/p99 задержка;
- 5xx rate;
- gRPC upstream error rate.

## Dispatch
- Preview задержка;
- reservation успешность;
- AutoDispatch успешность;
- Компенсация количество.

## Location
- телеметрия ingestion успешность;
- актуальность доля;
- stale/offline brigade доля;
- потеря сигнала обнаружение задержка.

## Kafka
- потребитель lag;
- недореплицированные partitions;
- ISR;
- outbox накопившаяся очередь;
- DLQ rate.

## PostgreSQL
- лидер availability;
- репликация lag;
- PgBouncer saturation;
- slow queries;
- backup возраст.

## Notification
- delivery успешность;
- повторная попытка накопившаяся очередь;
- DEAD delivery количество;
- active WebSocket sessions.

---

# 45. Рекомендуемая структура workspace в Eraser

Для Eraser лучше разделить документацию на логические страницы.

```text
Automatic System
|
+-- 01. System Overview
|   +-- Executive Summary
|   +-- Kubernetes Architecture Diagram
|   +-- Service Catalogue
|
+-- 02. Runtime & Communication
|   +-- API Gateway
|   +-- Synchronous gRPC Graph
|   +-- Kafka Event Architecture
|   +-- транзакционный outbox
|
+-- 03. Domain Services
|   +-- Auth
|   +-- Profile
|   +-- Department
|   +-- Brigade
|   +-- Ticket
|   +-- Dispatch
|   +-- Location
|   +-- Routing
|   +-- File
|   +-- SLA
|   +-- Notification
|   +-- Audit
|   +-- Analytics
|   +-- Report
|   +-- Asset
|
+-- 04. Data Platform
|   +-- PostgreSQL Platform
|   +-- Ticket Citus
|   +-- PgBouncer
|   +-- Redis
|   +-- MinIO
|   +-- ClickHouse
|
+-- 05. Kubernetes Platform
|   +-- Kubernetes Production Topology
|   +-- Istio
|   +-- NetworkPolicy
|   +-- HA & Scaling
|
+-- 06. Observability
|   +-- OpenTelemetry
|   +-- Prometheus & Grafana
|   +-- Jaeger & Kiali
|   +-- Logging / ELK
|
+-- 07. Operations
|   +-- CI/CD
|   +-- Migrations
|   +-- Backups & Restore
|   +-- Failure Handling
|   +-- Runbooks
|
+-- 08. API Reference
|   +-- HTTP Route Index
|   +-- Port Map
|   +-- Kafka Topic Matrix
|
+-- 09. Architecture Decisions & Debt
    +-- Current Caveats
    +-- Production Hardening
    +-- ADRs
```

---

# 46. Дополнительные диаграммы Eraser

Кроме итоговой Kubernetes diagram полезно добавить:

## Контекст системы

```text
Users
Frontend
Automatic System
GPS/Transponders
SMTP/FCM
Valhalla
```

## Граф зависимостей сервисов

Только реальные sync gRPC dependencies.

## Поток событий Kafka

```text
Producers -> Topics -> Consumers
```

## Последовательность Dispatch

```text
Client
 -> Gateway
 -> Dispatch
 -> Ticket
 -> Brigade
 -> Location
 -> Routing
 -> Ticket.AssignBrigade
```

## Последовательность обработки телеметрии Location

```text
Transponder
 -> Location HTTP
 -> Redis
 -> буфер истории
 -> PostGIS

offline transition
 -> Redis Stream
 -> Kafka relay
 -> locations.events.v1
```

## PostgreSQL HA

```text
Apps
 -> PgBouncer primary/replicas
 -> Patroni Platform

Ticket
 -> PgBouncer Ticket
 -> Citus Coordinator
 -> Worker Groups
```

## Observability

```text
Apps / Istio / exporters
 -> OTel / Prometheus / Filebeat
 -> Jaeger / Prometheus / Elasticsearch
 -> Grafana / Kiali / Kibana
```

---

# 47. Карта исходников репозитория

Основные источники:

```text
API_Gateway/src/cmd/server/main.go
API_Gateway/src/core/handlers/handler.go
API_Gateway/README.md
API_Gateway/DEVELOPER.md

Auth_Service/README.md
Auth_Service/DEVELOPER.md
Auth_Service/src/cmd/server/outbox.go

Profile_Service/DEVELOPER.md
Profile_Service/src/cmd/server/main.go

Department_Service/DEVELOPER.md

Brigade_Service/DEVELOPER.md
Brigade_Service/src/cmd/server/main.go
Brigade_Service/src/cmd/server/*consumer.go

Ticket_Service/DEVELOPER.md
Ticket_Service/src/cmd/server/main.go
Ticket_Service/src/cmd/server/*consumer.go

Dispatch_Service/src/cmd/server/main.go
Dispatch_Service/src/core/service/workflow.go

Location_Service/README.md
Location_Service/DEVELOPER.md
Location_Service/src/cmd/server/main.go

Routing_Service/README.md
Routing_Service/DEVELOPER.md

File_Service/README.md
SLA_Service/README.md
Notification_Service/README.md
Audit_Service/README.md
Analytics_Service/README.md
Report_Service/README.md
Asset_Service/README.md

docker-compose.yml
runtime.env.example

k8s/README.md
k8s/base/*
k8s/mesh/*
k8s/overlays/prod/*

.github/CICD_SETUP.md
.github/workflows/ci.yml
```

---

# 48. Правило сопровождения документации

При изменении системы documentation update порядок:

```text
1. Code/bootstrap dependencies
2. Kafka producer/consumer wiring
3. Kubernetes manifests
4. Architecture diagrams
5. Eraser documentation
```

Если README противоречит runtime код или current манифесты, Источник истины:

```text
current code + current deployment manifests
```

Расхождение фиксируется как Architecture долг / ADR.

---

# 49. Итоговый архитектурный принцип

Automatic System — не набор CRUD-сервисов с произвольными HTTP-вызовами.

Архитектура разделяет:

```text
Оркестрация на пограничном слое
Синхронные доменные зависимости
Асинхронное распространение событий
Оперативное состояние
Транзакционные источники истины
Аналитические модели для чтения
Задачи платформы и инфраструктуры
```

Основная модель взаимодействия:

```text
HTTP/REST на внешней границе
        |
        v
gRPC внутри прикладного слоя
        |
        +---- локальное транзакционное сохранение
        |
        +---- транзакционный outbox
                       |
                       v
                     Kafka
                       |
                       v
         проекции / уведомления /
          аналитика / аудит / SLA
```

Kubernetes и Istio определяют уровень исполнения и платформы, но границы доменов определяются владением данными сервисов, а не примитивами развёртывания.

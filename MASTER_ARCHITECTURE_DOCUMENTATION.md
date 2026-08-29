# Automatic System — Production Architecture Documentation

> Документ подготовлен для размещения в **Eraser** рядом с итоговой Kubernetes architecture diagram.  
> Источник истины: ветка `test` репозитория `FIZZI-77/automatic_system`.  
> Сверено с application bootstrap, API Gateway routes, Kafka workers/outbox, `docker-compose.yml`, `runtime.env.example`, `k8s/base`, `k8s/overlays/prod`, `k8s/mesh`, observability и CI/CD.  
> Commit, использованный при разборе: `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`.

---

# 1. Executive Summary

Automatic System — распределённая микросервисная платформа для управления городскими заявками, работниками и бригадами, диспетчеризацией, геопозиционированием, маршрутами, SLA, файлами, уведомлениями, аудитом, аналитикой, отчётами и объектами городской инфраструктуры.

Основной backend написан на **Go**. Внешний API предоставляется через **API Gateway**, принимающий HTTP/REST и вызывающий внутренние **gRPC/Protobuf** сервисы.

Production architecture разделена на две принципиальные области:

- **Application Service Mesh** — Frontend, API Gateway и stateless Go workloads с Istio sidecars и STRICT mTLS.
- **Stateful Infrastructure** — PostgreSQL/Patroni, Citus, PgBouncer, Kafka KRaft, Redis, MinIO, ClickHouse и Valhalla. Stateful workloads намеренно находятся вне Istio mesh.

Система сочетает:
- synchronous gRPC;
- asynchronous Kafka events;
- Transactional Outbox;
- PostgreSQL/PostGIS;
- Redis;
- ClickHouse;
- S3-compatible object storage;
- OpenTelemetry tracing/metrics;
- Prometheus/Grafana;
- централизованный logging stack.

Главный архитектурный принцип: **каждый сервис владеет собственными данными и бизнес-правилами**. Межсервисные UUID являются логическими ссылками, а не cross-service foreign keys.

---

# 2. High-Level Runtime Flow

```text
User / Browser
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
Go microservices
      |
      +------ synchronous gRPC dependencies
      |
      +------ PostgreSQL / Redis / MinIO / ClickHouse / Valhalla
      |
      +------ Transactional Outbox / event relay
                    |
                    v
                  Kafka
                    |
                    v
          asynchronous consumers
```

Основной Kubernetes namespace:

```text
automatic-system
```

Production overlay включает:

```text
istio-injection=enabled
```

для namespace, после чего stateful Deployments/StatefulSets явно патчатся:

```text
sidecar.istio.io/inject=false
```

---

# 3. Ingress and Edge

Istio ingress manifests расположены в:

```text
k8s/mesh/ingress
```

Gateway принимает:
- HTTP :80;
- HTTPS :443;
- HTTP перенаправляется на HTTPS.

Для local mesh определены:

```text
https://city.localhost
https://api.city.localhost
```

Routes:

```text
city.localhost
 -> frontend:3000

api.city.localhost
 -> api-gateway:8081
```

Browser -> ingress использует TLS и HTTP/2 через ALPN.  
Ingress -> API Gateway использует h2c.  
Ingress -> Frontend остаётся HTTP/1.1.

Важно: `k8s/overlays/prod/kustomization.yaml` включает mesh policies, но **не включает `k8s/mesh/ingress` напрямую**. Поэтому Istio installation и ingress setup являются отдельным platform deployment step.

---

# 4. API Gateway

API Gateway — внешний application gateway и единая точка доступа к backend.

Он отвечает за:
- HTTP/REST;
- JWT validation;
- actor context;
- request ID;
- idempotency metadata;
- Redis rate limiting;
- CORS;
- gRPC clients;
- error normalization;
- request logging;
- HTTP DTO <-> protobuf mapping.

Gateway не должен владеть domain data или переносить к себе бизнес-логику сервисов.

Runtime port:

```text
8081
```

Gateway поддерживает HTTP/1.1 и h2c.

## gRPC clients

| Service | Port |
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

Client chain включает:
- OpenTelemetry;
- request-id propagation;
- idempotency propagation;
- retry interceptor для transient failures.

## Rate limiting

Global baseline:

```text
300 requests/minute
burst 100
```

Public Auth:

```text
20 requests/minute
burst 10
```

Private Auth:

```text
30 requests/minute
burst 10
```

Health endpoints исключены из global limiter:

```text
GET /health
GET /livez
GET /readyz
```

## JWT

Gateway проверяет access JWT локально RSA public key.

Issuer:

```text
auth-jwt
```

Audience:

```text
api-gateway
```

User ID и roles для защищённых операций должны поступать из проверенного token context, а не считаться доверенными значениями request body.

---

# 5. Service Catalogue

| Service | Responsibility | Storage | Sync dependencies | Kafka role |
|---|---|---|---|---|
| Auth | Identity, JWT, sessions | PostgreSQL | — | producer |
| Profile | User/work profiles, certifications, effective skills | PostgreSQL | Auth, Department | producer |
| Department | Department registry | PostgreSQL | — | producer |
| Brigade | Brigades, members, skills, schedules, zones | PostgreSQL | Department, Profile | producer + consumer |
| Ticket | Ticket lifecycle, categories | PostgreSQL/Citus | — | producer + consumer |
| Location | Live positions, history, geo zones | Redis + PostgreSQL/PostGIS | — | producer |
| Routing | Routes, ETA, ranking | PostgreSQL + Valhalla | Valhalla HTTP | producer + consumer |
| Dispatch | Brigade selection and assignment orchestration | PostgreSQL | Ticket, Brigade, Location, Routing | no active producer |
| File | File metadata/object lifecycle | PostgreSQL + MinIO | — | no Kafka |
| SLA | SLA rules/deadlines | PostgreSQL | — | consumer + producer |
| Notification | Durable notification + live fan-out | PostgreSQL + Redis | SMTP/FCM | consumer |
| Audit | Append-only audit model | PostgreSQL | — | consumer |
| Analytics | Analytical read model | ClickHouse | — | consumer |
| Report | Async PDF/XLSX/CSV generation | PostgreSQL | Analytics, File | consumer + producer |
| Asset | Infrastructure registry and failure-risk model | PostgreSQL/PostGIS | — | producer |

---

# 6. Correct Synchronous Dependency Graph

Текущий код подтверждает только следующие direct service-to-service dependencies.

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

Логическая зависимость может существовать через UUID, projections и Kafka, но это не direct gRPC call.

---

# 7. Auth Service

Auth — system of record для identity/security.

Владеет:
- users;
- password hashes;
- roles;
- sessions;
- access token issuance;
- refresh tokens;
- email verification;
- password reset.

Access token:
- JWT;
- RSA signature;
- short-lived;
- не хранится в DB.

Refresh token:
- long-lived;
- в DB хранится только hash;
- связан с session;
- используется rotation.

Login flow:

```text
credentials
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

Password reset:
- one-time token хранится как hash;
- после успешного reset отзываются все sessions и refresh tokens.

JWT private key хранится только в Auth. Gateway использует public key/JWKS.

Kafka producer:

```text
auth.events.v1
```

через Transactional Outbox.

---

# 8. Profile Service

Profile разделяет две модели.

## UserProfile
- full name;
- phone;
- avatar file ID;
- preferred contact method.

## WorkProfile
- user profile;
- department;
- employee number;
- position;
- work status.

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
- worker certifications;
- certification verification/rejection/revocation;
- skill grants;
- effective worker skills.

Каталог skills принадлежит Brigade Service.

Sync dependencies:

```text
Profile -> Auth
Profile -> Department
```

Kafka output:

```text
profiles.events.v1
```

Brigade поддерживает локальную projection этих events.

---

# 9. Department Service

Department является system of record для organizational departments.

Statuses:

```text
ACTIVE
INACTIVE
ARCHIVED
```

Другие сервисы хранят `department_id` как logical reference.

Cross-service FK не используются.

Основные операции:
- create;
- get;
- list;
- update;
- archive/delete semantics.

Mutation rules находятся внутри service layer.

Kafka:

```text
departments.events.v1
```

---

# 10. Brigade Service

Brigade владеет:
- brigade aggregate;
- members;
- member roles;
- member availability;
- skills catalogue;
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

Member roles:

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
- required skills;
- required member roles.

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

Consumer groups включают:

```text
brigade-profile-projection-v1
brigade-routing-projection-v1
brigade-ticket-lifecycle-v1
```

Kafka producer:

```text
brigades.events.v1
```

---

# 11. Ticket Service

Ticket владеет lifecycle заявок.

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
- category;
- creator;
- assigned brigade;
- address;
- coordinates;
- priority;
- lifecycle timestamps.

Каждый state transition должен писать:

```text
TicketStatusHistory
```

Ticket persistently выполняет `AssignBrigade`, но выбор бригады и reservation orchestration принадлежат Dispatch.

Kafka producer:

```text
tickets.events.v1
```

Kafka consumers:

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
- distance;
- ETA;
- reachability;
- current position.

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

При failure выполняется compensation:
- cancel route;
- release brigade;
- mark operation failed.

## AutoDispatch

```text
Preview
 -> iterate reachable candidates
 -> reserve
 -> confirm first successful candidate
```

Current Dispatch bootstrap **не подключает Kafka producer/outbox**.

Topic `dispatch.events.v1` существует в integration configuration и Notification на него подписан, но active Dispatch producer текущим кодом не подтверждён.

---

# 13. Location Service

Location — hybrid hot-state + historical geo service.

Current operational state:

```text
Redis
```

Historical state:

```text
PostgreSQL/PostGIS
```

Telemetry endpoint:

```text
POST /v1/positions
```

При включённом key:

```text
X-Transponder-Key
```

Position events дедуплицируются по `event_id`.

`sequence` защищает от out-of-order updates.

Redis layout включает:

```text
location:brigade:<uuid>
location:device:<id>:brigade
location:vehicle:<uuid>:brigade
locations:brigades:geo
locations:signal:last_seen
locations:events
```

Signal statuses:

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

Важно: текущая реализация не публикует каждую GPS point в Kafka — публикуется lost-signal event.

History writer пакетно пишет PostGIS через `pgx.CopyFrom`.

---

# 14. Routing Service

Routing отвечает за:
- road routes;
- ETA;
- distance matrix;
- candidate ranking;
- persisted route lifecycle.

External engine:

```text
Routing -> Valhalla
```

Valhalla calls:

```text
POST /route
POST /sources_to_targets
```

Поддерживается truck costing.

Route status:

```text
PLANNED -> ACTIVE -> COMPLETED
    \         \
     \         -> CANCELLED
      -> CANCELLED
```

Routing **не назначает brigade**. Это responsibility Dispatch.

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

Upload flow:

```text
CreateUpload
 -> presigned URL
 -> client PUT directly to object storage
 -> ConfirmUpload
 -> LinkFile
```

Download:

```text
GetDownloadURL -> presigned URL
```

Максимальный размер файла:

```text
25 MiB
```

Типы включают JPEG, PNG, WebP, PDF, CSV, XLSX.

**Current implementation:** File Service не использует Kafka и outbox.


---

# 16. SLA Service

SLA consumes:

```text
tickets.events.v1
```

и рассчитывает response/resolution deadlines.

Rule matching учитывает:
- department;
- category;
- priority.

Unset fields работают как wildcards.

SLA хранит:
- rules;
- current SLA state;
- history;
- inbox;
- outbox.

Deadline scanner безопасен для concurrent replicas через:

```text
FOR UPDATE SKIP LOCKED
```

Kafka output:

```text
sla.events.v1
```

---

# 17. Notification Service

Notification — durable notification subsystem.

Source of truth:

```text
PostgreSQL
```

Live fan-out:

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

WebSocket endpoint на Gateway:

```text
GET /notifications/ws
```

После reconnect client должен читать durable notifications из PostgreSQL.

Current Kafka subscription set включает:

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
- `dispatch.events.v1` topic подготовлен, но current Dispatch producer не найден;
- File README прямо указывает, что File Kafka не использует.

---

# 18. Audit Service

Audit формирует append-only audit trail.

Flow:

```text
Kafka
 -> Audit Service
 -> PostgreSQL
```

Сервис:
- независимо consumes domain events;
- deduplicates по topic + event ID;
- не находится в business write path;
- предоставляет read-only gRPC queries;
- ориентирован на admin/dispatcher access.

---

# 19. Analytics Service

Analytics — Kafka-driven ClickHouse read model.

Flow:

```text
Kafka
 -> Analytics
 -> ClickHouse
```

Read model содержит агрегаты для:
- ticket volumes;
- lifecycle durations;
- SLA breaches;
- breakdowns;
- asset summary.

Analytics является read-only относительно transactional business flow.

Replay возможен созданием нового Kafka consumer group.

## Current production limitation

Current K8s topology не подтверждает полноценный ClickHouse HA cluster.

Analytics README рекомендует при реальной production load:
- ClickHouse Keeper;
- replicated local tables;
- Distributed query tables;
- минимум 2 shards × 2 replicas.

Это future hardening, а не current implemented HA topology.

---

# 20. Report Service

Report асинхронно генерирует:

```text
PDF
XLSX
CSV
```

PostgreSQL хранит:
- report jobs;
- filters;
- state;
- generated file ID;
- outbox.

State machine:

```text
PENDING -> PROCESSING -> COMPLETED
                  \
                   -> FAILED
```

Pending report можно cancel.

Failed report можно retry.

Worker использует:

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

Sync dependencies:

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

Asset — registry городской infrastructure.

Владеет:
- asset cards;
- geometry;
- statuses;
- incidents;
- repairs;
- inspections;
- maintenance plans;
- failure-risk predictions.

Storage:

```text
PostgreSQL/PostGIS
```

Поддерживает geo nearby search.

Risk model учитывает:
- criticality;
- installation age;
- service life;
- incidents in 90 days;
- repeat failures;
- overdue inspection;
- latest condition score.

Risk levels:

```text
LOW
MEDIUM
HIGH
CRITICAL
```

Prediction содержит:
- risk score;
- probability;
- explaining factors;
- recommended action.

Kafka output:

```text
assets.events.v1
```

через Transactional Outbox.

---

# 22. Kafka Architecture

Kafka работает в:

```text
KRaft mode
```

без ZooKeeper.

Topology:

```text
3 brokers/controllers
```

Broker defaults:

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

Integration/configuration также содержит:

```text
dispatch.events.v1
files.events.v1
```

но active producers текущим кодом не подтверждены.

Retry/DLQ создаются для:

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

## Active producers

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

## Active/configured consumers

| Consumer | Topics / source |
|---|---|
| Brigade | profiles, routing, tickets |
| Routing | tickets |
| Ticket | routing, reports |
| SLA | tickets |
| Report | tickets |
| Notification | configured domain set |
| Analytics | `KAFKA_TOPICS` |
| Audit | `KAFKA_TOPICS` |

---

# 23. Transactional Outbox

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

Это устраняет классический dual-write между PostgreSQL commit и Kafka publish.

Location использует другой durable relay:

```text
Redis Stream -> Kafka
```

для lost-signal events.

File current implementation Kafka/outbox не использует.

---

# 24. PostgreSQL Platform

Production overlay вводит consolidated HA PostgreSQL platform.

Topology:

```text
postgres-platform
replicas: 3
```

Patroni обеспечивает leader election и replication.

Services:

```text
postgres-platform-nodes
postgres-platform-primary
postgres-platform-replicas
```

Pod anti-affinity размещает Patroni members на разных Kubernetes hosts.

## Database ownership

Platform cluster обслуживает logical databases следующих services:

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

Каждый service сохраняет logical ownership своей database.

Production standalone base Postgres StatefulSets патчатся в:

```text
replicas: 0
```

чтобы не конкурировать с HA platform.

## Current Patroni resource baseline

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

PVC retention:

```text
whenDeleted: Retain
whenScaled: Retain
```

---

# 25. PgBouncer

Database clients проходят через PgBouncer.

Logical endpoints:

```text
pgbouncer-platform-primary
pgbouncer-platform-replicas

pgbouncer-ticket-primary
pgbouncer-ticket-replicas
```

Purpose:
- connection pooling;
- control of DB connection fan-out;
- write/read routing.

Primary endpoint используется для writes.

Replica endpoint используется сервисами с separate read pool.

---

# 26. Ticket Database — Citus

Ticket вынесен в distributed PostgreSQL topology.

Coordinator:

```text
Citus group 0
Patroni replicas: 3
```

Worker Group 1:

```text
Citus group 1
Patroni replicas: 2
```

Worker Group 2:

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

per group template.

Coordinator/worker pods используют Patroni API и postgres-exporter.

---

# 27. Redis Architecture

Redis используется для разных operational concerns.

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

PostgreSQL остаётся durable notification source.

## Location Redis HA

Topology:

```text
1 master
2 replicas
3 Sentinel
```

Purpose:
- latest positions;
- GEO index;
- sequence state;
- signal status;
- live operational state;
- Redis Stream for lost-signal delivery.

---

# 28. MinIO

MinIO — S3-compatible object storage.

Consumers:

```text
File Service
pgBackRest
```

Use cases:
- attachments;
- user files;
- generated reports;
- PostgreSQL backups.

Production storage baseline:

```text
100Gi
```

Current repository topology не подтверждает distributed MinIO HA.

Поэтому MinIO — отдельная production availability concern.

---

# 29. PostgreSQL Backup and Recovery

PostgreSQL HA image использует:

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
- zstd compression;
- async WAL archive;
- retention configuration.

Platform backup CronJob:

```text
17 1 * * *
```

Concurrency:

```text
Forbid
```

Daily job выполняет differential backup.

Manifests также содержат:
- backup bucket init;
- backup initialization;
- Ticket/Citus backup jobs.

Operational requirement:

**backup считается рабочим только после проверенного restore drill.**

---

# 30. Istio Service Mesh

Namespace-wide PeerAuthentication:

```text
mtls.mode = STRICT
```

Application workloads находятся внутри mesh.

Stateful infrastructure — вне mesh.

## Explicit plaintext infrastructure rules

DestinationRules отключают Istio TLS для:
- PgBouncer platform;
- PgBouncer ticket;
- MinIO;
- Gateway Redis;
- Location Redis;
- Location Sentinel;
- Notification Redis.

Это intentional design: native stateful protocols не помещаются под wildcard `ISTIO_MUTUAL`.

## Application connection pool baseline

```text
TCP connect timeout: 3s
max TCP connections: 100

HTTP/2 max requests: 1000
max requests per connection: 100
max retries: 3
```

## Authorization status

Current Istio AuthorizationPolicy работает в:

```text
AUDIT
```

для detection unauthenticated backend traffic.

Enforcement отложен, потому что workloads пока не имеют уникальные per-service Kubernetes ServiceAccounts.

Для корректного SPIFFE-based enforcement нужны отдельные service identities.

## Retry principle

Business writes нельзя безусловно retry-ить на mesh уровне.

В canary scenario retries ограничены health endpoints, потому что idempotency business operations нельзя предполагать автоматически.

---

# 31. Network Security

Production network manifests включают:
- default-deny ingress;
- default-deny egress;
- segmented internal communication;
- API Gateway ingress;
- metrics scraping allowances.

Base также имеет:
- default-deny-ingress;
- allow-internal-ingress;
- allow-api-gateway-ingress.

Security boundary состоит из двух слоёв:

```text
Kubernetes NetworkPolicy
+
Istio mTLS / policies
```

---

# 32. Kubernetes Workload Security

Base manifests используют production-oriented hardening:
- explicit resource requests/limits;
- RuntimeDefault seccomp;
- dropped Linux capabilities;
- no privilege escalation;
- service-account token disabling where possible;
- readiness/liveness/startup probes;
- rolling updates;
- PVC retention;
- Job deadlines and TTL.

Patroni intentionally имеет Kubernetes ServiceAccount token, потому что использует Kubernetes как DCS/discovery mechanism.

---

# 33. High Availability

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

Scale-up stabilization:

```text
30s
```

Scale-down stabilization:

```text
300s
```

PDB:

```text
minAvailable: 1
```

Topology spread:

```text
topologyKey: kubernetes.io/hostname
maxSkew: 1
```

## Other application services

Prod overlay не задаёт аналогичный HPA/PDB baseline для всех backend services.

Они наследуют base replica configuration.

То есть current stateless HA наиболее полно реализован для API Gateway.

## Kafka

```text
3 KRaft brokers
RF=3
min ISR=2
```

Production добавляет Kafka PDB.

## Redis

Location Redis использует replication + Sentinel.

Production добавляет PDB для Sentinel quorum.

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

# 34. Observability

Все backend services и API Gateway инициализируют OpenTelemetry.

OTel Collector принимает:

```text
OTLP gRPC :4317
OTLP HTTP :4318
```

Processors:
- memory limiter;
- Kubernetes attributes;
- resource enrichment;
- health-span filtering;
- dependency transformation;
- batching.

Collector формирует:
- span metrics;
- service graph metrics;
- exemplars.

Health-check spans фильтруются.

Dependency transform выставляет `peer.service` для PostgreSQL и Kafka.

## Jaeger

Traces отправляются в Jaeger через OTLP.

Collector включает sending queue и retry-on-failure.

## Prometheus

Prometheus собирает:
- application metrics;
- OTel trace-derived metrics;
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

Provisioned datasources:
- Prometheus;
- Jaeger.

Поддерживаются exemplar links metrics -> traces.

## Kiali

Kiali конфигурация существует в:

```text
k8s/mesh/kiali-values.yaml
k8s/mesh/kiali-values-prod.yaml
```

Но Kiali не входит непосредственно в prod Kustomization aggregate и устанавливается отдельно как platform component.

---

# 35. Logging

Repository содержит manifests для:

```text
Elasticsearch
Filebeat
Kibana
```

Filebeat читает Kubernetes pod logs:

```text
/var/log/pods/*/*/*.log*
```

и:
- parses container logs;
- декодирует JSON;
- normalizes log level;
- добавляет Kubernetes metadata;
- удаляет noise от health/metrics;
- отправляет events в Elasticsearch.

Index pattern:

```text
logs-automatic-system-YYYY.MM.dd
```

## Current prod status

`k8s/base/logging` существует, но `k8s/overlays/prod/kustomization.yaml` его сейчас не включает.

Следовательно ELK — **implemented repository component, but separate/not part of current prod aggregate**.

---

# 36. Observability Production Caveats

Current base observability README предупреждает, что telemetry storage ещё не production-retained.

Нужны persistent backends для:
- Prometheus;
- Grafana state;
- Jaeger history.

Кроме того текущие base configs содержат local environment labels:

```text
Prometheus environment = local-ha
OTel cluster = automatic-system-local
Filebeat environment = local-ha
```

Если использовать их в prod без patches, telemetry metadata будет неверной.

Нужен отдельный production observability overlay.

---

# 37. CI/CD

Workflow:

```text
.github/workflows/ci.yml
```

CI quality gates для Go:
- `gofmt`;
- `go vet`;
- `go test -race`.

Проверяется:
- Go workspace;
- Docker Compose;
- Kustomize overlays;
- production image tags;
- build всех application images;
- migrator images;
- ClickHouse init image.

Registry:

```text
ghcr.io/fizzi-77/
```

Immutable tag:

```text
sha-<commit-sha>
```

Feature branches deployment target:

```text
development
```

Main/master:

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
- jwt-private-key;
- jwt-public-key.

GitHub Environments предоставляют:
- `KUBECONFIG_B64`;
- `RUNTIME_ENV_B64`;
- `JWT_PRIVATE_KEY_B64`;
- `JWT_PUBLIC_KEY_B64`.

Current promotion model rebuilds images для production commit.

Следующий maturity step:

```text
build once
verify digest
promote exact same digest
```

---

# 38. Consistency Model

Система использует несколько consistency models.

## Local strong consistency

Внутри одного service:

```text
domain state + history + outbox
```

пишутся одной DB transaction.

## Cross-service eventual consistency

```text
Kafka event
 -> consumer
 -> local projection
```

## Location hot-state model

```text
Redis latest state
 -> async history buffer
 -> PostgreSQL/PostGIS
```

Latest operational state в Redis приоритетен для dispatch/routing.

## Analytics

```text
Kafka
 -> ClickHouse read model
```

Analytics не является transactional source of truth.

---

# 39. Failure Handling

## API Gateway
- request timeout;
- 503/504 normalization;
- bounded transient retries;
- отсутствие unsafe retries arbitrary writes.

## Kafka
Transactional Outbox защищает DB commit -> broker publication.

Consumers должны быть idempotent по event/message ID.

## Location
- duplicate event не применяется повторно;
- out-of-order sequence отклоняется;
- Redis Stream сохраняет lost-signal event до Kafka acknowledgement.

## Dispatch
Compensation:
- release brigade;
- cancel route;
- mark failed operation.

## SLA / Report
`FOR UPDATE SKIP LOCKED` обеспечивает multi-worker coordination.

---

# 40. API Gateway HTTP Surface

Все группы кроме public Auth, JWKS и health защищены JWT middleware.

## Health

```text
GET /health
GET /livez
GET /readyz
```

## Public Auth

```text
POST /auth/register
POST /auth/login
POST /auth/refresh
POST /auth/verify-email
POST /auth/request-password-reset
POST /auth/reset-password
GET  /.well-known/jwks.json
```

## Private Auth

```text
POST /auth/logout
POST /auth/logout-all
GET  /auth/me
POST /auth/change-password
POST /auth/send-verification-email
```

## Tickets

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

## Ticket Categories

```text
POST /ticket-categories/create
POST /ticket-categories/get
POST /ticket-categories/list
POST /ticket-categories/update
POST /ticket-categories/delete
```

## Departments

```text
POST /departments/create
POST /departments/get
POST /departments/list
POST /departments/update
POST /departments/delete
```

## Brigades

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

## Brigade Members

```text
POST /brigade-members/add
POST /brigade-members/remove
POST /brigade-members/change-role
POST /brigade-members/set-availability
POST /brigade-members/list
POST /brigade-members/history
POST /brigade-members/status-history
```

## Skills / Brigade Skills

```text
POST /skills/create
POST /skills/update
POST /skills/deactivate
POST /skills/list

POST /brigade-skills/add
POST /brigade-skills/remove
POST /brigade-skills/list
```

## Brigade Schedule / Zones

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

## User Profiles

```text
POST /user-profiles/create
POST /user-profiles/get
POST /user-profiles/get-by-user
GET  /user-profiles/me
POST /user-profiles/list
POST /user-profiles/update
```

## Work Profiles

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

## Profile checks / certifications / skills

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

## Location / Geo Zones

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

## Files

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

## Notifications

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

## Reports

```text
POST /reports/create
POST /reports/completion/create
POST /reports/get
POST /reports/list
POST /reports/cancel
POST /reports/retry
POST /reports/download-url
```

## Assets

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

# 41. Port Map

| Component | Port |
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

# 42. Known Architecture Caveats

Этот раздел отделяет фактическую implementation от красивой target diagram.

## Old communication docs partially stale

Старые docs показывают direct calls:

```text
Ticket -> Department/Brigade
Routing -> Location/Brigade
```

Current code их не создаёт.

## Kubernetes root README partially predates HA work

`k8s/README.md` всё ещё называет Patroni/Istio/Citus будущим развитием, но current branch уже содержит production HA overlay и mesh manifests.

Current source of truth для production topology:
- `k8s/overlays/prod`;
- `k8s/mesh`;
- application code.

## Istio ingress separate

Prod aggregate включает policies, но не ingress resources.

## Kiali separate

Kiali values есть, но prod aggregate его автоматически не ставит.

## ELK separate

Logging manifests есть, но prod Kustomization сейчас их не включает.

## Observability retention incomplete

Prometheus/Grafana/Jaeger current storage не следует считать production incident archive.

## Environment labels stale

Base telemetry/logging configs используют `local-ha` / `automatic-system-local`.

## Stateless HA incomplete

API Gateway имеет полноценные HPA/PDB/topology-spread настройки.

Остальные backend Deployments пока не получают одинаковый HA baseline.

## ClickHouse not HA

Current deployment не реализует Keeper + replicated shards.

## MinIO not distributed HA

MinIO является потенциальным single stateful dependency для files/backups.

## Istio service identity not enforced

AuthorizationPolicy остаётся AUDIT до per-service ServiceAccounts.

---

# 43. Recommended Production Hardening

1. Отдельный Kubernetes ServiceAccount для каждого service.
2. Istio AuthorizationPolicy enforcement по SPIFFE identities.
3. HPA/PDB/topology spread для critical backend Deployments.
4. Production persistent observability storage.
5. Отдельный prod observability overlay.
6. Включить logging stack в prod или вынести logs во внешний backend.
7. Distributed MinIO или external S3.
8. ClickHouse Keeper + replicated topology при подтверждённой нагрузке.
9. Регулярные restore drills Platform/PostgreSQL/Citus.
10. Promotion-by-digest вместо rebuild production artifacts.
11. Явная production ingress host/certificate configuration.
12. SLO и alert rules для user workflows.
13. Failover/chaos tests:
   - Patroni leader loss;
   - Kafka broker loss;
   - Redis master failover;
   - PgBouncer restart;
   - Valhalla unavailable;
   - MinIO unavailable;
   - OTel Collector unavailable.

---

# 44. Suggested SLO Domains

## API Gateway
- availability;
- p95/p99 latency;
- 5xx rate;
- gRPC upstream error rate.

## Dispatch
- Preview latency;
- reservation success;
- AutoDispatch success;
- compensation count.

## Location
- telemetry ingestion success;
- freshness ratio;
- stale/offline brigade ratio;
- lost-signal detection delay.

## Kafka
- consumer lag;
- under-replicated partitions;
- ISR;
- outbox backlog;
- DLQ rate.

## PostgreSQL
- leader availability;
- replication lag;
- PgBouncer saturation;
- slow queries;
- backup age.

## Notification
- delivery success;
- retry backlog;
- DEAD delivery count;
- active WebSocket sessions.

---

# 45. Recommended Eraser Workspace Structure

Для Eraser лучше разделить документацию на логические pages.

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
|   +-- Transactional Outbox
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

# 46. Additional Eraser Diagrams

Кроме итоговой Kubernetes diagram полезно добавить:

## System Context

```text
Users
Frontend
Automatic System
GPS/Transponders
SMTP/FCM
Valhalla
```

## Service Dependency Graph

Только реальные sync gRPC dependencies.

## Kafka Event Flow

```text
Producers -> Topics -> Consumers
```

## Dispatch Sequence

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

## Location Telemetry Sequence

```text
Transponder
 -> Location HTTP
 -> Redis
 -> history buffer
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

# 47. Repository Source Map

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

# 48. Documentation Maintenance Rule

При изменении системы documentation update order:

```text
1. Code/bootstrap dependencies
2. Kafka producer/consumer wiring
3. Kubernetes manifests
4. Architecture diagrams
5. Eraser documentation
```

Если README противоречит runtime code или current manifests, source of truth:

```text
current code + current deployment manifests
```

Расхождение фиксируется как Architecture Debt / ADR.

---

# 49. Final Architecture Principle

Automatic System — не набор CRUD services с произвольными HTTP calls.

Архитектура разделяет:

```text
Edge orchestration
Synchronous domain dependencies
Asynchronous propagation
Operational hot state
Transactional sources of truth
Analytical read models
Platform/infrastructure concerns
```

Основной interaction model:

```text
HTTP/REST at the edge
        |
        v
gRPC inside application layer
        |
        +---- local transactional persistence
        |
        +---- transactional outbox
                       |
                       v
                     Kafka
                       |
                       v
         projections / notifications /
          analytics / audit / SLA
```

Kubernetes и Istio определяют runtime/platform layer, но domain boundaries определяются ownership сервисов, а не deployment primitives.

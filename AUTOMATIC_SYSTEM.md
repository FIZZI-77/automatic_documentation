# Automatic System — полная техническая документация

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`.  
> Документ предназначен для **Eraser Git Sync** и специально собран как **один Markdown-файл с подразделами**, чтобы Eraser отображал его одной страницей, а не набором отдельных документов.  
> Имена технологий, таблиц, полей, методов, enum-значений и Kafka topics оставлены такими, как в коде. Пояснения и подписи приведены преимущественно на русском языке.

## Оглавление

- **Архитектура системы**
  - [Обзор системы](#обзор-системы)
  - [Входящий трафик и API Gateway](#входящий-трафик-и-api-gateway)
  - [Взаимодействие сервисов](#взаимодействие-сервисов)
  - [Kafka и событийная архитектура](#kafka-и-событийная-архитектура)
  - [Production-архитектура Kubernetes](#production-архитектура-kubernetes)
  - [Безопасность](#безопасность)
  - [Отказоустойчивость и высокая доступность](#отказоустойчивость-и-высокая-доступность)
  - [Ограничения текущей архитектуры и развитие](#ограничения-текущей-архитектуры-и-развитие)
  - [Рекомендуемые схемы](#рекомендуемые-схемы)
- **Сервисы**
  - [Auth Service](#auth-service)
  - [Profile Service](#profile-service)
  - [Department Service](#department-service)
  - [Brigade Service](#brigade-service)
  - [Ticket Service](#ticket-service)
  - [Dispatch Service](#dispatch-service)
  - [Location Service](#location-service)
  - [Routing Service](#routing-service)
  - [File Service](#file-service)
  - [SLA Service](#sla-service)
  - [Notification Service](#notification-service)
  - [Audit Service](#audit-service)
  - [Analytics Service](#analytics-service)
  - [Report Service](#report-service)
  - [Asset Service](#asset-service)
- **Платформа данных**
  - [PostgreSQL Platform и PgBouncer](#postgresql-platform-и-pgbouncer)
  - [Распределённая БД Ticket Service на Citus](#распределённая-бд-ticket-service-на-citus)
  - [Redis](#redis)
  - [MinIO и объектное хранилище](#minio-и-объектное-хранилище)
  - [Резервное копирование и восстановление](#резервное-копирование-и-восстановление)
- **Наблюдаемость**
  - [Стек наблюдаемости](#стек-наблюдаемости)
  - [Централизованные логи / ELK](#централизованные-логи-elk)
  - [Ограничения production-наблюдаемости](#ограничения-production-наблюдаемости)
- **Эксплуатация**
  - [CI/CD](#cicd)
  - [Согласованность данных и обработка отказов](#согласованность-данных-и-обработка-отказов)
  - [Усиление production-конфигурации](#усиление-production-конфигурации)
  - [Рекомендуемые SLO](#рекомендуемые-slo)
  - [Правила сопровождения документации](#правила-сопровождения-документации)
- **Справочник**
  - [HTTP API](#http-api)
  - [Порты](#порты)
  - [Владение данными](#владение-данными)
  - [Сводная схема БД](#сводная-схема-бд)
  - [Каталог событий](#каталог-событий)
  - [Индекс методов сервисов](#индекс-методов-сервисов)
  - [Карта исходников](#карта-исходников)

---



# Архитектура системы


## Обзор системы

### Executive Summary

Automatic System — распределённая микросервисная платформа для управления городскими заявками, работниками и бригадами, диспетчеризацией, геопозиционированием, маршрутами, SLA, файлами, уведомлениями, аудитом, аналитикой, отчётами и объектами городской инфраструктуры.

Основной backend написан на **Go**. Внешний API предоставляется через **API Gateway**, принимающий HTTP/REST и вызывающий внутренние **gRPC/Protobuf** сервисы.

Production architecture разделена на две принципиальные области:

- **Application Service Mesh** — Frontend, API Gateway и stateless Go workloads с Istio sidecars и STRICT mTLS.
- **Stateful Infrastructure** — PostgreSQL/Patroni, Citus, PgBouncer, Kafka KRaft, Redis, MinIO, ClickHouse и Valhalla. Stateful workloads намеренно находятся вне Istio mesh.

Система сочетает:
- synchronous gRPC;
- asynchronous Kafka events;
- Транзакционный Outbox;
- PostgreSQL/PostGIS;
- Redis;
- ClickHouse;
- S3-compatible object storage;
- OpenTelemetry tracing/metrics;
- Prometheus/Grafana;
- централизованный Централизованные логи stack.

Главный архитектурный принцип: **каждый сервис владеет собственными данными и бизнес-правилами**. Межсервисные UUID являются логическими ссылками, а не внешние ключи между базами разных сервисов.

---

### Общий поток выполнения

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

### Каталог сервисов

| Service | Назначение и зона ответственности | Storage | Sync dependencies | Kafka role |
|---|---|---|---|---|
| Auth | Identity, JWT, sessions | PostgreSQL | — | производитель событий |
| Profile | User/work profiles, certifications, effective skills | PostgreSQL | Auth, Department | производитель событий |
| Department | Department реестр | PostgreSQL | — | производитель событий |
| Brigade | Brigades, members, skills, schedules, zones | PostgreSQL | Department, Profile | производитель событий + потребитель |
| Ticket | Ticket жизненный цикл, categories | PostgreSQL/Citus | — | производитель событий + потребитель |
| Location | Live positions, history, geo zones | Redis + PostgreSQL/PostGIS | — | производитель событий |
| Routing | Routes, ETA, ranking | PostgreSQL + Valhalla | Valhalla HTTP | производитель событий + потребитель |
| Dispatch | Brigade selection and assignment orchestration | PostgreSQL | Ticket, Brigade, Location, Routing | no active производитель событий |
| File | File metadata/object жизненный цикл | PostgreSQL + MinIO | — | no Kafka |
| SLA | SLA rules/deadlines | PostgreSQL | — | потребитель + производитель событий |
| Notification | надёжно сохраняемое notification + live fan-out | PostgreSQL + Redis | SMTP/FCM | потребитель |
| Audit | Append-only audit model | PostgreSQL | — | потребитель |
| Analytics | Analytical модель для чтения | ClickHouse | — | потребитель |
| Report | Async PDF/XLSX/CSV generation | PostgreSQL | Analytics, File | потребитель + производитель событий |
| Asset | Infrastructure реестр and модель риска отказа | PostgreSQL/PostGIS | — | производитель событий |

---

### Итоговый архитектурный принцип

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

Kubernetes и Istio определяют среда выполнения/platform layer, но domain boundaries определяются владение сервисов, а не deployment primitives.


---


## Входящий трафик и API Gateway

### Входящий трафик и пограничный слой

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

### API Gateway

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
- request Централизованные логи;
- HTTP DTO <-> protobuf mapping.

Gateway не должен владеть domain data или переносить к себе бизнес-логику сервисов.

среда выполнения port:

```text
8081
```

Gateway поддерживает HTTP/1.1 и h2c.

### gRPC clients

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
- повторная попытка interceptor для transient отказы.

### Rate limiting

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

эндпоинты проверки состояния исключены из global limiter:

```text
GET /health
GET /livez
GET /readyz
```

### JWT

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


---


## Взаимодействие сервисов

Эта страница фиксирует **только фактические synchronous service-to-service dependencies** текущего кода.
Асинхронные зависимости вынесены отдельно в Архитектура Kafka.

### Фактические синхронные зависимости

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


---


## Kafka и событийная архитектура

### Архитектура Kafka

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

но active производители событий текущим кодом не подтверждены.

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

### Active производители событий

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

### Active/configured потребители

| потребитель | Topics / source |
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

### Транзакционный Outbox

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

Транзакционный Outbox подтверждён для:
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

Location использует другой надёжно сохраняемое relay:

```text
Redis Stream -> Kafka
```

для lost-signal events.

File Текущая реализация Kafka/outbox не использует.

---


---


## Production-архитектура Kubernetes

### Istio Service Mesh

Namespace-wide PeerAuthentication:

```text
mtls.mode = STRICT
```

Application workloads находятся внутри mesh.

Stateful infrastructure — вне mesh.

### Explicit plaintext infrastructure rules

DestinationRules отключают Istio TLS для:
- PgBouncer platform;
- PgBouncer ticket;
- MinIO;
- Gateway Redis;
- Location Redis;
- Location Sentinel;
- Notification Redis.

Это intentional design: native stateful protocols не помещаются под wildcard `ISTIO_MUTUAL`.

### Application connection pool baseline

```text
TCP connect timeout: 3s
max TCP connections: 100

HTTP/2 max requests: 1000
max requests per connection: 100
max retries: 3
```

### Authorization status

текущий Istio AuthorizationPolicy работает в:

```text
AUDIT
```

для detection unauthenticated backend traffic.

Enforcement отложен, потому что workloads пока не имеют уникальные per-service Kubernetes ServiceAccounts.

Для корректного SPIFFE-based enforcement нужны отдельные service identities.

### повторная попытка principle

Business writes нельзя безусловно повторная попытка-ить на mesh уровне.

В canary scenario повторные попытки ограничены эндпоинты проверки состояния, потому что idempotency business operations нельзя предполагать автоматически.

---

### Сетевая безопасность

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

### Безопасность Kubernetes-нагрузок

Base manifests используют production-oriented hardening:
- explicit resource requests/limits;
- среда выполненияDefault seccomp;
- dropped Linux capabilities;
- no privilege escalation;
- service-account token disabling where possible;
- готовность/работоспособность/запуск probes;
- rolling updates;
- PVC срок хранения;
- Job deadlines and TTL.

Patroni intentionally имеет Kubernetes ServiceAccount token, потому что использует Kubernetes как DCS/discovery mechanism.

---

### Высокая доступность

### API Gateway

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

### Other application services

Prod overlay не задаёт аналогичный HPA/PDB baseline для всех backend services.

Они наследуют base replica configuration.

То есть текущий stateless HA наиболее полно реализован для API Gateway.

### Kafka

```text
3 KRaft brokers
RF=3
min ISR=2
```

Production добавляет Kafka PDB.

### Redis

Location Redis использует replication + Sentinel.

Production добавляет PDB для Sentinel quorum.

### PostgreSQL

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


---


## Безопасность

Security строится в несколько слоёв: edge authentication, JWT actor context, Kubernetes NetworkPolicy,
Istio STRICT mTLS и workload security contexts.

### Istio Service Mesh

Namespace-wide PeerAuthentication:

```text
mtls.mode = STRICT
```

Application workloads находятся внутри mesh.

Stateful infrastructure — вне mesh.

### Explicit plaintext infrastructure rules

DestinationRules отключают Istio TLS для:
- PgBouncer platform;
- PgBouncer ticket;
- MinIO;
- Gateway Redis;
- Location Redis;
- Location Sentinel;
- Notification Redis.

Это intentional design: native stateful protocols не помещаются под wildcard `ISTIO_MUTUAL`.

### Application connection pool baseline

```text
TCP connect timeout: 3s
max TCP connections: 100

HTTP/2 max requests: 1000
max requests per connection: 100
max retries: 3
```

### Authorization status

текущий Istio AuthorizationPolicy работает в:

```text
AUDIT
```

для detection unauthenticated backend traffic.

Enforcement отложен, потому что workloads пока не имеют уникальные per-service Kubernetes ServiceAccounts.

Для корректного SPIFFE-based enforcement нужны отдельные service identities.

### повторная попытка principle

Business writes нельзя безусловно повторная попытка-ить на mesh уровне.

В canary scenario повторные попытки ограничены эндпоинты проверки состояния, потому что idempotency business operations нельзя предполагать автоматически.

---

### Сетевая безопасность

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

### Безопасность Kubernetes-нагрузок

Base manifests используют production-oriented hardening:
- explicit resource requests/limits;
- среда выполненияDefault seccomp;
- dropped Linux capabilities;
- no privilege escalation;
- service-account token disabling where possible;
- готовность/работоспособность/запуск probes;
- rolling updates;
- PVC срок хранения;
- Job deadlines and TTL.

Patroni intentionally имеет Kubernetes ServiceAccount token, потому что использует Kubernetes как DCS/discovery mechanism.

---


---


## Отказоустойчивость и высокая доступность

### Высокая доступность

### API Gateway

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

### Other application services

Prod overlay не задаёт аналогичный HPA/PDB baseline для всех backend services.

Они наследуют base replica configuration.

То есть текущий stateless HA наиболее полно реализован для API Gateway.

### Kafka

```text
3 KRaft brokers
RF=3
min ISR=2
```

Production добавляет Kafka PDB.

### Redis

Location Redis использует replication + Sentinel.

Production добавляет PDB для Sentinel quorum.

### PostgreSQL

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


---


## Ограничения текущей архитектуры и развитие

### Известные ограничения архитектуры

Этот раздел отделяет фактическую implementation от красивой target diagram.

### Old communication docs partially stale

Старые docs показывают direct calls:

```text
Ticket -> Department/Brigade
Routing -> Location/Brigade
```

текущий код их не создаёт.

### Kubernetes root README partially predates HA work

`k8s/README.md` всё ещё называет Patroni/Istio/Citus будущим развитием, но текущая ветка уже содержит production HA overlay и mesh manifests.

текущий Источник истины для production-топология:
- `k8s/overlays/prod`;
- `k8s/mesh`;
- application code.

### Istio ingress separate

Prod aggregate включает policies, но не ingress resources.

### Kiali separate

Kiali values есть, но prod aggregate его автоматически не ставит.

### ELK separate

Централизованные логи manifests есть, но prod Kustomization сейчас их не включает.

### Observability срок хранения incomplete

Prometheus/Grafana/Jaeger текущий storage не следует считать production инцидент archive.

### Environment labels stale

Base telemetry/Централизованные логи configs используют `local-ha` / `automatic-system-local`.

### Stateless HA incomplete

API Gateway имеет полноценные HPA/PDB/topology-spread настройки.

Остальные backend Deployments пока не получают одинаковый HA baseline.

### ClickHouse not HA

текущий deployment не реализует Keeper + replicated shards.

### MinIO not distributed HA

MinIO является потенциальным single stateful dependency для files/backups.

### Istio service identity not enforced

AuthorizationPolicy остаётся AUDIT до per-service ServiceAccounts.

---

### Рекомендуемое усиление production-конфигурации

1. Отдельный Kubernetes ServiceAccount для каждого service.
2. Istio AuthorizationPolicy enforcement по SPIFFE identities.
3. HPA/PDB/topology spread для critical backend Deployments.
4. Production persistent observability storage.
5. Отдельный prod observability overlay.
6. Включить Централизованные логи stack в prod или вынести logs во внешний backend.
7. Distributed MinIO или external S3.
8. ClickHouse Keeper + replicated topology при подтверждённой нагрузке.
9. Регулярные restore drills Platform/PostgreSQL/Citus.
10. Promotion-by-digest вместо rebuild production artifacts.
11. Явная production ingress host/certificate configuration.
12. SLO и alert rules для user workflows.
13. автоматическое переключение при отказе/chaos tests:
   - Patroni leader loss;
   - Kafka broker loss;
   - Redis master автоматическое переключение при отказе;
   - PgBouncer restart;
   - Valhalla unavailable;
   - MinIO unavailable;
   - OTel Collector unavailable.

---


---


## Рекомендуемые схемы

Эта страница — backlog диаграмм для Eraser. Основную Kubernetes diagram стоит держать обзорной,
а сложные flows выносить в отдельные sequence/data/event diagrams.

### Additional Eraser Diagrams

Кроме итоговой Kubernetes diagram полезно добавить:

### System Context

```text
Users
Frontend
Automatic System
GPS/Transponders
SMTP/FCM
Valhalla
```

### Service Dependency Graph

Только реальные sync gRPC dependencies.

### Kafka Event Flow

```text
Producers -> Topics -> Consumers
```

### Dispatch Sequence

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

### Location Telemetry Sequence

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

### PostgreSQL HA

```text
Apps
 -> PgBouncer primary/replicas
 -> Patroni Platform

Ticket
 -> PgBouncer Ticket
 -> Citus Coordinator
 -> Worker Groups
```

### Observability

```text
Apps / Istio / exporters
 -> OTel / Prometheus / Filebeat
 -> Jaeger / Prometheus / Elasticsearch
 -> Grafana / Kiali / Kibana
```

---


---


# Сервисы


## Auth Service

### Структура исходного кода

Основные файлы, определяющие фактическую реализацию этого доменный контекст:

```text
Auth_Service/
├── models/                 domain structures, enums, input/result DTO
├── src/core/service/       business/application logic
├── src/core/repository/    persistence queries and transactional operations
├── src/core/handler/       gRPC transport mapping (если выделен отдельной папкой)
├── src/cmd/server/         bootstrap, dependencies, workers/consumers
└── scheme/                 SQL/ClickHouse migrations
```

При расхождении старого README с реализацией приоритет имеют `models`, `src/core/service`, фактическое подключение зависимостей при запуске в `src/cmd/server` и `scheme`.

### 1. Назначение и доменный контекст

Auth Service — единственный владелец identity/security state. Его граница намеренно отделена от Profile: Auth знает про credentials, роли, sessions и token жизненный цикл, но не должен хранить рабочие должности, бригады, адреса заявок и прочую предметную модель.

**Что принадлежит Auth**
- account identity: email/username;
- password hash;
- account active/email-verified state;
- roles;
- sessions;
- access JWT issuance;
- refresh-token rotation;
- verification/reset one-time tokens;
- signing/JWKS boundary;
- authentication events.

**Что не принадлежит Auth**
- ФИО/телефон/рабочий профиль — [Profile Service](profile.md);
- department membership — Profile/Department;
- authorization rules конкретного домена — соответствующий domain service.

### 2. Внутреннее строение

Фактическая структура следует layered design:

```text
gRPC Handler
   ↓ protobuf ↔ domain DTO mapping
Service layer
   ↓ business/security rules
Repository / Tx repository
   ↓
PostgreSQL
```

Cross-cutting components:
- mail service для verification/reset;
- JWT signer/JWKS;
- idempotency support;
- Транзакционный Outbox relay;
- request-id/Централизованные логи/telemetry;
- graceful shutdown.

### 3. доменная модель

Основные Go-модели: `User`, `Session`, `RefreshToken`, `OneTimeToken`, `UserAuthInfo`.  
`RegisterInput/LoginInput/...` являются application-command DTO, а не DB entities.

Token types:

```text
email_verification
password_reset
```

Access token не хранится в PostgreSQL. Он проверяется криптографически. Stateful security state находится в sessions/refresh token records.

### 4. Модель данных

```entity-relationship-diagram
notation crows-feet
typeface clean
users [icon: user, color: blue] {
  id uuid pk
  email varchar unique
  username varchar unique
  password_hash text
  email_verified bool
  is_active bool
  created_at timestamptz
  updated_at timestamptz
}
sessions [icon: monitor, color: blue] {
  id uuid pk
  user_id uuid fk
  client_id varchar
  ip inet
  user_agent text
  is_revoked bool
  expires_at timestamptz
}
refresh_tokens [icon: key, color: orange] {
  id uuid pk
  user_id uuid fk
  session_id uuid fk
  token_hash text unique
  is_revoked bool
  used_at timestamptz
  replaced_by_token_id uuid
  expires_at timestamptz
}
roles [icon: shield, color: purple] {
  id uuid pk
  name varchar unique
  description text
}
user_roles {
  user_id uuid pk
  role_id uuid pk
  assigned_at timestamptz
}
one_time_tokens [icon: key-round, color: orange] {
  id uuid pk
  user_id uuid fk
  token_hash text unique
  type varchar
  expires_at timestamptz
  used_at timestamptz
}
outbox_events [icon: send, color: green] {
  id uuid pk
  aggregate_id uuid
  event_type varchar
  payload jsonb
  status varchar
}
users.id < sessions.user_id
users.id < refresh_tokens.user_id
sessions.id < refresh_tokens.session_id
users.id < user_roles.user_id
roles.id < user_roles.role_id
users.id < one_time_tokens.user_id
```


#### `users`

Корневая таблица учётных записей Auth Service.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, `gen_random_uuid()` | Стабильный ID пользователя, который передаётся в остальные сервисы как логическая ссылка. |
| `email` | `VARCHAR(255)` | NOT NULL, UNIQUE | Логин/канал связи пользователя; uniqueness обеспечивает одну учётную запись на email. |
| `username` | `VARCHAR(100)` | NOT NULL, UNIQUE | Человекочитаемое имя учётной записи. |
| `password_hash` | `TEXT` | NOT NULL | bcrypt hash пароля. Raw password никогда не сохраняется. |
| `email_verified` | `BOOLEAN` | NOT NULL, default `false` | Флаг завершённого email verification flow. |
| `is_active` | `BOOLEAN` | NOT NULL, default `true` | Глобально отключает возможность аутентификации без удаления account history. |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, default `now()` | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMPTZ` | NOT NULL, default `now()` | Время последнего изменения записи. |

#### `sessions`

Отдельная server-side сущность входа с конкретного клиента/устройства.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, `gen_random_uuid()` | Session ID попадает в access-token claims и связывает refresh tokens с конкретным login. |
| `user_id` | `UUID` | FK → `users.id`, ON DELETE CASCADE | Логический/локальный идентификатор пользователя; если FK не объявлен, владелец пользователя находится в Auth Service. |
| `client_id` | `VARCHAR(100)` | NOT NULL | Логический ID клиента/device/application; позволяет различать параллельные sessions. |
| `ip` | `INET` | NULL | IP при входе/refresh; полезен для security audit. |
| `user_agent` | `TEXT` | NULL | User-Agent клиента. |
| `is_revoked` | `BOOLEAN` | NOT NULL, default `false` | Soft revoke вместо физического удаления. |
| `revoked_at` | `TIMESTAMPTZ` | NULL | Когда session была отозвана. |
| `expires_at` | `TIMESTAMPTZ` | NOT NULL | Server-side срок жизни session. |
| `last_seen_at` | `TIMESTAMPTZ` | NULL | Последняя подтверждённая активность/refresh. |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, default `now()` | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |

**Индексы и типовые запросы**

- `idx_sessions_user_id` — быстрый поиск всех sessions пользователя для logout-all.
- `idx_sessions_client_id` — поиск/диагностика session по client.
- `idx_sessions_is_revoked` и `idx_sessions_expires_at` — cleanup и проверки active state.

#### `refresh_tokens`

Хранит только hash refresh token и rotation chain.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, `gen_random_uuid()` | Primary key сущности. |
| `user_id` | `UUID` | FK → `users.id`, CASCADE | Логический/локальный идентификатор пользователя; если FK не объявлен, владелец пользователя находится в Auth Service. |
| `session_id` | `UUID` | FK → `sessions.id`, CASCADE | Жёстко привязывает refresh token к session. |
| `token_hash` | `TEXT` | NOT NULL, UNIQUE | Hash opaque refresh token; утечка DB не раскрывает usable raw token. |
| `is_revoked` | `BOOLEAN` | NOT NULL, default `false` | Булевый флаг состояния/поведения. |
| `revoked_at` | `TIMESTAMPTZ` | NULL | Timestamp доменного события/изменения состояния. |
| `expires_at` | `TIMESTAMPTZ` | NOT NULL | Время истечения срока действия записи/токена/резерва. |
| `used_at` | `TIMESTAMPTZ` | NULL | Отмечает уже использованный token и помогает обнаружить replay. |
| `replaced_by_token_id` | `UUID` | self FK → `refresh_tokens.id`, SET NULL | Связывает старый token с новым при rotation. |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, default `now()` | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |

#### `roles`

Справочник системных ролей.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, `gen_random_uuid()` | Primary key сущности. |
| `name` | `VARCHAR(50)` | NOT NULL, UNIQUE | Стабильный role code, попадающий в JWT/actor context. |
| `description` | `TEXT` | NULL | Описание назначения роли. |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, default `now()` | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |

#### `user_roles`

Many-to-many связь account ↔ role.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `user_id` | `UUID` | PK(part), FK → `users.id`, CASCADE | Логический/локальный идентификатор пользователя; если FK не объявлен, владелец пользователя находится в Auth Service. |
| `role_id` | `UUID` | PK(part), FK → `roles.id`, CASCADE | Идентификатор связанной сущности. |
| `assigned_at` | `TIMESTAMPTZ` | NOT NULL, default `now()` | Когда роль была назначена. |

#### `one_time_tokens`

Одноразовые токены email verification/password reset.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, `gen_random_uuid()` | Primary key сущности. |
| `user_id` | `UUID` | FK → `users.id`, CASCADE | Логический/локальный идентификатор пользователя; если FK не объявлен, владелец пользователя находится в Auth Service. |
| `token_hash` | `TEXT` | NOT NULL, UNIQUE | В БД хранится только hash opaque token. |
| `type` | `VARCHAR(64)` | NOT NULL | `email_verification` или `password_reset`. |
| `expires_at` | `TIMESTAMPTZ` | NOT NULL | Время истечения срока действия записи/токена/резерва. |
| `used_at` | `TIMESTAMPTZ` | NULL | Non-null означает, что token больше нельзя применить. |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, default `now()` | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |

**Индексы и типовые запросы**

- `idx_one_time_tokens_user_id` — invalidate/search tokens пользователя.
- `idx_one_time_tokens_type` — выборка по назначению.
- `idx_one_time_tokens_expires_at` — expiry cleanup.

#### `signing_keys`

Историческая/ротационная модель JWT signing keys.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, `gen_random_uuid()` | Primary key сущности. |
| `kid` | `VARCHAR(100)` | NOT NULL, UNIQUE | JWT Key ID для выбора public key/JWKS. |
| `algorithm` | `VARCHAR(20)` | NOT NULL | Алгоритм подписи. |
| `public_key_pem` | `TEXT` | NOT NULL | Публичная часть ключа. |
| `private_key_pem` | `TEXT` | NOT NULL | Приватная часть signing key. Это чувствительные данные. |
| `is_active` | `BOOLEAN` | NOT NULL, default `false` | Какой ключ используется для новых JWT. |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, default `now()` | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `expires_at` | `TIMESTAMPTZ` | NULL | Окончание жизненного цикла ключа. |

**Индексы и типовые запросы**

- `idx_signing_keys_is_active` — быстрый выбор active key.

**Замечания**

В текущем Kubernetes deployment JWT private/public PEM также передаются через Secrets. Таблица signing keys показывает предусмотренную модель key rotation, но фактический среда выполнения path следует сверять с текущей конфигурацией Auth.

#### `outbox_events`

Транзакционный Outbox для надёжной публикации auth доменные события.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `aggregate_type` | `VARCHAR(100)` | NOT NULL | Тип aggregate, например user/session. |
| `aggregate_id` | `UUID` | NOT NULL | ID aggregate. |
| `event_type` | `VARCHAR(100)` | NOT NULL | Тип доменного/интеграционного события. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять event contract без жёсткой табличной схемы. |
| `status` | `VARCHAR(50)` | default `PENDING`, CHECK | `PENDING \| PROCESSING \| SENT \| FAILED`. |
| `attempts` | `INT` | default `0` | Количество попыток обработки/доставки; используется повторная попытка/backoff логикой. |
| `last_error` | `TEXT` | NULL | Последняя техническая ошибка; нужна для диагностики и повторная попытка policy. |
| `next_attempt_at` | `TIMESTAMP` | default `now()` | Не раньше какого момента обработчик может повторить обработку. |
| `locked_at` | `TIMESTAMP` | NULL | Время захвата записи обработчик-ом; помогает координировать конкурентных потребители/обработчики. |
| `created_at` | `TIMESTAMP` | default `now()` | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `sent_at` | `TIMESTAMP` | NULL | Время успешной публикации/доставки. |

**Индексы и типовые запросы**

- `outbox_events_retry_idx(status,next_attempt_at,created_at)` — обработчик queue.
- `idx_outbox_events_aggregate_id` — поиск событий aggregate.
- `idx_outbox_events_event_type` — диагностика/операционные выборки.

#### `idempotency_keys`

Сохраняет состояние idempotent write request.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, `gen_random_uuid()` | Primary key сущности. |
| `actor_key` | `VARCHAR(128)` | NOT NULL, default `''` | Стабильный ключ инициатора для scope идемпотентности. |
| `operation` | `VARCHAR(100)` | NOT NULL | Имя бизнес-операции, к которой относится idempotency key. |
| `idempotency_key` | `VARCHAR(128)` | NOT NULL | Ключ повтора запроса, присланный caller-ом. |
| `request_hash` | `VARCHAR(128)` | NOT NULL | Hash нормализованного запроса; позволяет обнаружить повторное использование ключа с другим payload. |
| `status` | `VARCHAR(32)` | default `PROCESSING`, CHECK | `PROCESSING \| COMPLETED \| FAILED`. |
| `response` | `JSONB` | NULL | Сохранённый результат завершённой идемпотентной операции. |
| `error` | `TEXT` | NULL | Сохранённая ошибка операции или генерации. |
| `resource_type` | `VARCHAR(100)` | NULL | Тип созданного/изменённого ресурса. |
| `resource_id` | `UUID` | NULL | ID созданного/изменённого ресурса. |
| `created_at` | `TIMESTAMP` | default `now()` | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMP` | default `now()` | Время последнего изменения записи. |
| `expires_at` | `TIMESTAMP` | default `now()+24h` | Время истечения срока действия записи/токена/резерва. |

**Индексы и типовые запросы**

- UNIQUE `(actor_key, operation, idempotency_key)` — одна операция на key в actor scope.
- `expires_at` — cleanup старых результатов.
- `status` — polling/recovery зависших PROCESSING записей.


### 5. Методы сервиса

| Метод | Назначение | Ключевые side effects |
| --- | --- | --- |
| `Register` | Создаёт account после validation/uniqueness/password hashing. | `users`; verification token/mail; доменное событие. |
| `Login` | Проверяет credentials и создаёт отдельную session. | `sessions`, `refresh_tokens`, access JWT. |
| `Refresh` | Выполняет refresh-token rotation. | Отзывает/помечает old token, создаёт новый token pair. |
| `Logout` | Отзывает одну session. | Session + все её refresh tokens становятся revoked. |
| `LogoutAll` | Отзывает все sessions пользователя. | Массовая invalidation refresh/session state. |
| `GetUserAuthInfo` | Возвращает identity модель для чтения. | Чтение user + roles/permissions. |
| `GetJWKS` | Отдаёт публичный key material. | Не раскрывает private key. |
| `ChangePassword` | Проверяет old password и меняет bcrypt hash. | Может инвалидировать текущий/all sessions. |
| `SendVerification` | Выпускает новый verification token. | Инвалидирует старые usable tokens; отправляет email. |
| `VerifyEmail` | Поглощает one-time token. | `email_verified=true`, token `used_at`. |
| `RequestPasswordReset` | Создаёт password-reset token. | Email dispatch; anti-enumeration semantics должны сохраняться. |
| `ResetPassword` | Меняет пароль по reset token. | Отзывает все sessions/refresh tokens. |


### 6. Login flow

```sequence-diagram
typeface clean
autoNumber on
Client [icon: user] > Gateway [icon: gateway]: POST /auth/login
Gateway > Auth [icon: server]: Login(email,password,client metadata)
Auth > PostgreSQL [icon: postgresql]: Load user + roles
Auth > Auth: bcrypt.CompareHashAndPassword
Auth > PostgreSQL: Create session
Auth > Auth: Sign RSA access JWT
Auth > Auth: Generate opaque refresh token
Auth > PostgreSQL: Store refresh token hash
Auth > Gateway: access + refresh + session_id
Gateway > Client: tokens
```


Главная причина хранить session отдельно от refresh token — возможность отозвать конкретное устройство, вести жизненный цикл client login и связывать цепочку rotation с одной server-side security boundary.

### 7. Refresh-token rotation

```sequence-diagram
typeface clean
autoNumber on
Client > Gateway: POST /auth/refresh
Gateway > Auth: Refresh(raw refresh token)
Auth > Auth: Hash supplied token
Auth > PostgreSQL: Find refresh token + session
alt [label: token/session valid] {
  Auth > PostgreSQL: Mark old token used/revoked
  Auth > Auth: Generate new token pair
  Auth > PostgreSQL: Store new refresh hash + replacement chain
  Auth > Gateway: New access + refresh
}
else [label: expired/revoked/replayed] {
  Auth > Gateway: Unauthenticated / invalid token
}
```


`used_at` + `replaced_by_token_id` позволяют отличить нормальную rotation от повторного использования старого token. Это значительно сильнее простой модели «долгоживущий refresh token без состояния».

### 8. JWT/JWKS security model

- private RSA key принадлежит Auth;
- API Gateway не должен иметь private key;
- Gateway локально проверяет access token public key;
- в JWT передаются user/session/roles и стандартные claims;
- downstream сервисы получают actor context после Gateway validation;
- sensitive operations всё равно обязаны выполнять собственные role/domain checks.

### 9. Idempotency

Write operation может быть обёрнута ключом `(actor_key, operation, idempotency_key)`. `request_hash` защищает от опасного случая, когда caller повторно использует тот же key для другого payload. Завершённый result можно вернуть повторно без второго side effect.

### 10. Events and consistency

Auth пишет domain mutation и `outbox_events` в одной PostgreSQL transaction, после чего relay публикует в Kafka topic `auth.events.v1`.

Это даёт **at-least-once delivery** на границе производитель событий → Kafka. потребители должны оставаться idempotent.

### 11. Security and отказ considerations

- Raw password, raw refresh/reset/verification token нельзя логировать.
- Refresh token хранится только как hash.
- Logout не требует физического удаления security history.
- Password reset должен revoke все sessions, потому что считается recovery event.
- Failed mail delivery не должен приводить к сохранению raw token.
- Cleanup jobs должны удалять expired idempotency/one-time/session records с учётом audit policy.
- Таблица `signing_keys` содержит private PEM и потому требует особенно строгого доступа, если реально используется среда выполнения-ом.


## Profile Service

### Структура исходного кода

Основные файлы, определяющие фактическую реализацию этого доменный контекст:

```text
Profile_Service/
├── models/                 domain structures, enums, input/result DTO
├── src/core/service/       business/application logic
├── src/core/repository/    persistence queries and transactional operations
├── src/core/handler/       gRPC transport mapping (если выделен отдельной папкой)
├── src/cmd/server/         bootstrap, dependencies, workers/consumers
└── scheme/                 SQL/ClickHouse migrations
```

При расхождении старого README с реализацией приоритет имеют `models`, `src/core/service`, фактическое подключение зависимостей при запуске в `src/cmd/server` и `scheme`.

### 1. Назначение и зона ответственности

Profile Service владеет **персональным и рабочим представлением пользователя**, но сознательно не владеет credentials и ролями — это Auth Service. Он также не владеет departments и глобальным skills catalogue: они являются логическими ссылками на Department и Brigade.

Главное разделение модели:

```text
Auth User
   |
   | logical user_id
   v
UserProfile        — гражданские/контактные данные
   |
   | 1:1
   v
WorkProfile        — рабочая сущность
   |
   +-- Department logical reference
   +-- Certifications
   +-- Effective Skill Grants
```

### 2. Internal layers

```text
gRPC Handler
   ↓
UserProfileService / WorkProfileService / CertificationService / InternalService
   ↓
Repositories + transactional helpers
   ↓
PostgreSQL
```

External sync dependencies:
- Auth — account/user validation where required;
- Department — active department validation.

Async output:
- `profiles.events.v1` through outbox.

Brigade consumes profile events to maintain обработчик/member skill projection.

### 3. Core domain rules

- Один Auth user имеет максимум один `UserProfile`.
- Один `UserProfile` имеет максимум один `WorkProfile`.
- обработчик относится к одному department at a time.
- `PHONE` как preferred contact method требует phone.
- `INACTIVE` work profile может иметь `deactivated_at`; active statuses не должны хранить ложный deactivation timestamp.
- Certification становится источником skills только после `VERIFIED`.
- Revoke/expire certification должен revoke derived skill grants.
- Manual grant и certification grant различаются через `source_type`.
- Cross-service IDs не оформляются FK к чужим databases.

### 4. Модель данных

```entity-relationship-diagram
notation crows-feet
typeface clean
user_profiles [icon: user, color: blue] {
  id uuid pk
  user_id uuid unique
  full_name varchar
  phone varchar
  avatar_file_id uuid
  preferred_contact_method varchar
}
work_profiles [icon: briefcase, color: blue] {
  id uuid pk
  user_profile_id uuid fk unique
  department_id uuid
  employee_number varchar unique
  position varchar
  status varchar
  deactivated_at timestamptz
}
work_profile_status_history [icon: history, color: gray] {
  id uuid pk
  work_profile_id uuid fk
  from_status varchar
  to_status varchar
  reason text
  changed_by_user_id uuid
}
certification_types [icon: badge-check, color: purple] {
  id uuid pk
  code varchar unique
  name varchar
  default_validity_days int
  requires_file bool
  active bool
}
certification_type_skills {
  id uuid pk
  certification_type_id uuid fk
  skill_id uuid
  proficiency_level varchar
  active bool
}
work_profile_certifications [icon: file-check, color: orange] {
  id uuid pk
  work_profile_id uuid fk
  certification_type_id uuid fk
  status varchar
  certificate_file_id uuid
  verified_by_user_id uuid
  verified_at timestamptz
}
work_profile_skill_grants [icon: sparkles, color: green] {
  id uuid pk
  work_profile_id uuid fk
  skill_id uuid
  source_type varchar
  source_id uuid
  valid_until timestamptz
  active bool
}
user_profiles.id < work_profiles.user_profile_id
work_profiles.id < work_profile_status_history.work_profile_id
work_profiles.id < work_profile_certifications.work_profile_id
certification_types.id < work_profile_certifications.certification_type_id
certification_types.id < certification_type_skills.certification_type_id
work_profiles.id < work_profile_skill_grants.work_profile_id
```


#### `user_profiles`

Гражданский/общий профиль. Один `UserProfile` на один Auth user.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, `gen_random_uuid()` | Primary key сущности. |
| `user_id` | `UUID` | NOT NULL; unique index | логическая ссылка на Auth Service. Unique index обеспечивает 1:1 account ↔ profile. |
| `full_name` | `VARCHAR(255)` | NOT NULL; trim length 2..255 | ФИО/отображаемое имя пользователя. |
| `phone` | `VARCHAR(32)` | NULL; regexp `+` + 8..15 digits | Телефон; нужен только если пользователь его указал. |
| `avatar_file_id` | `UUID` | NULL | логическая ссылка на File Service object metadata. |
| `preferred_contact_method` | `VARCHAR(16)` | default `EMAIL`; CHECK `EMAIL\|PHONE\|PUSH` | Предпочитаемый канал связи. `PHONE` требует non-null phone. |
| `created_at` | `TIMESTAMPTZ` | default `now()` | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMPTZ` | default `now()` | Время последнего изменения записи. |

**Индексы и типовые запросы**

- `user_profiles_user_id_uidx` — 1 profile per Auth user.
- `lower(full_name)` — case-insensitive search.
- `phone` partial index — поиск только non-null phones.
- `avatar_file_id` partial index — связи с File.
- `created_at/updated_at` — pagination/sort.

#### `work_profiles`

Рабочее расширение UserProfile. Один work profile на один user profile.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, `gen_random_uuid()` | Primary key сущности. |
| `user_profile_id` | `UUID` | FK → user_profiles, CASCADE; unique index | 1:1 extension гражданского профиля. |
| `department_id` | `UUID` | NOT NULL | логическая ссылка на Department Service; один обработчик закреплён за одним department. |
| `employee_number` | `VARCHAR(64)` | NULL; case-insensitive unique when non-null | Табельный/служебный номер. |
| `position` | `VARCHAR(128)` | NOT NULL; trim length 2..128 | Должность работника. |
| `status` | `VARCHAR(32)` | default `ACTIVE`; CHECK | `ACTIVE \| INACTIVE \| ON_SHIFT \| OFF_SHIFT \| SUSPENDED`. |
| `deactivated_at` | `TIMESTAMPTZ` | NULL; допускается при INACTIVE | Время деактивации профиля. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- `department_id` и `(department_id,status)` — staff lists и operational filtering.
- `employee_number` case-insensitive unique — не допускает дубли табельного номера.
- `status`, `position`, timestamps — фильтры и сортировки.

#### `work_profile_status_history`

Неизменяемая бизнес-история смены рабочего статуса.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `work_profile_id` | `UUID` | FK → work_profiles, CASCADE | Идентификатор рабочего профиля. |
| `from_status` | `VARCHAR(32)` | NULL, CHECK |  |
| `to_status` | `VARCHAR(32)` | NOT NULL, CHECK |  |
| `reason` | `TEXT` | default `''` | Причина перехода. |
| `changed_by_user_id` | `UUID` | NULL | Actor, инициировавший изменение. |
| `request_id` | `VARCHAR(128)` | NULL | Correlation с edge request. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |

**Индексы и типовые запросы**

- `(work_profile_id, created_at DESC)` — timeline профиля.
- `to_status` — поиск переходов по типу.
- `changed_by_user_id`, `request_id` — аудит/инцидент investigation.

#### `certification_types`

Справочник типов сертификатов/квалификаций.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `code` | `VARCHAR(64)` | NOT NULL; unique on lower(code) | Стабильный машинный идентификатор типа. |
| `name` | `VARCHAR(255)` | NOT NULL | Человекочитаемое название. |
| `description` | `TEXT` | NULL |  |
| `default_validity_days` | `INTEGER` | NULL; >0 | Срок действия по умолчанию. |
| `requires_file` | `BOOLEAN` | default true | Обязательно ли прикладывать File Service document. |
| `active` | `BOOLEAN` | default true | Можно ли использовать type для новых certifications. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

#### `certification_type_skills`

Какие skill capabilities даёт подтверждённый тип сертификата.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `certification_type_id` | `UUID` | FK → certification_types, CASCADE | Идентификатор связанной сущности. |
| `skill_id` | `UUID` | NOT NULL | логическая ссылка на глобальный skill catalogue Brigade Service. |
| `proficiency_level` | `VARCHAR(64)` | NULL | Опциональная градация квалификации. |
| `active` | `BOOLEAN` | default true | Soft-disable mapping без удаления истории. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- Partial UNIQUE `(certification_type_id,skill_id) WHERE active=true` — одна активная mapping.
- `skill_id` — поиск certifications, дающих конкретный skill.

#### `work_profile_certifications`

Конкретные сертификаты конкретного работника.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `work_profile_id` | `UUID` | FK → work_profiles, CASCADE | Идентификатор рабочего профиля. |
| `certification_type_id` | `UUID` | FK → certification_types | Идентификатор связанной сущности. |
| `certificate_number` | `VARCHAR(128)` | NULL | Номер документа. |
| `issuer` | `VARCHAR(255)` | NULL | Кем выдан. |
| `issued_at` | `DATE` | NULL | Дата выдачи. |
| `expires_at` | `DATE` | NULL; >= issued_at | Дата окончания действия. |
| `status` | `VARCHAR(32)` | default `PENDING`; CHECK | `PENDING \| VERIFIED \| REJECTED \| EXPIRED \| REVOKED`. |
| `certificate_file_id` | `UUID` | NULL | логическая ссылка на File Service. |
| `verified_by_user_id` | `UUID` | NULL; required for VERIFIED | Кто подтвердил. |
| `verified_at` | `TIMESTAMPTZ` | NULL; required for VERIFIED | Когда подтверждено. |
| `rejection_reason` | `TEXT` | NULL | Причина отказа. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- `work_profile_id` — certification list обработчик-а.
- `certification_type_id` — отчёты по типам.
- `status`/`expires_at` — verification/expiration обработчик.
- `certificate_file_id` — связь с File.

#### `work_profile_skill_grants`

Нормализованное представление эффективных skills работника.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `work_profile_id` | `UUID` | FK → work_profiles, CASCADE | Идентификатор рабочего профиля. |
| `skill_id` | `UUID` | NOT NULL | логическая ссылка на Brigade skill catalogue. |
| `source_type` | `VARCHAR(32)` | CHECK `MANUAL\|CERTIFICATION` | Откуда взялся skill. |
| `source_id` | `UUID` | NULL; обязателен для CERTIFICATION | ID certification/source grant. |
| `proficiency_level` | `VARCHAR(64)` | NULL |  |
| `valid_until` | `TIMESTAMPTZ` | NULL | Ограничение срока skill. |
| `active` | `BOOLEAN` | default true | Soft revoke. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `revoked_at` | `TIMESTAMPTZ` | NULL; required when inactive | Когда grant был отозван. |

**Индексы и типовые запросы**

- Unique active certification source prevents duplicate derived grants.
- Unique active manual `(work_profile_id,skill_id,source_type)` prevents duplicate manual skill.
- `valid_until` — expiry filtering.

#### `processed_events`

Generic inbox/dedup table для асинхронных integrations.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `event_id` | `UUID` | PK | Уникальный идентификатор события для дедупликации и идемпотентной обработки. |
| `event_type` | `VARCHAR(128)` | NOT NULL | Тип доменного/интеграционного события. |
| `source_service` | `VARCHAR(128)` | NOT NULL | производитель событий/Источник истины. |
| `processed_at` | `TIMESTAMPTZ` | default now() | Время, когда потребитель закончил обработку события. |

**Индексы и типовые запросы**

- `source_service` — audit/filter.
- `processed_at` — срок хранения/cleanup.

#### `outbox_events`

Транзакционный Outbox Profile Service.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `aggregate_type` | `VARCHAR(100)` | NOT NULL |  |
| `aggregate_id` | `UUID` | NOT NULL | Идентификатор связанной сущности. |
| `event_type` | `VARCHAR(100)` | NOT NULL | Тип доменного/интеграционного события. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять event contract без жёсткой табличной схемы. |
| `status` | `VARCHAR(50)` | default PENDING | Текущее состояние сущности/процесса; допустимые значения ограничиваются доменной машина состояний. |
| `attempts` | `INT` | default 0 | Количество попыток обработки/доставки; используется повторная попытка/backoff логикой. |
| `last_error` | `TEXT` | NULL | Последняя техническая ошибка; нужна для диагностики и повторная попытка policy. |
| `next_attempt_at` | `TIMESTAMPTZ` | default now() | Не раньше какого момента обработчик может повторить обработку. |
| `locked_at` | `TIMESTAMPTZ` | NULL | Время захвата записи обработчик-ом; помогает координировать конкурентных потребители/обработчики. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `sent_at` | `TIMESTAMPTZ` | NULL | Время успешной публикации/доставки. |

**Индексы и типовые запросы**

- `(status,next_attempt_at,created_at)` — relay work queue.
- `(aggregate_type,aggregate_id)` — aggregate event history/diagnostics.
- `locked_at WHERE non-null` — recovery of stuck processing.

#### `idempotency_keys`

Idempotent write-state cache.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `actor_key` | `VARCHAR(128)` | NOT NULL | Стабильный ключ инициатора для scope идемпотентности. |
| `operation` | `VARCHAR(100)` | NOT NULL | Имя бизнес-операции, к которой относится idempotency key. |
| `idempotency_key` | `VARCHAR(128)` | NOT NULL | Ключ повтора запроса, присланный caller-ом. |
| `request_hash` | `VARCHAR(128)` | NOT NULL | Hash нормализованного запроса; позволяет обнаружить повторное использование ключа с другим payload. |
| `status` | `VARCHAR(32)` | PROCESSING/COMPLETED/FAILED | Текущее состояние сущности/процесса; допустимые значения ограничиваются доменной машина состояний. |
| `response` | `JSONB` | NULL | Сохранённый результат завершённой идемпотентной операции. |
| `error` | `TEXT` | NULL | Сохранённая ошибка операции или генерации. |
| `resource_type` | `VARCHAR(100)` | NULL | Тип созданного/изменённого ресурса. |
| `resource_id` | `UUID` | NULL | ID созданного/изменённого ресурса. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |
| `expires_at` | `TIMESTAMPTZ` | default +24h | Время истечения срока действия записи/токена/резерва. |


### 5. Main application methods

| Группа | Методы | Что делают |
| --- | --- | --- |
| User profile | `CreateUserProfile`, `GetUserProfileByID`, `GetUserProfileByUserID`, `GetMyUserProfile`, `ListUserProfiles`, `UpdateUserProfile` | CRUD/read модели общего профиля с владение/access checks. |
| Work profile | `CreateWorkProfile`, `GetWorkProfileByID`, `GetWorkProfileByUserID`, `ListWorkProfiles`, `UpdateWorkProfile`, `DeactivateWorkProfile`, `ChangeWorkProfileDepartment`, `SetWorkProfileStatus`, `GetWorkProfileStatusHistory` | Рабочий жизненный цикл, department membership и status history. |
| Internal checks | `ResolveWorkingDepartment`, `CheckProfileCanJoinBrigade` | Внутренний API для определения operational department и допуска обработчик-а в brigade. |
| Certification type | `CreateCertificationType`, `UpdateCertificationType`, `ListCertificationTypes`, `Add/Remove/ListCertificationTypeSkill` | Управление квалификационными templates и mapping на skills. |
| обработчик certifications | `Upload`, `Verify`, `Reject`, `Revoke`, `Expire`, `ListWorkProfileCertifications` | Полный жизненный цикл конкретных документов обработчик-а. |
| Effective skills | `GrantManualWorkProfileSkill`, `RevokeWorkProfileSkillGrant`, `ListEffectiveWorkProfileSkills`, `BatchList...`, `CheckWorkProfileHasSkills` | Вычислимый/материализованный skill layer для Brigade/Dispatch. |


### 6. Create/change WorkProfile flow

```sequence-diagram
typeface clean
autoNumber on
Gateway > Profile: Create/Change WorkProfile
Profile > Auth: validate user/account when needed
Profile > Department: GetDepartmentByID
Department > Profile: ACTIVE department
Profile > PostgreSQL: transaction
Profile > PostgreSQL: work_profile + status/history + outbox
Profile > Gateway: result
```


Department validation находится в Profile service orchestration, поэтому foreign key на чужую DB не нужен. Это сохраняет автономность доменный контекст и позволяет потом заменить sync validation на projection без миграции DB constraints.

### 7. Certification verification and derived skills

```sequence-diagram
typeface clean
autoNumber on
Admin [icon: user] > Gateway [icon: gateway]: Verify certification
Gateway > Profile [icon: server]: VerifyWorkProfileCertification
Profile > PostgreSQL [icon: postgresql]: Lock/load certification
Profile > Profile: validate PENDING + permissions
Profile > PostgreSQL: mark VERIFIED
Profile > PostgreSQL: load certification_type_skills
loop [label: each mapped skill] {
  Profile > PostgreSQL: create skill grant(source=CERTIFICATION)
}
Profile > PostgreSQL: append outbox event
Profile > Gateway: certification + skill grants
Profile --> Kafka [icon: kafka]: profile event via outbox relay
Kafka --> Brigade [icon: server]: update worker-skill projection
```


`work_profile_skill_grants` — важная таблица: она отделяет **факт действующего capability** от документа, который этот capability породил. Благодаря этому проверка skills не обязана каждый раз выполнять сложный join по certifications/type mappings.

### 8. Access-control model

Profile methods получают:
- actor user ID;
- actor roles;
- при необходимости вычисляют actor department.

Типовые правила:
- пользователь редактирует свой UserProfile;
- административные роли могут читать/изменять более широкий scope;
- обработчик list/read обычно ограничивается department boundary;
- certification verification — privileged operation;
- internal methods должны использоваться доверенными service callers.

### 9. Event consistency

Domain mutation + outbox event должны попадать в одну transaction. Kafka потребители используют event ID/inbox semantics, чтобы повторная доставка не создавала duplicate state.

Profile events нужны прежде всего Brigade Service, чтобы не делать synchronous Profile lookup в каждом operational check.

### 10. отказ modes

- Auth/Department unavailable во время write validation → operation должна завершаться dependency error, а не сохранять непроверенную ссылку.
- Certification File ID является логическая ссылка: удаление/недоступность File Service не должно разрушать профильную DB transaction.
- Expiration process должен быть idempotent: повторный запуск не создаёт duplicate revoke grants.
- `processed_events` и outbox требуют срок хранения policy.
- Изменение department обработчик-а может конфликтовать с активным brigade membership; это cross-service invariant и требует event/process coordination.

### 11. Why the model is split this way

`UserProfile` не смешан с `WorkProfile`, потому что обычный пользователь системы не обязан быть сотрудником. Это также предотвращает протекание HR/operational fields в потребитель-facing profile.

`SkillGrant` отделён от `Certification`, потому что skills могут появляться из нескольких источников и иметь разные сроки действия.


## Department Service

### Структура исходного кода

Основные файлы, определяющие фактическую реализацию этого доменный контекст:

```text
Department_Service/
├── models/                 domain structures, enums, input/result DTO
├── src/core/service/       business/application logic
├── src/core/repository/    persistence queries and transactional operations
├── src/core/handler/       gRPC transport mapping (если выделен отдельной папкой)
├── src/cmd/server/         bootstrap, dependencies, workers/consumers
└── scheme/                 SQL/ClickHouse migrations
```

При расхождении старого README с реализацией приоритет имеют `models`, `src/core/service`, фактическое подключение зависимостей при запуске в `src/cmd/server` и `scheme`.

### 1. Назначение и зона ответственности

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

### 2. Internal architecture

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

### 3. доменная модель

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

### 4. Модель данных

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


#### `departments`

System of record для organizational units.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Department ID генерируется application/репозиторий данных и распространяется как логическая ссылка. |
| `name` | `VARCHAR(255)` | NOT NULL, UNIQUE | Уникальное человекочитаемое имя department. |
| `description` | `TEXT` | NOT NULL, default `''` | Описание области ответственности. |
| `status` | `VARCHAR(32)` | default `ACTIVE`, CHECK | `ACTIVE \| INACTIVE \| ARCHIVED`. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMP` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- `departments_status_idx` — operational filtering active/inactive/archived.
- `departments_created_at_idx`, `updated_at_idx` — pagination/sort.

#### `outbox_events`

Транзакционный Outbox для `departments.events.v1`.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `aggregate_type` | `VARCHAR(100)` | NOT NULL |  |
| `aggregate_id` | `UUID` | NOT NULL | Идентификатор связанной сущности. |
| `event_type` | `VARCHAR(100)` | NOT NULL | Тип доменного/интеграционного события. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять event contract без жёсткой табличной схемы. |
| `status` | `VARCHAR(50)` | PENDING/PROCESSING/SENT/FAILED | Текущее состояние сущности/процесса; допустимые значения ограничиваются доменной машина состояний. |
| `attempts` | `INT` | default 0 | Количество попыток обработки/доставки; используется повторная попытка/backoff логикой. |
| `last_error` | `TEXT` | NULL | Последняя техническая ошибка; нужна для диагностики и повторная попытка policy. |
| `next_attempt_at` | `TIMESTAMP` | default now() | Не раньше какого момента обработчик может повторить обработку. |
| `locked_at` | `TIMESTAMP` | NULL | Время захвата записи обработчик-ом; помогает координировать конкурентных потребители/обработчики. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `sent_at` | `TIMESTAMP` | NULL | Время успешной публикации/доставки. |

#### `idempotency_keys`

Идемпотентность write operations.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `actor_key` | `VARCHAR(128)` | NOT NULL | Стабильный ключ инициатора для scope идемпотентности. |
| `operation` | `VARCHAR(100)` | NOT NULL | Имя бизнес-операции, к которой относится idempotency key. |
| `idempotency_key` | `VARCHAR(128)` | NOT NULL | Ключ повтора запроса, присланный caller-ом. |
| `request_hash` | `VARCHAR(128)` | NOT NULL | Hash нормализованного запроса; позволяет обнаружить повторное использование ключа с другим payload. |
| `status` | `VARCHAR(32)` | PROCESSING/COMPLETED/FAILED | Текущее состояние сущности/процесса; допустимые значения ограничиваются доменной машина состояний. |
| `response` | `JSONB` | NULL | Сохранённый результат завершённой идемпотентной операции. |
| `error` | `TEXT` | NULL | Сохранённая ошибка операции или генерации. |
| `resource_type` | `VARCHAR(100)` | NULL | Тип созданного/изменённого ресурса. |
| `resource_id` | `UUID` | NULL | ID созданного/изменённого ресурса. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMP` | default now() | Время последнего изменения записи. |
| `expires_at` | `TIMESTAMP` | default +24h | Время истечения срока действия записи/токена/резерва. |


### 5. Методы сервиса

| Метод | Назначение | Правила |
| --- | --- | --- |
| `CreateDepartment` | Создаёт department. | Требует admin; новый department operationally ACTIVE по default. |
| `GetDepartmentByID` | Read-only lookup по UUID. | Используется также Profile/Brigade для validation. |
| `ListDepartments` | Фильтрация, pagination, sorting. | Фильтры по status/time; total count. |
| `UpdateDepartment` | Patch update name/description/status. | Admin-only; обновляются только переданные поля. |
| `DeleteDepartment` | Удаление/архивация согласно репозиторий данных semantics. | Не должно ломать логические ссылки в других сервисах. |


### 6. Create flow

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


### 7. Why no внешние ключи между базами разных сервисов

Если Profile DB имел бы FK на Department DB, это связало бы:
- availability databases;
- migration order;
- backup/restore жизненный цикл;
- scaling/автоматическое переключение при отказе;
- владение.

Текущая модель вместо этого использует synchronous validation (`GetDepartmentByID`) либо в будущем может перейти на local projection.

### 8. Events

Department публикует domain changes в:

```text
departments.events.v1
```

через outbox. потребители могут строить projection и уйти от direct lookup для read-heavy paths.

### 9. Operational concerns

- `name` unique — rename является domain-significant operation.
- Архивация предпочтительнее физического удаления.
- При архивировании department связанные work profiles/brigades/tickets автоматически не исчезают: это отдельные доменные контексты.
- Массовая деактивация зависимых сущностей должна оформляться отдельным workflow/saga, а не SQL cascade между сервисами.
- Outbox lag должен мониториться как integration health.


## Brigade Service

### Структура исходного кода

Основные файлы, определяющие фактическую реализацию этого доменный контекст:

```text
Brigade_Service/
├── models/                 domain structures, enums, input/result DTO
├── src/core/service/       business/application logic
├── src/core/repository/    persistence queries and transactional operations
├── src/core/handler/       gRPC transport mapping (если выделен отдельной папкой)
├── src/cmd/server/         bootstrap, dependencies, workers/consumers
└── scheme/                 SQL/ClickHouse migrations
```

При расхождении старого README с реализацией приоритет имеют `models`, `src/core/service`, фактическое подключение зависимостей при запуске в `src/cmd/server` и `scheme`.

### 1. Назначение и зона ответственности

Brigade Service — operational доменный контекст рабочих бригад. Он отвечает не просто за CRUD brigades, а за **готовность реального исполнителя к назначению на ticket**.

Он владеет:
- brigade aggregate;
- members и роли внутри brigade;
- availability каждого member;
- skill catalogue;
- brigade capabilities;
- schedule;
- service zones;
- state/history;
- local projections Profile/Routing/Ticket events.

Он **не владеет**:
- Auth user;
- WorkProfile;
- Department;
- Ticket;
- Route.

Их IDs — логические ссылки либо projections.

### 2. Internal architecture

```text
gRPC Handler
   |
   +--> BrigadeService
   +--> MemberService
   +--> SkillService
   +--> ScheduleService
   +--> ZoneService
             |
             v
       Repositories
             |
        PostgreSQL/PostGIS

Kafka consumers
   -> inbox tables
   -> local projections
```

Синхронные зависимости:
- Department Service;
- Profile Service.

Async dependencies:
- `profiles.events.v1`;
- `routing.events.v1`;
- `tickets.events.v1`.

производитель событий:
- `brigades.events.v1`.

### 3. Aggregate state model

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

`ACTIVE` и `AVAILABLE` — не одно и то же. `ACTIVE` описывает жизненный цикл, а `AVAILABLE/BUSY/ON_ROUTE/...` — оперативное состояние.

Member availability также отдельна:

```text
AVAILABLE
UNAVAILABLE
```

Поэтому brigade может существовать и быть active, но не быть назначаемой из-за состава, расписания, location или состояния.

### 4. Модель данных

```entity-relationship-diagram
notation crows-feet
typeface clean
brigades [icon: users, color: blue] {
  id uuid pk
  department_id uuid
  name varchar
  status varchar
  specialization varchar
}
brigade_members [icon: user, color: blue] {
  id uuid pk
  brigade_id uuid fk
  user_id uuid
  profile_id uuid
  role varchar
  active bool
  availability_status varchar
}
skills [icon: wrench, color: purple] {
  id uuid pk
  code varchar unique
  name varchar
  active bool
}
brigade_skills {
  id uuid pk
  brigade_id uuid fk
  skill_id uuid fk
  active bool
}
brigade_schedule [icon: calendar, color: orange] {
  id uuid pk
  brigade_id uuid fk
  day_of_week smallint
  starts_at time
  ends_at time
  timezone varchar
  active bool
}
brigade_zones [icon: map, color: green] {
  id uuid pk
  brigade_id uuid fk
  department_id uuid
  zone geography
  priority int
  active bool
}
brigade_member_skills [icon: sparkles, color: green] {
  id uuid pk
  brigade_id uuid fk
  member_id uuid fk
  work_profile_id uuid
  skill_id uuid
  source_grant_id uuid
  active bool
}
brigade_route_projection [icon: route, color: purple] {
  brigade_id uuid pk
  route_id uuid unique
  ticket_id uuid
  route_status varchar
  revision int
}
brigades.id < brigade_members.brigade_id
brigades.id < brigade_skills.brigade_id
skills.id < brigade_skills.skill_id
brigades.id < brigade_schedule.brigade_id
brigades.id < brigade_zones.brigade_id
brigades.id < brigade_member_skills.brigade_id
brigade_members.id < brigade_member_skills.member_id
brigades.id - brigade_route_projection.brigade_id
```


#### `brigades`

Aggregate root бригады.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, gen_random_uuid() | Primary key сущности. |
| `department_id` | `UUID` | NOT NULL | логическая ссылка на Department; задаёт organizational boundary. |
| `name` | `VARCHAR(255)` | NOT NULL | Название бригады. |
| `description` | `TEXT` | default `''` | Описание. |
| `status` | `VARCHAR(32)` | default `INACTIVE`, CHECK | `ACTIVE\|INACTIVE\|AVAILABLE\|BUSY\|ON_ROUTE\|ON_SITE\|OFFLINE\|ARCHIVED`. |
| `specialization` | `VARCHAR(255)` | NULL | Высокоуровневая специализация; не заменяет нормализованные skills. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMP` | default now() | Время последнего изменения записи. |
| `deactivated_at` | `TIMESTAMP` | NULL | Когда бригада была деактивирована. |
| `archived_at` | `TIMESTAMP` | NULL | Когда ушла в окончательный archive state. |

**Индексы и типовые запросы**

- `brigades_department_id_idx` — department scoped lists.
- `brigades_status_idx` — operational availability filtering.
- Partial UNIQUE `(department_id, lower(name)) WHERE status <> ARCHIVED` — одинаковое active имя нельзя создать дважды, архивное имя можно переиспользовать.

#### `brigade_members`

Текущий состав и operational availability отдельных участников.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `brigade_id` | `UUID` | FK → brigades, CASCADE | Логическая ссылка на Brigade Service либо локальный FK, если таблица принадлежит Brigade Service. |
| `user_id` | `UUID` | NOT NULL | Logical Auth user reference. |
| `profile_id` | `UUID` | NULL | Logical Profile reference. |
| `role` | `VARCHAR(32)` | CHECK | `LEAD\|DRIVER\|TECHNICIAN\|TRAINEE`. |
| `active` | `BOOLEAN` | default true | Soft membership жизненный цикл. |
| `availability_status` | `VARCHAR(32)` | default `AVAILABLE` | `AVAILABLE\|UNAVAILABLE`; отдельный от brigade status. |
| `availability_status_changed_at` | `TIMESTAMP` | default now() | Для operational freshness/audit. |
| `joined_at` | `TIMESTAMP` | default now() | Timestamp доменного события/изменения состояния. |
| `left_at` | `TIMESTAMP` | NULL | Когда membership закрыто. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMP` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- Partial UNIQUE `(brigade_id,user_id) WHERE active=true` — один active membership пользователя в конкретной brigade.
- Partial UNIQUE `(brigade_id,profile_id) WHERE active=true` — защита duplicate profile membership.
- `role`, `availability_status` — готовность queries.

#### `brigade_member_history`

Audit состава бригады.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `brigade_id` | `UUID` | FK → brigades | Логическая ссылка на Brigade Service либо локальный FK, если таблица принадлежит Brigade Service. |
| `member_id` | `UUID` | NULL, FK → brigade_members SET NULL | История сохраняется даже если member row исчезнет. |
| `user_id` | `UUID` | NOT NULL | Snapshot user identity. |
| `profile_id` | `UUID` | NULL | Snapshot profile reference. |
| `action` | `VARCHAR(32)` | CHECK | `ADDED\|REMOVED\|ROLE_CHANGED`. |
| `old_role` | `VARCHAR(32)` | NULL |  |
| `new_role` | `VARCHAR(32)` | NULL |  |
| `changed_by_user_id` | `UUID` | NULL | Actor. |
| `request_id` | `VARCHAR(128)` | NULL | Correlation. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |

**Индексы и типовые запросы**

- `brigade_id`, `member_id`, `user_id`, `created_at`, `request_id` indexes поддерживают audit queries.

#### `brigade_member_status_history`

История availability отдельных участников.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `brigade_id` | `UUID` | FK → brigades | Логическая ссылка на Brigade Service либо локальный FK, если таблица принадлежит Brigade Service. |
| `member_id` | `UUID` | NULL, FK → brigade_members SET NULL | Идентификатор связанной сущности. |
| `user_id` | `UUID` | NOT NULL | Логический/локальный идентификатор пользователя; если FK не объявлен, владелец пользователя находится в Auth Service. |
| `from_status` | `VARCHAR(32)` | NULL |  |
| `to_status` | `VARCHAR(32)` | NOT NULL |  |
| `reason` | `TEXT` | default `''` |  |
| `changed_by_user_id` | `UUID` | NULL | Идентификатор связанной сущности. |
| `request_id` | `VARCHAR(128)` | NULL | Correlation identifier входного запроса для трассировки цепочки операций. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |

#### `skills`

Глобальный каталог skills, которым владеет Brigade Service.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `code` | `VARCHAR(100)` | NOT NULL; unique lower(code) | Стабильный machine code skill. |
| `name` | `VARCHAR(255)` | NOT NULL |  |
| `description` | `TEXT` | default `''` |  |
| `active` | `BOOLEAN` | default true | Soft deactivate без разрушения истории. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMP` | default now() | Время последнего изменения записи. |

#### `brigade_skills`

Явные capabilities целой бригады.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `brigade_id` | `UUID` | FK → brigades | Логическая ссылка на Brigade Service либо локальный FK, если таблица принадлежит Brigade Service. |
| `skill_id` | `UUID` | FK → skills RESTRICT | Идентификатор связанной сущности. |
| `active` | `BOOLEAN` | default true | Булевый флаг состояния/поведения. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMP` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- Partial UNIQUE `(brigade_id,skill_id) WHERE active=true` — один active capability.

**Замечания**

Это capability aggregate-level. Он не обязан автоматически равняться union skills всех members; такая политика может быть отдельным business rule.

#### `brigade_schedule`

Рабочие интервалы бригады.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `brigade_id` | `UUID` | FK → brigades | Логическая ссылка на Brigade Service либо локальный FK, если таблица принадлежит Brigade Service. |
| `day_of_week` | `SMALLINT` | 1..7 | День недели. |
| `starts_at` | `TIME` | NOT NULL | Timestamp доменного события/изменения состояния. |
| `ends_at` | `TIME` | NOT NULL; starts_at != ends_at | Timestamp доменного события/изменения состояния. |
| `timezone` | `VARCHAR(64)` | default `Europe/Moscow` | Timezone обязательна, иначе расписание неоднозначно. |
| `active` | `BOOLEAN` | default true | Булевый флаг состояния/поведения. |
| `valid_from` | `DATE` | NULL | Начало периода действия schedule. |
| `valid_to` | `DATE` | NULL; >= valid_from |  |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMP` | default now() | Время последнего изменения записи. |

#### `brigade_status_history`

История машина состояний brigade.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `brigade_id` | `UUID` | FK → brigades | Логическая ссылка на Brigade Service либо локальный FK, если таблица принадлежит Brigade Service. |
| `from_status` | `VARCHAR(32)` | NULL, CHECK |  |
| `to_status` | `VARCHAR(32)` | NOT NULL, CHECK |  |
| `reason` | `TEXT` | default `''` |  |
| `changed_by_user_id` | `UUID` | NULL | Идентификатор связанной сущности. |
| `request_id` | `VARCHAR(128)` | NULL | Correlation identifier входного запроса для трассировки цепочки операций. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |

#### `brigade_zones`

PostGIS service areas конкретной brigade.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `brigade_id` | `UUID` | FK → brigades | Логическая ссылка на Brigade Service либо локальный FK, если таблица принадлежит Brigade Service. |
| `department_id` | `UUID` | NOT NULL | Denormalized logical department для scoped geo queries. |
| `name` | `VARCHAR(255)` | NOT NULL |  |
| `zone` | `GEOGRAPHY(GEOMETRY,4326)` | NOT NULL; Polygon/MultiPolygon | WGS84 зона обслуживания. |
| `priority` | `INT` | default 0 | Приоритет overlapping zones. |
| `active` | `BOOLEAN` | default true | Булевый флаг состояния/поведения. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMP` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- `zone` GiST — spatial point-in-polygon queries.
- `department_id`, `brigade_id`, `active`, `priority` — scoped selection.

#### `inbox_events`

Inbox для Profile events.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `event_id` | `UUID` | PK | Уникальный идентификатор события для дедупликации и идемпотентной обработки. |
| `source_service` | `VARCHAR(100)` | NOT NULL |  |
| `topic` | `VARCHAR(255)` | NOT NULL | Kafka topic-источник или назначение события. |
| `partition_id` | `INTEGER` | NOT NULL | Kafka partition, из которой получено событие. |
| `message_offset` | `BIGINT` | NOT NULL | Kafka offset; вместе с topic/partition используется для дедупликации. |
| `event_type` | `VARCHAR(128)` | NOT NULL | Тип доменного/интеграционного события. |
| `event_version` | `INTEGER` | default 1 |  |
| `occurred_at` | `TIMESTAMPTZ` | NOT NULL | Timestamp доменного события/изменения состояния. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять event contract без жёсткой табличной схемы. |
| `processed_at` | `TIMESTAMPTZ` | default now() | Время, когда потребитель закончил обработку события. |

**Индексы и типовые запросы**

- UNIQUE `(topic,partition_id,message_offset)` — broker-position dedup.
- `event_id` PK — semantic event dedup.

#### `brigade_member_skills`

Локальная projection effective skills членов brigade из Profile events.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `brigade_id` | `UUID` | FK → brigades | Логическая ссылка на Brigade Service либо локальный FK, если таблица принадлежит Brigade Service. |
| `member_id` | `UUID` | FK → brigade_members | Идентификатор связанной сущности. |
| `work_profile_id` | `UUID` | NOT NULL | Source обработчик profile. |
| `skill_id` | `UUID` | NOT NULL | Идентификатор связанной сущности. |
| `source_grant_id` | `UUID` | NOT NULL | ID Profile skill grant. |
| `proficiency_level` | `VARCHAR(100)` | NULL |  |
| `valid_until` | `TIMESTAMPTZ` | NULL |  |
| `active` | `BOOLEAN` | default true | Булевый флаг состояния/поведения. |
| `work_profile_active` | `BOOLEAN` | default true | Projection work-profile жизненный цикл. |
| `source_occurred_at` | `TIMESTAMPTZ` | NOT NULL | Event ordering/freshness. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- UNIQUE `(member_id,source_grant_id)` — один projected grant.
- Partial `(brigade_id,skill_id) WHERE active=true` — готовность lookup.
- `work_profile_id` — rebuild/reconciliation по обработчик.

#### `routing_inbox_events`

Dedup inbox routing events.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `event_id` | `UUID` | PK | Уникальный идентификатор события для дедупликации и идемпотентной обработки. |
| `event_type` | `VARCHAR(128)` | NOT NULL | Тип доменного/интеграционного события. |
| `topic` | `VARCHAR(255)` | NOT NULL | Kafka topic-источник или назначение события. |
| `partition_id` | `INT` | NOT NULL | Kafka partition, из которой получено событие. |
| `message_offset` | `BIGINT` | NOT NULL | Kafka offset; вместе с topic/partition используется для дедупликации. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять event contract без жёсткой табличной схемы. |
| `processed_at` | `TIMESTAMP` | default now() | Время, когда потребитель закончил обработку события. |

#### `brigade_route_projection`

Текущий route state бригады, полученный асинхронно от Routing.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `brigade_id` | `UUID` | PK, FK → brigades | Одна текущий route projection на brigade. |
| `route_id` | `UUID` | NOT NULL, UNIQUE | Route aggregate ID. |
| `ticket_id` | `UUID` | NOT NULL | Логическая ссылка на Ticket Service либо локальный FK внутри Ticket domain. |
| `route_status` | `VARCHAR(32)` | CHECK | `PLANNED\|ACTIVE\|COMPLETED\|CANCELLED`. |
| `revision` | `INT` | NOT NULL | Version для защиты от stale event. |
| `source_updated_at` | `TIMESTAMPTZ` | NOT NULL | Timestamp source aggregate. |
| `updated_at` | `TIMESTAMP` | default now() | Когда projection обновилась. |

#### `ticket_inbox_events`

Dedup inbox ticket жизненный цикл events.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `event_id` | `UUID` | PK | Уникальный идентификатор события для дедупликации и идемпотентной обработки. |
| `event_type` | `VARCHAR(128)` | NOT NULL | Тип доменного/интеграционного события. |
| `topic` | `VARCHAR(255)` | NOT NULL | Kafka topic-источник или назначение события. |
| `partition_id` | `INT` | NOT NULL | Kafka partition, из которой получено событие. |
| `message_offset` | `BIGINT` | NOT NULL | Kafka offset; вместе с topic/partition используется для дедупликации. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять event contract без жёсткой табличной схемы. |
| `processed_at` | `TIMESTAMP` | default now() | Время, когда потребитель закончил обработку события. |


### 5. Public/application methods

| Подсистема | Основные методы | Назначение |
| --- | --- | --- |
| Brigade aggregate | `CreateBrigade`, `GetBrigadeByID`, `ListBrigades`, `UpdateBrigade`, `DeactivateBrigade`, `ArchiveBrigade`, `SetBrigadeStatus`, `GetBrigadeStatusHistory` | жизненный цикл aggregate и машина состояний. |
| Dispatch/готовность | `GetAvailableBrigades`, `CheckBrigadeCanHandleTicket` | Кандидаты и проверка operational capability. |
| Members | `AddBrigadeMember`, `RemoveBrigadeMember`, `ChangeBrigadeMemberRole`, `SetBrigadeMemberAvailability`, `List...`, history methods, `GetBrigadeByUserID` | Состав и availability. |
| Skills | `CreateSkill`, `UpdateSkill`, `DeactivateSkill`, `ListSkills`, `Add/Remove/ListBrigadeSkill` | Глобальный catalogue + brigade capabilities. |
| Schedule | `SetBrigadeSchedule`, `ListBrigadeSchedule` | Рабочие интервалы. |
| Zones | `Create/Update/Delete/ListBrigadeZone`, `CheckBrigadeCoversPoint`, `FindBrigadesByPoint` | PostGIS service areas. |


### 6. Member onboarding

```sequence-diagram
typeface clean
autoNumber on
Admin [icon: user] > Gateway [icon: gateway]: Add brigade member
Gateway > Brigade [icon: server]: AddBrigadeMember
Brigade > PostgreSQL [icon: postgresql]: Load brigade
Brigade > Profile [icon: server]: Check/resolve work profile if required
Brigade > Brigade: validate department + role + active membership
Brigade > PostgreSQL: BEGIN
Brigade > PostgreSQL: INSERT brigade_members
Brigade > PostgreSQL: INSERT brigade_member_history(ADDED)
Brigade > PostgreSQL: seed member-skill projection
Brigade > PostgreSQL: INSERT outbox event
Brigade > PostgreSQL: COMMIT
Brigade > Gateway: member
```


При добавлении обработчик-а сервис должен проверить не только UUID format, но и business compatibility: active WorkProfile и совпадающий department. Именно поэтому direct SQL FK на Profile DB не заменяет service-level validation.

### 7. Dispatch готовность

```sequence-diagram
typeface clean
autoNumber on
Dispatch [icon: server] > Brigade [icon: users]: GetAvailableBrigades
Brigade > PostgreSQL [icon: postgresql]: filter department/status/skills/zones
Brigade > Dispatch: candidates
Dispatch > Brigade: CheckBrigadeCanHandleTicket
Brigade > PostgreSQL: check status + zone + required skills + roles
Brigade > Dispatch: CanHandle + reasons
Dispatch > Brigade: SetBrigadeStatus(BUSY)
Brigade > PostgreSQL: state transition + history + outbox
Brigade > Dispatch: reserved
```


`CheckBrigadeCanHandleTicket` объединяет несколько invariants:
1. brigade существует;
2. принадлежит department заявки;
3. жизненный цикл/operational status допускает assignment;
4. ticket location попадает в service zone, если zones обязательны;
5. brigade имеет required skills;
6. active members покрывают required roles;
7. projected обработчик skills ещё действительны.

Возвращение списка `Reasons` вместо только boolean полезно для UI/dispatcher explanation.

### 8. Projections and why they exist

#### Profile projection

`brigade_member_skills` позволяет отвечать на skill/готовность queries без synchronous fan-out к Profile для каждого кандидата. Источник истины остаётся Profile, а Brigade хранит operational projection.

#### Routing projection

`brigade_route_projection` позволяет Brigade понимать route жизненный цикл без прямого gRPC клиента к Routing.

#### Ticket inbox

Ticket жизненный цикл events помогают синхронизировать brigade state после завершения/cancel заявки.

Это пример осознанного перехода от среда выполнения coupling к **согласованность в конечном счёте + local модели для чтения**.

### 9. Spatial model

`brigade_zones.zone` использует PostGIS geography SRID 4326 и GiST. Это позволяет выполнять point-in-polygon/coverage checks в БД, а не загружать GeoJSON и обходить polygons в Go.

`department_id` дублируется в zone намеренно для department-scoped geo queries.

### 10. History model

Изменения состава/status не теряются:
- `brigade_status_history`;
- `brigade_member_history`;
- `brigade_member_status_history`.

Это важно для:
- расследования неправильного assignment;
- operational analytics;
- audit;
- восстановления последовательности state transitions.

### 11. Idempotency and events

Domain write должен быть совместим с idempotency key и Транзакционный Outbox. Повторный Gateway request не должен создать второго member/status transition, а publish отказ не должен откатить уже committed business state.

### 12. отказ modes

- Department/Profile unavailable на write validation: fail closed для создания несогласованной entity.
- Kafka duplicate: inbox/event ID prevents double projection update.
- Kafka out-of-order: route projection использует `revision/source_updated_at`.
- Stale profile grant: `valid_until`, `active`, `work_profile_active` должны исключать capability.
- Race двух Dispatch operations: database/Dispatch reservation + brigade state transition должны предотвращать double assignment.
- Archived brigade не должна возвращаться в candidate selection.


## Ticket Service

### Структура исходного кода

Основные файлы, определяющие фактическую реализацию этого доменный контекст:

```text
Ticket_Service/
├── models/                 domain structures, enums, input/result DTO
├── src/core/service/       business/application logic
├── src/core/repository/    persistence queries and transactional operations
├── src/core/handler/       gRPC transport mapping (если выделен отдельной папкой)
├── src/cmd/server/         bootstrap, dependencies, workers/consumers
└── scheme/                 SQL/ClickHouse migrations
```

При расхождении старого README с реализацией приоритет имеют `models`, `src/core/service`, фактическое подключение зависимостей при запуске в `src/cmd/server` и `scheme`.

### 1. Назначение и зона ответственности

Ticket Service — system of record для заявок. Он хранит **факт заявки и её жизненный цикл**, но не должен сам выбирать оптимальную brigade и рассчитывать route.

Разделение ответственности:

```text
Ticket        — состояние заявки
Dispatch      — выбор/резервирование brigade
Brigade       — capability исполнителя
Location      — текущие координаты
Routing       — route/ETA
SLA           — deadlines
Report/File   — документы
```

### 2. Citus-aware data model

Ключевой архитектурный момент: `tickets` и связанные таблицы используют composite key:

```text
(department_id, id)
```

Это согласуется с production Citus topology, где department может использоваться как distribution/colocation key. История и reports повторяют `department_id`, чтобы joins оставались colocated и не требовали cross-shard redistribution.

### 3. доменная модель

Приоритет:

```text
LOW
MEDIUM
HIGH
EMERGENCY
```

жизненный цикл:

```flowchart-diagram
typeface clean
New [label: "NEW", color: blue]
Assigned [label: "ASSIGNED", color: purple]
InProgress [label: "IN_PROGRESS", color: orange]
Done [label: "DONE", color: green]
Canceled [label: "CANCELED", color: red]
Archived [label: "ARCHIVED", color: gray]
New > Assigned: Assign brigade
Assigned > InProgress: Work started
InProgress > Done: Complete
New > Canceled: Cancel
Assigned > Canceled: Cancel
InProgress > Canceled: Cancel if policy allows
Done > Archived: Retention/archive
Canceled > Archived: Retention/archive
```


В Go среда выполнения model `ARCHIVED` отсутствует, хотя DB migration поддерживает этот status для срок хранения. Поэтому archive — скорее storage/срок хранения state, чем user-facing оперативное состояние.

### 4. Модель данных

```entity-relationship-diagram
notation crows-feet
typeface clean
ticket_categories [icon: tag, color: purple] {
  id uuid pk
  code varchar unique
  name varchar
  description text
  is_active bool
}
tickets [icon: ticket, color: blue] {
  department_id uuid pk
  id uuid pk
  user_id uuid
  brigade_id uuid
  asset_id uuid
  category_id uuid fk
  priority varchar
  status varchar
  address text
  latitude float
  longitude float
}
ticket_status_history [icon: history, color: gray] {
  department_id uuid pk
  id uuid pk
  ticket_id uuid fk
  old_status varchar
  new_status varchar
  changed_by uuid
}
ticket_reports [icon: file-text, color: orange] {
  department_id uuid pk
  id uuid pk
  ticket_id uuid fk
  author_user_id uuid
  description text
  completion_status text
  completion_file_id uuid
}
ticket_report_files {
  department_id uuid pk
  report_id uuid pk
  file_id uuid pk
}
routing_inbox_events [icon: inbox, color: green] {
  event_id uuid pk
  event_type varchar
  topic varchar
  payload jsonb
}
outbox_events [icon: send, color: green] {
  id uuid pk
  aggregate_id uuid
  event_type varchar
  payload jsonb
  status varchar
}
ticket_categories.id < tickets.category_id
tickets.id < ticket_status_history.ticket_id
tickets.id < ticket_reports.ticket_id
ticket_reports.id < ticket_report_files.report_id
```


#### `ticket_categories`

Локальный справочник категорий заявок.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `code` | `VARCHAR(100)` | NOT NULL, UNIQUE | Стабильный machine code category. |
| `name` | `VARCHAR(255)` | NOT NULL | Название категории. |
| `description` | `TEXT` | NULL |  |
| `is_active` | `BOOLEAN` | default true | Soft-disable категории для новых tickets. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMP` | default now() | Время последнего изменения записи. |

#### `tickets`

Aggregate root заявки. Таблица подготовлена под department-based Citus distribution.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK part | ID ticket. |
| `department_id` | `UUID` | PK part | Distribution/tenant key; одновременно logical Department reference. |
| `user_id` | `UUID` | NOT NULL | Автор заявки, logical Auth user. |
| `brigade_id` | `UUID` | NULL | Назначенная brigade; logical Brigade reference. |
| `asset_id` | `UUID` | NULL | Опциональный городской asset, к которому относится ticket. |
| `title` | `VARCHAR(255)` | NOT NULL | Короткое описание проблемы. |
| `description` | `TEXT` | NOT NULL | Полное описание. |
| `category_id` | `UUID` | FK → ticket_categories | Локальная категория. |
| `priority` | `VARCHAR(50)` | CHECK | `LOW\|MEDIUM\|HIGH\|EMERGENCY`. |
| `status` | `VARCHAR(50)` | CHECK | DB допускает `NEW\|ASSIGNED\|IN_PROGRESS\|DONE\|CANCELED\|ARCHIVED`. |
| `address` | `TEXT` | NOT NULL | Адрес объекта/проблемы. |
| `latitude` | `DOUBLE PRECISION` | NOT NULL | Координата для routing/dispatch. |
| `longitude` | `DOUBLE PRECISION` | NOT NULL |  |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMP` | default now() | Время последнего изменения записи. |
| `assigned_at` | `TIMESTAMP` | NULL | Когда brigade назначена. |
| `completed_at` | `TIMESTAMP` | NULL | Когда работы завершены. |
| `canceled_at` | `TIMESTAMP` | NULL | Когда ticket отменён. |
| `archived_at` | `TIMESTAMPTZ` | NULL | срок хранения/archive marker. |

**Индексы и типовые запросы**

- `(department_id,created_at DESC)` — основной department timeline.
- `(department_id,status,created_at DESC)` — dispatcher queues.
- `(user_id,created_at DESC)` — личные tickets.
- `brigade_id WHERE non-null` — обработчик/brigade queue.
- Partial UNIQUE `(department_id,brigade_id) WHERE status IN (ASSIGNED,IN_PROGRESS)` — текущая схема не допускает более одной активной заявки на brigade в department.
- `asset_id` — asset-linked tickets.
- срок хранения indexes по terminal timestamps/archived_at.

**Замечания**

Go `TicketStatus` в `models.go` сейчас перечисляет NEW/ASSIGNED/IN_PROGRESS/DONE/CANCELED, тогда как DB также содержит `ARCHIVED`. Это важное различие между среда выполнения model и срок хранения DB state.

#### `ticket_status_history`

История всех ticket state transitions.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK part | Primary key сущности. |
| `department_id` | `UUID` | PK part; FK part | Сохраняет Citus/distribution locality с parent ticket. |
| `ticket_id` | `UUID` | FK part → tickets | Логическая ссылка на Ticket Service либо локальный FK внутри Ticket domain. |
| `old_status` | `VARCHAR(50)` | NULL, CHECK |  |
| `new_status` | `VARCHAR(50)` | NOT NULL, CHECK |  |
| `changed_by` | `UUID` | NULL | Actor user. |
| `comment` | `TEXT` | NULL | Причина/комментарий transition. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |

**Индексы и типовые запросы**

- `(ticket_id,created_at DESC)` — timeline status history.

#### `ticket_reports`

Рабочие отчёты бригады по ticket и orchestration финального completion artifact.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK part, default gen_random_uuid() | Primary key сущности. |
| `department_id` | `UUID` | PK part | Citus locality key. |
| `ticket_id` | `UUID` | composite FK → tickets | Логическая ссылка на Ticket Service либо локальный FK внутри Ticket domain. |
| `author_user_id` | `UUID` | NOT NULL | Кто составил отчёт. |
| `description` | `TEXT` | 1..4000 chars | Текст выполненных работ. |
| `idempotency_key` | `TEXT` | NULL | Защита от duplicate report creation. |
| `completion_status` | `TEXT` | default NONE, CHECK | `NONE\|PENDING\|COMPLETED\|FAILED\|COMPENSATING\|COMPENSATED`. |
| `completion_file_id` | `UUID` | NULL | Generated Итоговый расчёт report File ID. |
| `completion_error` | `TEXT` | NULL | Последняя ошибка completion generation. |
| `completion_attempts` | `INTEGER` | default 0 | Число generation attempts. |
| `completion_compensation_attempts` | `INTEGER` | default 0 | повторная попытка counter compensation cleanup. |
| `completion_deadline_at` | `TIMESTAMPTZ` | NULL | Deadline pending completion job. |
| `completion_updated_at` | `TIMESTAMPTZ` | NULL | Последнее изменение completion state. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- `(ticket_id,created_at DESC)` — reports timeline.
- Partial unique `(department_id,author_user_id,idempotency_key)` — duplicate protection.
- `completion_deadline_at WHERE PENDING` — recovery scanner.

#### `ticket_report_files`

Связи work report с прикреплёнными File Service objects.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `department_id` | `UUID` | PK part | Логическая ссылка на Department Service; не является внешние ключи между сервисами. |
| `report_id` | `UUID` | PK part, composite FK → ticket_reports | Идентификатор связанной сущности. |
| `file_id` | `UUID` | PK part | Logical File Service ID. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |

**Индексы и типовые запросы**

- UNIQUE `(department_id,file_id)` — один file link внутри department report space.

#### `completion_report_inbox`

Минимальный inbox для дедупликации completion-result events.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `event_id` | `UUID` | PK | Уникальный идентификатор события для дедупликации и идемпотентной обработки. |
| `received_at` | `TIMESTAMPTZ` | default now() | Когда result впервые принят. |

#### `routing_inbox_events`

Inbox Routing events.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `event_id` | `UUID` | PK | Уникальный идентификатор события для дедупликации и идемпотентной обработки. |
| `event_type` | `VARCHAR(128)` | NOT NULL | Тип доменного/интеграционного события. |
| `topic` | `VARCHAR(255)` | NOT NULL | Kafka topic-источник или назначение события. |
| `partition_id` | `INT` | NOT NULL | Kafka partition, из которой получено событие. |
| `message_offset` | `BIGINT` | NOT NULL | Kafka offset; вместе с topic/partition используется для дедупликации. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять event contract без жёсткой табличной схемы. |
| `processed_at` | `TIMESTAMP` | default now() | Время, когда потребитель закончил обработку события. |

#### `outbox_events`

Транзакционный Outbox Ticket Service.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `aggregate_type` | `VARCHAR(100)` | NOT NULL |  |
| `aggregate_id` | `UUID` | NOT NULL | Идентификатор связанной сущности. |
| `event_type` | `VARCHAR(100)` | NOT NULL | Тип доменного/интеграционного события. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять event contract без жёсткой табличной схемы. |
| `status` | `VARCHAR(50)` | CHECK | Текущее состояние сущности/процесса; допустимые значения ограничиваются доменной машина состояний. |
| `attempts` | `INT` | default 0 | Количество попыток обработки/доставки; используется повторная попытка/backoff логикой. |
| `last_error` | `TEXT` | NULL | Последняя техническая ошибка; нужна для диагностики и повторная попытка policy. |
| `next_attempt_at` | `TIMESTAMP` | default now() | Не раньше какого момента обработчик может повторить обработку. |
| `locked_at` | `TIMESTAMP` | NULL | Время захвата записи обработчик-ом; помогает координировать конкурентных потребители/обработчики. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `sent_at` | `TIMESTAMP` | NULL | Время успешной публикации/доставки. |

#### `idempotency_keys`

Generic idempotency store для write API.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `actor_key` | `VARCHAR(128)` | NOT NULL | Стабильный ключ инициатора для scope идемпотентности. |
| `operation` | `VARCHAR(100)` | NOT NULL | Имя бизнес-операции, к которой относится idempotency key. |
| `idempotency_key` | `VARCHAR(128)` | NOT NULL | Ключ повтора запроса, присланный caller-ом. |
| `request_hash` | `VARCHAR(128)` | NOT NULL | Hash нормализованного запроса; позволяет обнаружить повторное использование ключа с другим payload. |
| `status` | `VARCHAR(32)` | PROCESSING/COMPLETED/FAILED | Текущее состояние сущности/процесса; допустимые значения ограничиваются доменной машина состояний. |
| `response` | `JSONB` | NULL | Сохранённый результат завершённой идемпотентной операции. |
| `error` | `TEXT` | NULL | Сохранённая ошибка операции или генерации. |
| `resource_type` | `VARCHAR(100)` | NULL | Тип созданного/изменённого ресурса. |
| `resource_id` | `UUID` | NULL | ID созданного/изменённого ресурса. |
| `created_at` | `TIMESTAMP` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMP` | default now() | Время последнего изменения записи. |
| `expires_at` | `TIMESTAMP` | default +24h | Время истечения срока действия записи/токена/резерва. |


### 5. Методы сервиса

| Группа | Методы | Назначение |
| --- | --- | --- |
| Tickets | `CreateTicket`, `GetTicket`, `ListTickets`, `UpdateTicket` | Создание/read/update content полей с actor visibility checks. |
| жизненный цикл | `ChangeTicketStatus`, `AssignBrigade`, `CancelTicket`, `CompleteTicket` | Явные domain transitions, timestamps, history и outbox. |
| History | `GetTicketStatusHistory` | Audit timeline. |
| Categories | `Create/Get/List/Update/DeleteCategory` | Локальный справочник categories. |
| Work reports | `CreateWorkReport`, `ListWorkReports` | Отчёт выполненных работ + links на File objects + optional completion flow. |


### 6. Assignment flow

```sequence-diagram
typeface clean
autoNumber on
Dispatch [icon: server] > Ticket [icon: ticket]: AssignBrigade(ticket, brigade)
Ticket > PostgreSQL [icon: postgresql]: lock/load ticket
Ticket > Ticket: validate текущий status + actor
Ticket > PostgreSQL: BEGIN
Ticket > PostgreSQL: UPDATE tickets -> ASSIGNED
Ticket > PostgreSQL: INSERT ticket_status_history
Ticket > PostgreSQL: INSERT outbox event
Ticket > PostgreSQL: COMMIT
Ticket > Dispatch: updated ticket
Ticket --> Kafka [icon: kafka]: tickets.events.v1 via relay
```


Важно: Ticket `AssignBrigade` **не выбирает** brigade. Перед ним Dispatch уже проверяет availability/capability/route. Ticket только атомарно фиксирует выбранную brigade и жизненный цикл transition.

Это уменьшает domain responsibilities Ticket и не превращает его в god-service.

### 7. Work reports and completion artifacts

```sequence-diagram
typeface clean
autoNumber on
Worker > Gateway: Create work report
Gateway > Ticket: CreateWorkReport
Ticket > PostgreSQL: validate ticket/brigade access
Ticket > PostgreSQL: INSERT ticket_reports + file links
opt [label: completion report requested] {
  Ticket > PostgreSQL: completion_status=PENDING + deadline
  Ticket --> Kafka: request/report event
  Kafka --> Report: generate completion artifact
  Report > File: store generated file
  Report --> Kafka: reports.events.v1
  Kafka --> Ticket: completion result
  Ticket > PostgreSQL: set completion_file_id + COMPLETED
}
```


`ticket_reports` — отчёт бригады, а `Report Service` — отдельный generic document generation engine. Поэтому Ticket хранит work-report domain state, но generated binary живёт через File/MinIO.

Completion states `COMPENSATING/COMPENSATED` показывают, что в flow предусмотрена cleanup/compensation логика при частично успешных cross-service operations.

### 8. Event-driven integrations

производитель событий:

```text
tickets.events.v1
```

потребители текущего кода:
- Routing consumes tickets;
- SLA consumes tickets;
- Report consumes tickets;
- Brigade consumes ticket жизненный цикл;
- Notification/Analytics/Audit также подписаны на relevant topics.

Ticket, в свою очередь, consumes:
- `routing.events.v1`;
- `reports.events.v1`.

Для этого используются inbox tables.

### 9. Access and владение

`Get/List` получают actor context:
- user видит свои tickets;
- brigade обработчик — доступный ему operational scope;
- dispatcher/admin — department/global scope согласно service rules.

Caller не должен иметь возможность подменить `user_id` в body: Gateway передаёт verified actor metadata.

### 10. Concurrency invariants

Partial UNIQUE index на active brigade assignment — сильная DB-level защита от одновременного назначения brigade на несколько active tickets в пределах department.

Кроме неё, Dispatch использует собственную reservation машина состояний, то есть защита существует на двух уровнях:
- pre-assignment orchestration;
- Итоговый расчёт хранение данных invariant.

### 11. срок хранения

Terminal tickets получают срок хранения indexes:
- DONE/CANCELED по relevant timestamp;
- ARCHIVED по `archived_at`.

Это позволяет строить background archival/purge без full-table scan.

### 12. отказ modes

- Kafka publish отказ после DB commit: outbox удерживает event.
- Duplicate write request: idempotency storage.
- Duplicate routing/report event: inbox.
- Dispatch succeeded in route creation but Ticket assignment failed: compensation живёт в Dispatch.
- File/Report unavailable при work report completion: `completion_status/error/attempts/deadline` сохраняют recoverable process state.


## Dispatch Service

### Структура исходного кода

Основные файлы, определяющие фактическую реализацию этого доменный контекст:

```text
Dispatch_Service/
├── models/                 domain structures, enums, input/result DTO
├── src/core/service/       business/application logic
├── src/core/repository/    persistence queries and transactional operations
├── src/core/handler/       gRPC transport mapping (если выделен отдельной папкой)
├── src/cmd/server/         bootstrap, dependencies, workers/consumers
└── scheme/                 SQL/ClickHouse migrations
```

При расхождении старого README с реализацией приоритет имеют `models`, `src/core/service`, фактическое подключение зависимостей при запуске в `src/cmd/server` и `scheme`.

### 1. Назначение и зона ответственности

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

### 2. Why a separate Dispatch Service exists

Без отдельного orchestrator логика assignment была бы размазана между Ticket, Brigade и Gateway:

```text
Gateway chooses brigade?
Ticket calls Routing?
Brigade changes Ticket?
```

Текущая архитектура вместо этого создаёт explicit process state и compensation logic.

### 3. машина состояний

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

### 4. Модель данных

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


#### `dispatch_operations`

Координационная запись assignment workflow. Это process state, а не копия Ticket.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, gen_random_uuid() | Primary key сущности. |
| `ticket_id` | `UUID` | NOT NULL | Ticket, для которого идёт dispatch attempt. |
| `brigade_id` | `UUID` | NULL | Выбранная/reserved brigade. |
| `route_id` | `UUID` | NULL | Route созданный в confirm phase. |
| `mode` | `VARCHAR(16)` | NOT NULL | `MANUAL` или `AUTOMATIC` в Go model. |
| `status` | `VARCHAR(32)` | CHECK | `PENDING\|RESERVED\|CONFIRMING\|ASSIGNED\|FAILED\|CANCELLED\|EXPIRED`. |
| `version` | `INT` | default 1, >0 | Optimistic concurrency token; caller передаёт `ExpectedVersion`. |
| `requested_by` | `UUID` | NOT NULL | Dispatcher/actor user. |
| `failure_reason` | `TEXT` | NULL | Причина terminal FAILED. |
| `expires_at` | `TIMESTAMPTZ` | NOT NULL | TTL reservation/operation. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- Partial UNIQUE `ticket_id WHERE status IN(PENDING,RESERVED,CONFIRMING)` — один open dispatch process на ticket.
- Partial UNIQUE `brigade_id WHERE status IN(RESERVED,CONFIRMING)` — одна active reservation на brigade.
- `(status,expires_at)` — expiry/recovery scanner.


### 5. Методы сервиса

| Метод | Назначение | Внешние вызовы |
| --- | --- | --- |
| `Preview` | Формирует ranked candidates без reservation. | Ticket → Brigade → Location → Routing. |
| `Reserve` | Резервирует выбранную brigade на TTL. | Ticket validation, Brigade capability + status BUSY, DB operation. |
| `AutoDispatch` | Preview + перебор reachable candidates + Reserve + Confirm. | Все четыре downstream services. |
| `Confirm` | Создаёт route и фиксирует Ticket assignment. | Ticket, Location, Routing, PostgreSQL; compensation Brigade/Routing. |
| `Get` | Получает одну dispatch operation. | PostgreSQL. |
| `List` | Фильтрует operations. | PostgreSQL. |
| `Cancel` | Отменяет PENDING/RESERVED operation и освобождает brigade. | PostgreSQL + Brigade. |


### 6. Preview workflow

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
3. Location фильтрует candidates без fresh telemetry;
4. Routing считает дорожный ETA;
5. Dispatch возвращает ranked result.

### 7. Reservation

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

### 8. Confirm workflow and compensation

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
- фиксирует отказ reason.

### 9. AutoDispatch

Auto mode:
1. вызывает Preview;
2. проходит candidates по rank;
3. игнорирует unreachable;
4. пытается reserve;
5. при конфликте пробует следующую brigade;
6. первую успешную reservation сразу Confirm;
7. если candidates закончились — operation FAILED.

Это корректная стратегия при racing dispatchers: candidate, который был available на Preview, может стать busy до Reserve.

### 10. DB constraints vs service logic

Сервисная проверка alone недостаточна из-за races. Поэтому DB содержит:
- one-open-operation-per-ticket;
- one-reserved-operation-per-brigade.

Эти partial unique indexes являются последним concurrency guard.

### 11. Kafka status

Текущий `Dispatch_Service/src/cmd/server/main.go` не подключает Kafka производитель событий/outbox.

При этом `dispatch.events.v1` упоминается в integration config Notification Service. Поэтому:
- topic contract существует;
- active производитель событий в текущем среда выполнения не подтверждён.

Документация/диаграммы не должны показывать Dispatch как гарантированного Kafka производитель событий до появления wiring.

### 12. Сценарии отказов

**Brigade became busy between Preview and Reserve**  
Нормальный conflict → попробовать следующую candidate.

**Location stale at Confirm**  
Fail + release brigade.

**Routing created route, Ticket assignment failed**  
Cancel route + release brigade + FAILED.

**Process crashed in CONFIRMING**  
Нужен recovery/runbook по stale `updated_at/version`; DB state сохраняет enough context (`route_id`, `brigade_id`).

**Client повторные попытки Confirm**  
Expected version/transition guards должны сделать operation idempotent/conflict-safe.


## Location Service

### Структура исходного кода

Основные файлы, определяющие фактическую реализацию этого доменный контекст:

```text
Location_Service/
├── models/                 domain structures, enums, input/result DTO
├── src/core/service/       business/application logic
├── src/core/repository/    persistence queries and transactional operations
├── src/core/handler/       gRPC transport mapping (если выделен отдельной папкой)
├── src/cmd/server/         bootstrap, dependencies, workers/consumers
└── scheme/                 SQL/ClickHouse migrations
```

При расхождении старого README с реализацией приоритет имеют `models`, `src/core/service`, фактическое подключение зависимостей при запуске в `src/cmd/server` и `scheme`.

### 1. Назначение и зона ответственности

Location Service — не просто CRUD координат. Это **real-time оперативное состояние service** с двумя разными storage semantics:

```text
Redis             = latest operational truth
PostgreSQL/PostGIS = historical durable truth
```

Такое разделение оправдано разными workloads:
- Dispatch нужен быстрый текущий location;
- аналитике/аудиту нужна history;
- geo queries требуют spatial indexes;
- высокий поток telemetry не должен превращать каждую read в тяжёлый SQL query.

### 2. среда выполнения components

```cloud-architecture-diagram
direction right
typeface clean
Transponder [icon: radio, color: blue]
LocationAPI [label: "Location Service", icon: server, color: blue]
Redis [icon: redis, color: red]
HistoryBuffer [label: "Bounded memory buffer", icon: layers, color: orange]
PostGIS [label: "PostgreSQL/PostGIS", icon: postgresql, color: green]
RedisStream [label: "Redis Stream locations:events", icon: list, color: red]
Relay [label: "Kafka relay", icon: send, color: purple]
Kafka [icon: kafka, color: purple]

Transponder > LocationAPI: POST /v1/positions
LocationAPI > Redis: atomic текущий state + GEO + sequence
LocationAPI > HistoryBuffer: enqueue position
HistoryBuffer > PostGIS: pgx.CopyFrom batch
LocationAPI > RedisStream: BrigadeSignalLost only
RedisStream > Relay: consumer group
Relay > Kafka: locations.events.v1
```


Внутри service есть:
- gRPC Position API;
- отдельный HTTP telemetry endpoint;
- Redis репозиторий данных;
- PostGIS history репозиторий данных;
- GeoZone репозиторий данных;
- bounded in-memory history buffer;
- batch history обработчик;
- lost-signal detector;
- Redis Stream → Kafka relay.

### 3. доменная модель

`Position` содержит:
- event/device/vehicle/brigade identity;
- sequence;
- coordinates;
- speed/heading/accuracy/altitude;
- simulated flag;
- source and receive timestamps.

`CurrentLocation` добавляет:
- `SignalStatus`;
- `StaleAfter`;
- duplicate marker.

Subjects:

```text
BRIGADE
VEHICLE
DEVICE
```

Signal state:

```text
ONLINE -> STALE -> OFFLINE
```

### 4. Модель данных

```entity-relationship-diagram
notation crows-feet
typeface clean
position_history [icon: map-pin, color: blue] {
  recorded_at timestamptz pk
  id uuid pk
  event_id uuid
  device_id varchar
  vehicle_id uuid
  brigade_id uuid
  sequence bigint
  latitude float
  longitude float
  position geography
  speed_kmh float
  heading float
  accuracy_meters float
  simulated bool
  received_at timestamptz
}
geo_zones [icon: map, color: green] {
  id uuid pk
  department_id uuid
  name varchar
  zone geography
  active bool
  created_at timestamptz
}
```


#### `position_history`

надёжно сохраняемое historical telemetry. Таблица range-partitioned по `recorded_at`.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK part, default gen_random_uuid() | Уникальный row ID внутри time partitioning scheme. |
| `event_id` | `UUID` | NOT NULL | Telemetry event identity. |
| `device_id` | `VARCHAR(128)` | NOT NULL, non-blank | Physical/logical transponder identifier. |
| `vehicle_id` | `UUID` | NOT NULL | Vehicle identity. |
| `brigade_id` | `UUID` | NOT NULL | Brigade whose vehicle/device produced point. |
| `sequence` | `BIGINT` | >0 | Monotonic per-device sequence для order validation. |
| `latitude` | `DOUBLE PRECISION` | -90..90 |  |
| `longitude` | `DOUBLE PRECISION` | -180..180 |  |
| `position` | `GEOGRAPHY(POINT,4326)` | GENERATED STORED | Spatial representation generated from lon/lat for PostGIS queries. |
| `speed_kmh` | `DOUBLE PRECISION` | >=0, default 0 |  |
| `heading` | `DOUBLE PRECISION` | 0 <= heading < 360 |  |
| `accuracy_meters` | `DOUBLE PRECISION` | >=0 | Reported GPS accuracy. |
| `altitude_meters` | `DOUBLE PRECISION` | NULL |  |
| `simulated` | `BOOLEAN` | default false | Отличает simulator traffic от real device telemetry. |
| `recorded_at` | `TIMESTAMPTZ` | PK part | Время измерения на source/device. |
| `received_at` | `TIMESTAMPTZ` | default now() | Время приёма backend-ом; позволяет измерять transport lag. |

**Индексы и типовые запросы**

- Partitioning `RANGE(recorded_at)` + monthly partitions.
- `(recorded_at,event_id)` unique — dedup в partitioned table.
- `(recorded_at,device_id,sequence)` unique — sequence uniqueness.
- `(brigade_id,recorded_at DESC)` — brigade history.
- `vehicle_id`, `device_id` history indexes.
- `received_at DESC` — ingestion diagnostics.
- GiST(position) — spatial queries.

**Замечания**

Migration содержит `ensure_position_history_partitions(months_ahead)` и default partition. Это снижает риск failed insert при отсутствии будущей monthly partition.

#### `geo_zones`

Department-level PostGIS zones.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `department_id` | `UUID` | NOT NULL | Logical Department reference. |
| `name` | `VARCHAR(255)` | NOT NULL, 1..255 |  |
| `zone` | `GEOGRAPHY(GEOMETRY,4326)` | Polygon/MultiPolygon, ST_IsValid | Service/administrative boundary. |
| `active` | `BOOLEAN` | default true | Soft-disable. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- `department_id` — scoped lists.
- Partial UNIQUE `(department_id,lower(name)) WHERE active=true`.
- GiST(zone) — point-in-polygon.


### 5. Redis data model

текущий state хранится вне SQL:

```text
location:brigade:<uuid>               Hash with last full position
location:device:<id>:brigade          device -> brigade mapping
location:vehicle:<uuid>:brigade       vehicle -> brigade mapping
locations:brigades:geo                Redis GEO index
locations:signal:last_seen            sorted set by received_at
locations:events                      Redis Stream for lost-signal events
```

`SaveCurrentLocation` использует Lua, чтобы atomically:
1. проверить sequence;
2. обновить hash;
3. обновить mappings;
4. обновить GEO;
5. обновить last-seen index.

Это важно: split multi-command update без Lua мог бы оставить inconsistent оперативное состояние после partial отказ.

### 6. Методы сервиса

| Метод | Назначение | Основное storage |
| --- | --- | --- |
| `RecordPosition` | Принимает telemetry, dedup/order validation, обновляет оперативное состояние. | Redis + async history buffer. |
| `GetCurrentLocation` | Последняя позиция brigade/vehicle/device, signal status. | Redis; optional SQL fallback предусмотрен design docs. |
| `GetCurrentLocations` | Batch текущий state для Dispatch/Routing. | Redis pipeline/MGET style path. |
| `ListPositionHistory` | История brigade за `[From,To)`. | PostgreSQL/PostGIS. |
| `FindNearbyBrigades` | Поиск в радиусе с freshness filter. | Redis GEO для operational path / PostGIS для сложных cases. |
| `DetectLostSignals` | Фоновый ONLINE→STALE→OFFLINE scanner. | Redis sorted set + Lua + Stream. |
| `Create/Update/Delete/ListGeoZone` | CRUD department geo zones. | PostGIS. |
| `CheckPointInZones` | Point-in-polygon. | PostGIS `ST_Covers`/`ST_Contains` semantics. |


### 7. Telemetry ingest flow

```sequence-diagram
typeface clean
autoNumber on
Transponder [icon: radio] > Location [icon: server]: RecordPosition(event_id,sequence,coords)
Location > Redis [icon: redis]: Lua: dedup/order + текущий hash + mappings + GEO + last_seen
alt [label: accepted new point] {
  Location > Buffer [icon: layers]: non-blocking Add(position)
  Location > Transponder: accepted
  par [label: background history flush] {
    Buffer > PostGIS [icon: postgresql]: CopyFrom(batch)
  }
}
else [label: exact duplicate event_id] {
  Location > Transponder: Duplicate=true
}
else [label: older/equal sequence, different event] {
  Location > Transponder: ErrOutOfOrderPosition
}
```


Exact duplicate `event_id` и out-of-order sequence — разные cases. Duplicate можно безопасно вернуть как already accepted, а старый sequence с другим event ID является ошибкой ordering.

### 8. History buffering

History sink сделан best-effort относительно текущий Redis state:
- обработчик транспортного уровня быстро обновляет Redis;
- point кладётся в bounded FIFO;
- обработчик flushes full batches и остаток по interval;
- SQL использует `pgx.CopyFrom`.

Это снижает latency ingest path.

Но у design есть осознанный trade-off: если buffer переполнен/CopyFrom падает, текущий position уже принята в Redis, а конкретный historical batch может потеряться. Это нужно мониторить отдельной метрикой.

### 9. Lost signal event flow

```sequence-diagram
typeface clean
autoNumber on
Scanner [icon: clock] > Redis [icon: redis]: find stale/offline candidates
Scanner > Redis: Lua transition ONLINE→STALE / STALE→OFFLINE
opt [label: transition to OFFLINE] {
  Scanner > Redis: XADD BrigadeSignalLost into locations:events
  Relay [icon: send] > Redis: XREADGROUP
  Relay > Kafka [icon: kafka]: publish locations.events.v1
  Kafka > Relay: ack
  Relay > Redis: XACK + XDEL
}
```


Location отличается от обычного PostgreSQL outbox:
- state transition находится в Redis;
- поэтому event durability привязана к Redis Stream;
- relay удаляет Stream entry только после Kafka publish confirmation.

Topic:

```text
locations.events.v1
```

В текущем коде туда отправляется **BrigadeSignalLost**, а не весь GPS stream.

### 10. PostGIS semantics

Coordinates — WGS84 / SRID 4326.

`geo_zones` хранит Polygon/MultiPolygon.

Для boundary semantics важен выбор:
- `ST_Contains` не считает boundary внутренней точкой;
- `ST_Covers` считает.

Developer docs рекомендуют `ST_Covers`, если граница должна считаться частью зоны.

### 11. Redis Sentinel limitation

Lua update затрагивает несколько Redis keys. Это нормально для single-master/Sentinel topology.

При переходе на Redis Cluster keys могут попасть в разные hash slots, и multi-key Lua перестанет работать. Тогда понадобится hash-tag key design либо изменение atomicity model.

### 12. отказ modes

- Redis unavailable: нельзя silently принять latest state, если его негде сохранить; policy должна быть fail/recovery.
- PostgreSQL unavailable: текущий state может продолжить жить в Redis, но history degradation необходимо алертить.
- History buffer full: потеря historical point, но не оперативное состояние.
- Kafka unavailable: lost-signal events остаются в Redis Stream.
- потребитель duplicate: event ID должен обеспечивать idempotency.
- Clock skew device vs backend можно видеть по `recorded_at` vs `received_at`.


## Routing Service

### Структура исходного кода

Основные файлы, определяющие фактическую реализацию этого доменный контекст:

```text
Routing_Service/
├── models/                 domain structures, enums, input/result DTO
├── src/core/service/       business/application logic
├── src/core/repository/    persistence queries and transactional operations
├── src/core/handler/       gRPC transport mapping (если выделен отдельной папкой)
├── src/cmd/server/         bootstrap, dependencies, workers/consumers
└── scheme/                 SQL/ClickHouse migrations
```

При расхождении старого README с реализацией приоритет имеют `models`, `src/core/service`, фактическое подключение зависимостей при запуске в `src/cmd/server` и `scheme`.

### 1. Назначение и зона ответственности

Routing Service отвечает за **road-network calculations и persisted route жизненный цикл**, но не за выбор brigade. Dispatch решает, кого назначить; Routing отвечает на вопросы «как ехать», «сколько времени», «кто ближе по дорожной сети».

Boundary:

```text
Dispatch owns assignment decision
Routing owns route calculation/persistence
Valhalla owns road graph calculation engine
```

### 2. Internal architecture

```text
gRPC Handler
   ↓
Routing Service
   +--> RoutingEngine interface
   |      ↓
   |   Valhalla HTTP adapter
   |
   +--> RouteRepository
          ↓
      PostgreSQL + outbox

Kafka tickets.events.v1
   -> inbox / projection logic
```

Valhalla-specific JSON изолирован в infrastructure adapter, а core service работает с `Point`, `RouteOptions`, `CalculatedRoute`.

### 3. доменная модель

Travel modes:

```text
auto
truck
bicycle
pedestrian
```

Truck constraints:
- height;
- width;
- length;
- weight;
- axle load;
- hazardous materials.

Persisted `Route` содержит исходные input values и calculation snapshot. Это важно: UI/reporting не зависят от того, изменился ли road graph Valhalla после расчёта.

Route жизненный цикл:

```text
PLANNED -> ACTIVE -> COMPLETED
   |          |
   +----------+--> CANCELLED
```

### 4. Модель данных

```entity-relationship-diagram
notation crows-feet
typeface clean
routes [icon: route, color: blue] {
  id uuid pk
  ticket_id uuid
  brigade_id uuid
  status text
  origin jsonb
  destination jsonb
  waypoints jsonb
  options jsonb
  calculation jsonb
  revision int
  created_at timestamptz
  updated_at timestamptz
}
outbox_events [icon: send, color: green] {
  id uuid pk
  aggregate_id uuid
  event_type text
  payload jsonb
  status text
  attempts int
}
ticket_inbox_events [icon: inbox, color: purple] {
  event_id uuid pk
  event_type varchar
  topic varchar
  partition_id int
  message_offset bigint
  payload jsonb
}
```


#### `routes`

Persisted route aggregate. Calculation result сохраняется snapshot-ом, чтобы route был воспроизводим без повторного запроса к Valhalla.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, gen_random_uuid() | Primary key сущности. |
| `ticket_id` | `UUID` | NOT NULL | Logical Ticket reference. |
| `brigade_id` | `UUID` | NOT NULL | Logical Brigade reference. |
| `status` | `TEXT` | CHECK | `PLANNED\|ACTIVE\|COMPLETED\|CANCELLED`. |
| `origin` | `JSONB` | NOT NULL | Начальная точка route snapshot. |
| `destination` | `JSONB` | NOT NULL | Конечная точка. |
| `waypoints` | `JSONB` | default `[]` | Промежуточные точки. |
| `options` | `JSONB` | NOT NULL | Travel mode, departure time, vehicle constraints. |
| `calculation` | `JSONB` | NOT NULL | Valhalla result: summary/polyline/legs/snapped points/engine. |
| `revision` | `INTEGER` | default 1, >0 | Optimistic/event version route; растёт при recalculation/state changes. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- `(ticket_id,created_at DESC)` — route history по ticket.
- `(brigade_id,created_at DESC)` — route history brigade.
- `(status,created_at DESC)` — active/terminal lists.
- Partial UNIQUE `ticket_id WHERE status IN (PLANNED,ACTIVE)` — максимум один open route на ticket.

#### `outbox_events`

Routing Транзакционный Outbox.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `aggregate_type` | `TEXT` | default `route` |  |
| `aggregate_id` | `UUID` | NOT NULL | Идентификатор связанной сущности. |
| `event_type` | `TEXT` | NOT NULL | Тип доменного/интеграционного события. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять event contract без жёсткой табличной схемы. |
| `status` | `TEXT` | default PENDING | Текущее состояние сущности/процесса; допустимые значения ограничиваются доменной машина состояний. |
| `attempts` | `INTEGER` | default 0 | Количество попыток обработки/доставки; используется повторная попытка/backoff логикой. |
| `next_attempt_at` | `TIMESTAMPTZ` | default now() | Не раньше какого момента обработчик может повторить обработку. |
| `locked_at` | `TIMESTAMPTZ` | NULL | Время захвата записи обработчик-ом; помогает координировать конкурентных потребители/обработчики. |
| `sent_at` | `TIMESTAMPTZ` | NULL | Время успешной публикации/доставки. |
| `last_error` | `TEXT` | NULL | Последняя техническая ошибка; нужна для диагностики и повторная попытка policy. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |

**Индексы и типовые запросы**

- Partial pending index `(next_attempt_at,created_at) WHERE status IN(PENDING,FAILED)`.
- Processing index `locked_at WHERE status=PROCESSING` для stuck обработчик recovery.

#### `ticket_inbox_events`

Dedup inbox ticket events, позволяющий Routing поддерживать собственные reactions/projections без direct Ticket gRPC dependency.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `event_id` | `UUID` | PK | Уникальный идентификатор события для дедупликации и идемпотентной обработки. |
| `event_type` | `VARCHAR(128)` | NOT NULL | Тип доменного/интеграционного события. |
| `topic` | `VARCHAR(255)` | NOT NULL | Kafka topic-источник или назначение события. |
| `partition_id` | `INT` | NOT NULL | Kafka partition, из которой получено событие. |
| `message_offset` | `BIGINT` | NOT NULL | Kafka offset; вместе с topic/partition используется для дедупликации. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять event contract без жёсткой табличной схемы. |
| `processed_at` | `TIMESTAMP` | default now() | Время, когда потребитель закончил обработку события. |


### 5. Методы сервиса

| Метод | Назначение | Valhalla/DB |
| --- | --- | --- |
| `BuildRoute` | Stateless расчёт одного route без хранение данных. | Valhalla `/route`. |
| `BuildMatrix` | Матрица distance/ETA между sets sources/targets. | Valhalla `/sources_to_targets`. |
| `RankCandidates` | Ранжирует brigade candidates относительно destination. | Matrix + sort/filter reachable. |
| `CreateRoute` | Вычисляет и сохраняет новый route aggregate. | Valhalla + PostgreSQL + outbox. |
| `GetRoute` | Read persisted route. | PostgreSQL. |
| `RecalculateRoute` | Пересчитывает route от текущий position и увеличивает revision. | Valhalla + transaction + event. |
| `SetRouteStatus` | State transition PLANNED/ACTIVE/COMPLETED/CANCELLED. | PostgreSQL + outbox. |
| `ListRoutes` | Фильтры ticket/brigade/status. | PostgreSQL. |


### 6. Candidate ranking

```sequence-diagram
typeface clean
autoNumber on
Dispatch [icon: server] > Routing [icon: route]: RankCandidates(destination,candidates)
Routing > Valhalla [icon: map]: POST /sources_to_targets
Valhalla > Routing: matrix(distance, ETA, reachable)
Routing > Routing: sort/rank candidates
Routing > Dispatch: ranked list
```


Географически ближайшая brigade не обязательно имеет минимальный дорожный ETA. Поэтому Dispatch передаёт Routing фактические текущий positions, а Ranking использует road matrix.

### 7. Persisted route creation

```sequence-diagram
typeface clean
autoNumber on
Dispatch > Routing: CreateRoute(ticket, brigade, origin, destination)
Routing > Valhalla [icon: map]: POST /route
Valhalla > Routing: polyline + distance + ETA + legs
Routing > PostgreSQL [icon: postgresql]: BEGIN
Routing > PostgreSQL: INSERT routes(status=PLANNED, revision=1)
Routing > PostgreSQL: INSERT outbox routing event
Routing > PostgreSQL: COMMIT
Routing > Dispatch: persisted Route
Routing --> Kafka [icon: kafka]: routing.events.v1 via relay
```


хранение данных и outbox находятся после успешного calculation. Если Valhalla не смог построить route, DB aggregate не создаётся.

### 8. Recalculation and revision

При уходе автомобиля с route или изменении условий можно пересчитать route от текущий position.

`revision` позволяет:
- различать старые/newer route events;
- не применять stale event в Brigade projection;
- хранить causal ordering без глобальной transaction.

### 9. Why Routing no longer calls Location/Brigade

Текущий Routing `main.go` не создаёт clients к Location и Brigade.

Правильный flow:

```text
Dispatch -> Location: get текущий candidates
Dispatch -> Routing: rank/build
```

Для background consistency Routing consumes Ticket events, а Brigade consumes Routing events.

Так Routing остаётся специализированным compute/хранение данных service, а не orchestration hub.

### 10. Kafka

Input:

```text
tickets.events.v1
```

Output:

```text
routing.events.v1
```

Output публикуется Транзакционный Outbox.

Ticket и Brigade используют routing events для собственных projections/results.

### 11. отказ modes

- Valhalla timeout/unavailable → gRPC dependency error; не создавать fake route.
- Kafka down → route transaction всё равно commits, outbox повторные попытки.
- Duplicate ticket event → inbox prevents repeated side effects.
- Two conтекущий create routes for same ticket → DB partial unique index защищает one-open-route invariant.
- Recalculation event out of order → revision should be checked потребитель-ом.
- Persisted JSON contract `calculation/options` требует backward-compatible migrations/versioning при изменении Go structs.


## File Service

### Структура исходного кода

Основные файлы, определяющие фактическую реализацию этого доменный контекст:

```text
File_Service/
├── models/                 domain structures, enums, input/result DTO
├── src/core/service/       business/application logic
├── src/core/repository/    persistence queries and transactional operations
├── src/core/handler/       gRPC transport mapping (если выделен отдельной папкой)
├── src/cmd/server/         bootstrap, dependencies, workers/consumers
└── scheme/                 SQL/ClickHouse migrations
```

При расхождении старого README с реализацией приоритет имеют `models`, `src/core/service`, фактическое подключение зависимостей при запуске в `src/cmd/server` и `scheme`.

### 1. Назначение и зона ответственности

File Service — единственный владелец **file metadata и object-storage жизненный цикл**. Он специально отделяет metadata plane от binary data plane.

```text
gRPC/REST path        carries metadata only
Object storage path  carries actual bytes
```

Это важно для больших файлов: API Gateway и Go gRPC services не становятся bandwidth proxy.

### 2. Архитектура выполнения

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

текущий local object storage — MinIO. Adapter концептуально S3-compatible.

### 3. Domain машина состояний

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

### 4. Модель данных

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


#### `files`

Метаданные бинарного объекта. Сами bytes живут в S3-compatible storage.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | File identity, возвращаемая другим доменные контексты как логическая ссылка. |
| `owner_user_id` | `UUID` | NOT NULL | User, создавший/владеющий объектом. |
| `resource_type` | `VARCHAR(64)` | NULL; paired with resource_id | Тип domain resource после LinkFile, например ticket/report/profile certification. |
| `resource_id` | `UUID` | NULL; paired with resource_type | ID domain resource. CHECK требует, чтобы type/id были одновременно null или non-null. |
| `name` | `VARCHAR(255)` | NOT NULL | Original/logical filename. |
| `content_type` | `VARCHAR(127)` | NOT NULL | Validated MIME type. |
| `size` | `BIGINT` | NOT NULL, >0 | Expected/confirmed object size. |
| `checksum` | `VARCHAR(128)` | NOT NULL | Integrity fingerprint supplied/validated by flow. |
| `object_key` | `VARCHAR(512)` | NOT NULL, UNIQUE | Internal S3 key; намеренно скрыт из public model. |
| `status` | `VARCHAR(32)` | default PENDING_UPLOAD, CHECK | `PENDING_UPLOAD\|UPLOADED\|LINKED\|DELETED\|QUARANTINED`. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |
| `deleted_at` | `TIMESTAMPTZ` | NULL | Soft-delete timestamp. |

**Индексы и типовые запросы**

- `files_owner_idx(owner_user_id,created_at DESC) WHERE status<>DELETED` — личные файлы.
- `files_resource_idx(resource_type,resource_id,created_at) WHERE status=LINKED` — files конкретного domain resource.
- `object_key UNIQUE` — один metadata record на S3 object key.


### 5. Go доменная модель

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

### 6. Методы сервиса

| Метод | Назначение | Storage side effect |
| --- | --- | --- |
| `Create` / CreateUpload | Создаёт metadata и presigned upload URL. | PostgreSQL INSERT + S3 presign; bytes ещё не загружены. |
| `Confirm` | Проверяет, что object реально появился и соответствует ожидаемым ограничениям. | S3 HEAD/stat + status `UPLOADED`. |
| `Link` | Привязывает uploaded file к domain resource. | `resource_type/resource_id`, status `LINKED`. |
| `Download` | Авторизует и выдаёт presigned GET. | No binary proxy через gRPC. |
| `Delete` | Soft-delete metadata и удаление/cleanup объекта согласно adapter policy. | status `DELETED`, object cleanup. |
| `List` | Список linked files resource-а с владение check. | PostgreSQL read. |


### 7. Upload flow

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

### 8. Download flow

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

### 9. Validation and limits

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

### 10. Linking semantics

`resource_type/resource_id` — logical cross-service reference. File Service не делает FK к Ticket/Profile/Report DB.

Типовые resource types:
- ticket report attachment;
- user profile avatar;
- work-profile certification;
- generated report.

Domain service сам отвечает за то, имеет ли actor право связать file с resource.

### 11. Kafka status

текущий File README прямо говорит:

```text
File Service does not use Kafka or outbox
```

Поэтому `files.events.v1`, встречающийся в Notification integration configuration, не должен трактоваться как текущий active File производитель событий.

Если позже потребуется asynchronous file-scanning/virus-check workflow, event model надо добавить явно, а не предполагать по имени topic.

### 12. Security considerations

- Не выдавать `object_key` client-у.
- Presigned URLs должны иметь короткий TTL.
- Проверять authorization на Download/List/Delete.
- MIME из client request нельзя считать единственным источником истины.
- Checksum помогает detect corrupted/wrong object.
- `QUARANTINED` можно использовать для anti-malware pipeline.
- S3 credentials доступны только service/platform, не browser.

### 13. Сценарии отказов

**Metadata создана, PUT не состоялся**  
Остаётся `PENDING_UPLOAD`; нужен periodic cleanup по age.

**PUT состоялся, Confirm не вызван**  
Object существует, metadata всё ещё pending; reconciliation может HEAD object и cleanup/confirm policy.

**DB commit succeeded, object delete failed**  
логическое удаление state позволяет повторная попытка object cleanup.

**MinIO unavailable**  
Metadata read может работать, но presign/upload/download path unavailable.


## SLA Service

### Структура исходного кода

Основные файлы, определяющие фактическую реализацию этого доменный контекст:

```text
SLA_Service/
├── models/                 domain structures, enums, input/result DTO
├── src/core/service/       business/application logic
├── src/core/repository/    persistence queries and transactional operations
├── src/core/handler/       gRPC transport mapping (если выделен отдельной папкой)
├── src/cmd/server/         bootstrap, dependencies, workers/consumers
└── scheme/                 SQL/ClickHouse migrations
```

При расхождении старого README с реализацией приоритет имеют `models`, `src/core/service`, фактическое подключение зависимостей при запуске в `src/cmd/server` и `scheme`.

### 1. Назначение и зона ответственности

SLA Service отделяет **временные обязательства по ticket** от самого Ticket жизненный цикл.

Ticket знает, что заявка `NEW/ASSIGNED/DONE`, а SLA знает:
- когда должна быть реакция;
- когда должно быть завершение;
- какое правило применено;
- был ли warning;
- был ли breach.

Это позволяет изменять SLA policies независимо от Ticket code.

### 2. Input/output model

Input:

```text
tickets.events.v1
```

Output:

```text
sla.events.v1
```

Источник истины для SLA rules/state — PostgreSQL.

### 3. Rule matching

Rules могут иметь nullable dimensions:

```text
department_id
category_id
priority
```

NULL означает wildcard.

Выбирается **наиболее специфичная active rule**. Conceptually:

```text
department + category + priority
        >
department + category
        >
department + priority
        >
category + priority
        >
single dimension
        >
global wildcard
```

Точная сортировка находится в репозиторий данных/service query logic, но бизнес-смысл именно такой: чем больше dimensions совпало, тем более specific rule.

### 4. Модель данных

```entity-relationship-diagram
notation crows-feet
typeface clean
sla_rules [icon: clock, color: blue] {
  id uuid pk
  name text
  department_id uuid
  category_id uuid
  priority text
  response_seconds bigint
  resolution_seconds bigint
  warning_percent int
  active bool
}
ticket_slas [icon: timer, color: orange] {
  id uuid pk
  ticket_id uuid unique
  rule_id uuid fk
  department_id uuid
  category_id uuid
  priority text
  status text
  response_deadline timestamptz
  resolution_deadline timestamptz
  responded_at timestamptz
  completed_at timestamptz
  response_breached bool
  resolution_breached bool
  version int
}
sla_history [icon: history, color: gray] {
  id uuid pk
  ticket_sla_id uuid fk
  ticket_id uuid
  event_type text
  details text
  occurred_at timestamptz
}
ticket_event_inbox [icon: inbox, color: purple] {
  event_id text pk
  event_type text
  ticket_id uuid
  payload jsonb
}
outbox_events [icon: send, color: green] {
  id uuid pk
  aggregate_id uuid
  event_type text
  payload jsonb
  status text
}
sla_rules.id < ticket_slas.rule_id
ticket_slas.id < sla_history.ticket_sla_id
```


#### `sla_rules`

Policy table. Rule может быть глобальным или scoped на department/category/priority.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, gen_random_uuid() | Primary key сущности. |
| `name` | `TEXT` | NOT NULL | Человекочитаемое имя rule. |
| `department_id` | `UUID` | NULL | Optional scope по department. |
| `category_id` | `UUID` | NULL | Optional scope по Ticket category. |
| `priority` | `TEXT` | NULL; CHECK | Optional priority `LOW\|MEDIUM\|HIGH\|EMERGENCY`. |
| `response_seconds` | `BIGINT` | >0 | Максимальное время до реакции. |
| `resolution_seconds` | `BIGINT` | >= response_seconds | Максимальное время до resolution. |
| `warning_percent` | `INTEGER` | default 80, 1..99 | На какой доле deadline послать warning. |
| `active` | `BOOLEAN` | default true | Только active rules участвуют в matching. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- Functional unique index через `COALESCE` запрещает две active rules с одинаковым scope.
- Scope uniqueness считает NULL wildcard-значением.

**Замечания**

Migration seed создаёт default rule для каждой priority: emergency/high/medium/low.

#### `ticket_slas`

Materialized SLA state для одного ticket.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | SLA aggregate ID. |
| `ticket_id` | `UUID` | NOT NULL, UNIQUE | Один текущий SLA state на Ticket. |
| `rule_id` | `UUID` | FK → sla_rules | Rule, выбранная при расчёте. |
| `department_id` | `UUID` | NOT NULL | Snapshot source ticket dimension. |
| `category_id` | `UUID` | NOT NULL | Snapshot category. |
| `priority` | `TEXT` | NOT NULL | Snapshot priority. |
| `status` | `TEXT` | CHECK | `ACTIVE\|COMPLETED\|CANCELLED`. |
| `response_deadline` | `TIMESTAMPTZ` | NOT NULL | Абсолютный deadline реакции. |
| `resolution_deadline` | `TIMESTAMPTZ` | NOT NULL | Абсолютный deadline завершения. |
| `responded_at` | `TIMESTAMPTZ` | NULL | Когда response считается выполненным. |
| `completed_at` | `TIMESTAMPTZ` | NULL | Когда ticket завершён. |
| `response_breached` | `BOOLEAN` | default false | Latch: breach уже зафиксирован. |
| `resolution_breached` | `BOOLEAN` | default false |  |
| `response_warning_sent` | `BOOLEAN` | default false | Предотвращает повторный warning. |
| `resolution_warning_sent` | `BOOLEAN` | default false |  |
| `version` | `INTEGER` | default 1 | Optimistic/versioned state. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- `(status,response_deadline,resolution_deadline)` — deadline scanner.
- `(department_id,created_at DESC)` — scoped administration/analytics.

#### `sla_history`

Append-style history SLA жизненный цикл.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `ticket_sla_id` | `UUID` | FK → ticket_slas | Идентификатор связанной сущности. |
| `ticket_id` | `UUID` | NOT NULL | Логическая ссылка на Ticket Service либо локальный FK внутри Ticket domain. |
| `event_type` | `TEXT` | NOT NULL | CREATED/RESPONSE_WARNING/BREACHED/etc. |
| `details` | `TEXT` | default `''` | Diagnostic/domain details. |
| `occurred_at` | `TIMESTAMPTZ` | default now() | Timestamp доменного события/изменения состояния. |

**Индексы и типовые запросы**

- `(ticket_id,occurred_at DESC)` — ticket SLA timeline.

#### `ticket_event_inbox`

Inbox/dedup входных Ticket events.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `event_id` | `TEXT` | PK | Kafka/доменное событие identity. |
| `event_type` | `TEXT` | NOT NULL | Тип доменного/интеграционного события. |
| `ticket_id` | `UUID` | NOT NULL | Логическая ссылка на Ticket Service либо локальный FK внутри Ticket domain. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять event contract без жёсткой табличной схемы. |
| `processed_at` | `TIMESTAMPTZ` | default now() | Время, когда потребитель закончил обработку события. |

#### `outbox_events`

SLA output events.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `aggregate_type` | `TEXT` | NOT NULL |  |
| `aggregate_id` | `UUID` | NOT NULL | Идентификатор связанной сущности. |
| `event_type` | `TEXT` | NOT NULL | Тип доменного/интеграционного события. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять event contract без жёсткой табличной схемы. |
| `status` | `TEXT` | default PENDING | Текущее состояние сущности/процесса; допустимые значения ограничиваются доменной машина состояний. |
| `attempts` | `INTEGER` | default 0 | Количество попыток обработки/доставки; используется повторная попытка/backoff логикой. |
| `next_attempt_at` | `TIMESTAMPTZ` | default now() | Не раньше какого момента обработчик может повторить обработку. |
| `locked_at` | `TIMESTAMPTZ` | NULL | Время захвата записи обработчик-ом; помогает координировать конкурентных потребители/обработчики. |
| `last_error` | `TEXT` | NULL | Последняя техническая ошибка; нужна для диагностики и повторная попытка policy. |
| `sent_at` | `TIMESTAMPTZ` | NULL | Время успешной публикации/доставки. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |

**Индексы и типовые запросы**

- `sla_outbox_pending_idx(status,next_attempt_at,created_at)` — повторная попытка relay queue.


### 5. SLA event types

Go model содержит:

```text
CREATED
RESPONSE_RECORDED
RESPONSE_WARNING
RESPONSE_BREACHED
RESOLUTION_WARNING
RESOLUTION_BREACHED
RECALCULATED
COMPLETED
CANCELLED
```

Эти события формируют отдельный explainable timeline.

### 6. Методы сервиса

| Метод | Назначение | Ключевая логика |
| --- | --- | --- |
| `CreateRule` | Создать SLA policy. | Validate response/resolution/warning/scope. |
| `GetRule` | Получить rule. | Read-only. |
| `UpdateRule` | Изменить policy. | Проверка invariants и conflict scope. |
| `DeleteRule` | Деактивировать/удалить rule согласно репозиторий данных semantics. | Нельзя разрушить уже созданные TicketSLA references. |
| `ListRules` | Фильтры scope/priority/active. | Admin use. |
| `GetTicketSLA` | Текущий SLA конкретного ticket. | Read текущий materialized state. |
| `ListSLAs` | Фильтры department/status/breached. | Operational dashboards. |
| `ListHistory` | Timeline SLA. | Audit/explanation. |
| `Consume` | Применить Ticket event. | Inbox dedup + rule match + state transition + outbox. |
| `CheckDeadlines` | Фоновый warning/breach scanner. | `FOR UPDATE SKIP LOCKED`, idempotent flags. |


### 7. Ticket event processing

```sequence-diagram
typeface clean
autoNumber on
Kafka [icon: kafka] --> SLA [icon: clock]: tickets.events.v1
SLA > PostgreSQL [icon: postgresql]: check ticket_event_inbox(event_id)
alt [label: first delivery] {
  SLA > SLA: map ticket event
  SLA > PostgreSQL: select most-specific active rule
  SLA > PostgreSQL: BEGIN
  SLA > PostgreSQL: create/update ticket_slas
  SLA > PostgreSQL: append sla_history
  SLA > PostgreSQL: INSERT outbox event
  SLA > PostgreSQL: INSERT inbox event
  SLA > PostgreSQL: COMMIT
  SLA --> Kafka: sla.events.v1 via outbox
}
else [label: duplicate] {
  SLA > SLA: no-op
}
```


Inbox и business update должны быть согласованы так, чтобы повторная доставка Kafka message не повторила warning/history/outbox side effects.

### 8. Deadline scanner

```sequence-diagram
typeface clean
autoNumber on
Scanner [icon: clock] > PostgreSQL [icon: postgresql]: lock due ACTIVE SLAs SKIP LOCKED
loop [label: each due SLA] {
  Scanner > Scanner: compute warning/breach transition
  Scanner > PostgreSQL: update flags/version
  Scanner > PostgreSQL: append sla_history
  Scanner > PostgreSQL: append outbox event
}
PostgreSQL > Scanner: commit
Scanner --> Kafka [icon: kafka]: warning/breach events via relay
```


`FOR UPDATE SKIP LOCKED` позволяет запустить несколько SLA replicas/обработчики:
- каждый lock-ит свою порцию due rows;
- соседняя replica пропускает уже locked row;
- нет global mutex;
- горизонтальное масштабирование scanner-а остаётся безопасным.

### 9. Warning latches

Поля:
- `response_warning_sent`;
- `resolution_warning_sent`;
- breach flags

работают как **latches**. Даже если scanner проверит ту же overdue row много раз, доменное событие не должен публиковаться повторно.

### 10. Recalculation semantics

Если Ticket priority/category/department изменились, SLA может пересчитать rule/deadlines. Такое изменение должно быть отражено `RECALCULATED` history event, а не silently rewrite past obligations.

### 11. Why deadlines are absolute timestamps

Хранение только `response_seconds` недостаточно. После выбора rule сохраняются `response_deadline`/`resolution_deadline`, потому что:
- дальнейшее изменение policy не должно ретроактивно менять уже начатый SLA без явного recalculation;
- scanner получает простой indexed time comparison;
- audit может объяснить конкретный breach.

### 12. отказ modes

- Kafka duplicate → inbox no-op.
- Scanner crashes after lock → transaction rollback/lock release.
- Kafka unavailable → SLA state commits + outbox повторная попытка.
- No matching custom rule → seeded defaults обеспечивают fallback для priorities.
- Clock correctness важна: cluster nodes должны иметь sane time synchronization.
- Rule deletion не должна orphan `ticket_slas.rule_id`.


## Notification Service

### Структура исходного кода

Основные файлы, определяющие фактическую реализацию этого доменный контекст:

```text
Notification_Service/
├── models/                 domain structures, enums, input/result DTO
├── src/core/service/       business/application logic
├── src/core/repository/    persistence queries and transactional operations
├── src/core/handler/       gRPC transport mapping (если выделен отдельной папкой)
├── src/cmd/server/         bootstrap, dependencies, workers/consumers
└── scheme/                 SQL/ClickHouse migrations
```

При расхождении старого README с реализацией приоритет имеют `models`, `src/core/service`, фактическое подключение зависимостей при запуске в `src/cmd/server` и `scheme`.

### 1. Назначение и зона ответственности

Notification Service разделяет два уровня:

```text
Notification = что пользователь должен увидеть
Delivery     = как конкретно это доставляется
```

Это принципиально важно. In-app notification может успешно существовать в PostgreSQL даже если FCM/SMTP временно недоступны.

Источник истины:

```text
PostgreSQL
```

Live transport:

```text
Redis Pub/Sub -> API Gateway WebSocket
```

External delivery:
- FCM HTTP v1;
- SMTP;
- pluggable SMS adapter.

### 2. Architecture

```text
Kafka domain events
        |
        v
Notification Consumer
        |
        +--> Inbox dedup
        +--> Recipient projection
        +--> Templates / Preferences
        |
        v
PostgreSQL durable notification
        |
        +--> Redis Pub/Sub --> Gateway WebSocket
        |
        +--> Delivery queue --> FCM / SMTP / SMS
```

### 3. Модель данных

```entity-relationship-diagram
notation crows-feet
typeface clean
notification_preferences [icon: settings, color: blue] {
  user_id uuid pk
  in_app_enabled bool
  push_enabled bool
  email_enabled bool
  sms_enabled bool
  email text
  phone text
  updated_at timestamptz
}
devices [icon: smartphone, color: purple] {
  id uuid pk
  user_id uuid
  token text unique
  platform text
  active bool
}
notification_templates [icon: file-text, color: orange] {
  id uuid pk
  event_type text
  channel text
  subject text
  body text
  active bool
}
notifications [icon: bell, color: blue] {
  id uuid pk
  event_id text
  user_id uuid
  event_type text
  title text
  body text
  data jsonb
  read bool
  read_at timestamptz
}
deliveries [icon: send, color: green] {
  id uuid pk
  notification_id uuid fk
  channel text
  recipient text
  status text
  attempts int
  next_attempt_at timestamptz
  last_error text
}
event_inbox [icon: inbox, color: gray] {
  event_id text pk
  event_type text
  topic text
  payload jsonb
}
ticket_recipients [icon: users, color: purple] {
  ticket_id uuid pk
  user_id uuid
  department_id uuid
  brigade_id uuid
}
notifications.id < deliveries.notification_id
```


#### `notification_preferences`

Per-user channel preferences и delivery addresses.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `user_id` | `UUID` | PK | User identity. |
| `in_app_enabled` | `BOOL` | default true | Создавать in-app notification. |
| `push_enabled` | `BOOL` | default true | Разрешён ли FCM push. |
| `email_enabled` | `BOOL` | default true | Разрешена ли email delivery. |
| `sms_enabled` | `BOOL` | default false | SMS выключен по default. |
| `email` | `TEXT` | NULL | Delivery address override/profile snapshot. |
| `phone` | `TEXT` | NULL | SMS recipient. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

#### `devices`

Зарегистрированные push endpoints пользователя.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, gen_random_uuid() | Primary key сущности. |
| `user_id` | `UUID` | NOT NULL | Логический/локальный идентификатор пользователя; если FK не объявлен, владелец пользователя находится в Auth Service. |
| `token` | `TEXT` | NOT NULL, UNIQUE | FCM/device registration token. |
| `platform` | `TEXT` | CHECK | `android\|ios\|web`. |
| `active` | `BOOL` | default true | Invalid/removed token деактивируется, а не обязательно удаляется. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- Partial `devices_user_idx(user_id) WHERE active` — fan-out по active devices.

#### `notification_templates`

Event type + channel template.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `event_type` | `TEXT` | NOT NULL | доменное событие semantic key, например `sla.RESPONSE_WARNING`. |
| `channel` | `TEXT` | CHECK | `IN_APP\|PUSH\|EMAIL\|SMS`. |
| `subject` | `TEXT` | default `''` | Заголовок; email/push may use it. |
| `body` | `TEXT` | NOT NULL | Template text с placeholders. |
| `active` | `BOOL` | default true | Булевый флаг состояния/поведения. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- UNIQUE `(event_type,channel)` — одна active row/version slot на channel type.

**Замечания**

Migration seed содержит templates SLA warning/breach и ticket assigned/completed.

#### `notifications`

надёжно сохраняемое user-facing notification. Это Источник истины для unread/history.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `event_id` | `TEXT` | NOT NULL | Source доменное событие. |
| `user_id` | `UUID` | NOT NULL | Recipient. |
| `event_type` | `TEXT` | NOT NULL | Тип доменного/интеграционного события. |
| `title` | `TEXT` | NOT NULL |  |
| `body` | `TEXT` | NOT NULL |  |
| `data` | `JSONB` | default `{}` | Нечувствительные structured identifiers для navigation/actions. |
| `read` | `BOOL` | default false | Булевый флаг состояния/поведения. |
| `read_at` | `TIMESTAMPTZ` | NULL | Timestamp доменного события/изменения состояния. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |

**Индексы и типовые запросы**

- UNIQUE `(event_id,user_id)` — повтор Kafka event не создаёт второй in-app notification.
- `(user_id,created_at DESC)` — inbox timeline.

#### `deliveries`

Физические channel delivery attempts.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `notification_id` | `UUID` | FK → notifications | Один надёжно сохраняемое notification может иметь несколько deliveries. |
| `channel` | `TEXT` | NOT NULL | PUSH/EMAIL/SMS/и т.д. |
| `recipient` | `TEXT` | NOT NULL | Email, phone, push token или internal recipient key. |
| `status` | `TEXT` | default PENDING | обработчик жизненный цикл; code supports повторная попытка/dead semantics. |
| `provider_id` | `TEXT` | NULL | External provider message ID. |
| `attempts` | `INT` | default 0 | Количество попыток обработки/доставки; используется повторная попытка/backoff логикой. |
| `next_attempt_at` | `TIMESTAMPTZ` | default now() | Не раньше какого момента обработчик может повторить обработку. |
| `last_error` | `TEXT` | NULL | Последняя техническая ошибка; нужна для диагностики и повторная попытка policy. |
| `locked_at` | `TIMESTAMPTZ` | NULL | Claim coordination. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- UNIQUE `(notification_id,channel,recipient)` — channel-recipient idempotency.
- `deliveries_work_idx(status,next_attempt_at)` — обработчик queue.

#### `event_inbox`

Kafka dedup table.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `event_id` | `TEXT` | PK | Уникальный идентификатор события для дедупликации и идемпотентной обработки. |
| `event_type` | `TEXT` | NOT NULL | Тип доменного/интеграционного события. |
| `topic` | `TEXT` | NOT NULL | Kafka topic-источник или назначение события. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять event contract без жёсткой табличной схемы. |
| `processed_at` | `TIMESTAMPTZ` | default now() | Время, когда потребитель закончил обработку события. |

#### `ticket_recipients`

Локальная projection routing ticket-Связанные разделы events to recipients.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `ticket_id` | `UUID` | PK | Логическая ссылка на Ticket Service либо локальный FK внутри Ticket domain. |
| `user_id` | `UUID` | NULL | Ticket owner/текущий user recipient. |
| `department_id` | `UUID` | NULL | Department dimension. |
| `brigade_id` | `UUID` | NULL | Assigned brigade. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Замечания**

Это projection, а не Источник истины Ticket. Она нужна Notification, чтобы не вызывать Ticket/Profile/Brigade синхронно на каждый incoming event.


### 4. Методы сервиса

| Метод | Назначение |
| --- | --- |
| `Consume` | Дедуплицирует доменное событие, обновляет projections, создаёт надёжно сохраняемое notification/deliveries. |
| `List` | Возвращает user inbox, total/unread counts. |
| `MarkRead` | Read state одной notification. |
| `MarkAllRead` | Массово помечает inbox прочитанным. |
| `GetPreferences` / `SavePreferences` | User channel preferences. |
| `RegisterDevice` / `DeleteDevice` | Push endpoint жизненный цикл. |
| `UpsertTemplate` / `ListTemplates` | Административное управление templates. |
| `ListDeliveries` | Диагностика physical channel deliveries. |


### 5. Event ingestion

```sequence-diagram
typeface clean
autoNumber on
Kafka [icon: kafka] --> Notification [icon: bell]: domain event
Notification > PostgreSQL [icon: postgresql]: check event_inbox
Notification > Notification: resolve recipients + template + preferences
Notification > PostgreSQL: BEGIN
Notification > PostgreSQL: INSERT durable notifications
Notification > PostgreSQL: INSERT deliveries per enabled channel
Notification > PostgreSQL: INSERT inbox event
Notification > PostgreSQL: COMMIT
Notification > Redis [icon: redis]: Pub/Sub live notification
Notification > Gateway [icon: gateway]: subscriber receives live payload
Gateway > Browser [icon: monitor]: WebSocket push
```


Дедупликация реализована на двух уровнях:
- `event_inbox.event_id`;
- `notifications UNIQUE(event_id,user_id)`.

Это полезно, потому что event может приводить к нескольким recipients, но один recipient не должен получить duplicate надёжно сохраняемое notification.

### 6. Delivery обработчик

```sequence-diagram
typeface clean
autoNumber on
Worker [icon: send] > PostgreSQL [icon: postgresql]: claim due PENDING/RETRY deliveries
alt [label: PUSH] {
  Worker > FCM [icon: firebase]: HTTP v1 push
}
else [label: EMAIL] {
  Worker > SMTP [icon: mail]: send
}
else [label: SMS adapter] {
  Worker > SMSProvider [icon: message-square]: send
}
alt [label: success] {
  Worker > PostgreSQL: status=SENT + provider_id
}
else [label: transient failure] {
  Worker > PostgreSQL: attempts++, exponential next_attempt_at
}
else [label: attempts >= 8] {
  Worker > PostgreSQL: status=DEAD
}
```


README фиксирует:
- exponential backoff;
- после восьми неудачных attempts delivery становится `DEAD`;
- invalid FCM token автоматически деактивируется.

Это означает, что доменное событие processing не должен блокироваться ожиданием внешнего provider.

### 7. WebSocket semantics

Gateway endpoint:

```text
GET /notifications/ws
```

Live notification приходит через Redis Pub/Sub.

Но Redis Pub/Sub **не надёжно сохраняемое**. Если browser disconnected, сообщение не «ждёт» его в Redis.

Поэтому после reconnect client должен выполнять:

```text
POST /notifications/list
```

и восстанавливать missed messages из PostgreSQL.

### 8. Data minimization

Push data должны содержать только non-sensitive identifiers, например `ticket_id`. Full personal/domain data не следует отправлять в FCM payload:
- provider является внешней стороной;
- lock-screen notification может быть видна третьим лицам;
- push payload может логироваться SDK/provider-ом.

### 9. Topic subscriptions

Configuration содержит multiple domain topics, включая tickets/SLA/dispatch/departments/brigades/locations/routing/files/reports.

Но topic presence не означает, что производитель событий уже существует. На текущем code:
- Dispatch производитель событий не подтверждён;
- File Service Kafka не использует.

Notification должен gracefully tolerate отсутствие events из пока неактивных integrations.

### 10. Recipient projection

`ticket_recipients` уменьшает synchronous coupling. Notification может определить, кого уведомить, на основе событий и локального snapshot, не вызывая Ticket/Brigade/Profile во время каждого Consume.

Это делает потребитель path:
- быстрее;
- устойчивее к partial outages;
- replayable.

### 11. Preferences semantics

Preferences определяют delivery channels, но не обязательно удаляют саму business notification. Правильная модель:
- in-app source может быть сохранён;
- отдельные channel deliveries создаются только если enabled.

Для critical system notifications policy может отдельно определять channels, которые нельзя полностью отключить.

### 12. отказ modes

**Redis down**  
надёжно сохраняемое PostgreSQL notification создаётся, live WebSocket fan-out временно теряется; client восстановится через List.

**FCM/SMTP down**  
Delivery остаётся повторная попыткаable; core consume не должен откатывать notification.

**Invalid device token**  
Deactivate device, не повторная попытка бесконечно.

**Duplicate Kafka message**  
Inbox/unique constraint → no duplicate notification.

**Template malformed/missing**  
Нужен controlled fallback или DEAD/error state, а не panic группа потребителей.


## Audit Service

### Структура исходного кода

Основные файлы, определяющие фактическую реализацию этого доменный контекст:

```text
Audit_Service/
├── models/                 domain structures, enums, input/result DTO
├── src/core/service/       business/application logic
├── src/core/repository/    persistence queries and transactional operations
├── src/core/handler/       gRPC transport mapping (если выделен отдельной папкой)
├── src/cmd/server/         bootstrap, dependencies, workers/consumers
└── scheme/                 SQL/ClickHouse migrations
```

При расхождении старого README с реализацией приоритет имеют `models`, `src/core/service`, фактическое подключение зависимостей при запуске в `src/cmd/server` и `scheme`.

### 1. Назначение и зона ответственности

Audit Service — независимый append-only модель для чтения. Он не принимает бизнес-решения и не находится в critical путь записи других services.

Architecture:

```text
Domain services
    |
    v
Kafka
    |
    v
Audit consumer
    |
    v
Immutable PostgreSQL audit_entries
```

Преимущество такого подхода: сбой Audit не должен останавливать Ticket/Brigade/Auth transaction. Audit догоняет stream после восстановления.

### 2. Security objective

Audit должен отвечать на вопросы:
- кто выполнил действие;
- над какой entity;
- когда действие произошло;
- из какого request/trace;
- какой event был источником;
- какие безопасные details были переданы.

При этом audit log сам не должен становиться хранилищем secrets.

### 3. Модель данных

```entity-relationship-diagram
notation crows-feet
typeface clean
audit_entries [icon: shield-check, color: blue] {
  id uuid pk
  event_id text
  topic text
  action text
  actor_id uuid
  entity_type text
  entity_id text
  request_id text
  trace_id text
  data jsonb
  occurred_at timestamptz
  recorded_at timestamptz
}
```


#### `audit_entries`

Append-only security/operational audit модель для чтения built from доменные события.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, gen_random_uuid() | Internal audit row ID. |
| `event_id` | `TEXT` | NOT NULL | Source event identity. |
| `topic` | `TEXT` | NOT NULL | Kafka topic source. |
| `action` | `TEXT` | NOT NULL | Normalized action/event semantic. |
| `actor_id` | `UUID` | NULL | User/actor who caused original action if known. |
| `entity_type` | `TEXT` | NULL | Type of affected domain entity. |
| `entity_id` | `TEXT` | NULL | Entity ID kept as text to support heterogeneous identifiers. |
| `request_id` | `TEXT` | NULL | Edge request correlation. |
| `trace_id` | `TEXT` | NULL | OpenTelemetry trace correlation. |
| `data` | `JSONB` | NOT NULL | Sanitized event payload / audit details. |
| `occurred_at` | `TIMESTAMPTZ` | NOT NULL | When source action occurred. |
| `recorded_at` | `TIMESTAMPTZ` | default now() | When Audit persisted it. |

**Индексы и типовые запросы**

- UNIQUE `(topic,event_id)` — Kafka replay/duplicate safety.
- `recorded_at DESC` — chronological administration.
- `(actor_id,recorded_at DESC)` partial — actions user-а.
- `(entity_type,entity_id,recorded_at DESC)` — entity audit timeline.
- `(action,recorded_at DESC)` — action filtering.
- `request_id`, `trace_id` partial indexes — инцидент correlation.

**Замечания**

DB trigger `audit_entries_no_update` raises an exception on UPDATE or DELETE. Это database-level append-only guarantee, а не только соглашение application code.


### 4. Методы сервиса

| Метод | Назначение |
| --- | --- |
| `Consume` | Нормализует Kafka event, sanitizes payload и append-ит audit row. |
| `Get` | Получает audit entry по internal ID. |
| `List` | Фильтры actor/action/entity/request/trace/topic/time с pagination. |


### 5. Ingestion

```sequence-diagram
typeface clean
autoNumber on
Kafka [icon: kafka] --> Audit [icon: shield-check]: domain event
Audit > Audit: normalize/sanitize event
Audit > PostgreSQL [icon: postgresql]: INSERT audit_entries
alt [label: first topic+event_id] {
  PostgreSQL > Audit: inserted
}
else [label: duplicate] {
  PostgreSQL > Audit: unique violation -> idempotent no-op
}
Admin [icon: user] > Gateway [icon: gateway]: audit query
Gateway > Audit: List(filter)
Audit > PostgreSQL: indexed query
Audit > Gateway: entries
```


потребитель independently commits own Kafka offsets/group progress. Replaying stream не создаёт duplicate rows из-за `(topic,event_id)`.

### 6. Immutability

Migration создаёт trigger:

```text
BEFORE UPDATE OR DELETE
    -> raise "audit entries are immutable"
```

Это важнее, чем запрет методов Update/Delete в Go:
- ошибочный репозиторий данных code также не изменит rows;
- администратор application-level API не может переписать history;
- audit semantics закреплены в storage.

Для настоящего compliance-grade immutable Централизованные логи дополнительно нужны:
- DB role separation;
- backup/WORM policy;
- защита от superuser tampering;
- срок хранения policy.

### 7. Sanitization

репозиторий данных содержит отдельный `sanitizer.go`. Audit ingestion должен удалять/маскировать:
- password;
- access/refresh tokens;
- authorization headers;
- private keys;
- sensitive personal payload where unnecessary.

Принцип: audit фиксирует **действие**, а не копирует целиком секретный request.

### 8. Query model

`Filter` поддерживает:
- `ActorID`;
- `Action`;
- `EntityType/EntityID`;
- `RequestID`;
- `TraceID`;
- `Topic`;
- time range;
- limit/offset.

Это позволяет перейти от user report/request ID к distributed trace и обратно к доменное событие.

### 9. Time semantics

`occurred_at` и `recorded_at` специально различаются.

```text
occurred_at = source event time
recorded_at = audit ingestion time
```

Разница между ними показывает потребитель lag/outage/replay.

### 10. отказ modes

- Audit PostgreSQL down → Kafka потребитель stops/doesn't advance; сервис-источникs continue.
- Duplicate event → unique constraint no-op.
- Bad payload → sanitizer/parser должен controlled-error, не писать secrets/raw invalid content.
- Kafka срок хранения меньше downtime Audit → возможна потеря audit events; срок хранения должна соответствовать recovery objective.
- Superuser DB access всё ещё способен обойти обычный application control; для compliance нужен platform-level governance.


## Analytics Service

### Структура исходного кода

Основные файлы, определяющие фактическую реализацию этого доменный контекст:

```text
Analytics_Service/
├── models/                 domain structures, enums, input/result DTO
├── src/core/service/       business/application logic
├── src/core/repository/    persistence queries and transactional operations
├── src/core/handler/       gRPC transport mapping (если выделен отдельной папкой)
├── src/cmd/server/         bootstrap, dependencies, workers/consumers
└── scheme/                 SQL/ClickHouse migrations
```

При расхождении старого README с реализацией приоритет имеют `models`, `src/core/service`, фактическое подключение зависимостей при запуске в `src/cmd/server` и `scheme`.

### 1. Назначение и зона ответственности

Analytics Service — **event-driven analytical модель для чтения**, не Источник истины для operational writes.

```text
Transactional services
      |
      v
    Kafka
      |
      v
 Analytics
      |
      v
 ClickHouse
```

Он нужен, чтобы dashboards/reports не выполняли тяжёлые aggregation queries по production PostgreSQL databases каждого доменный контекст.

### 2. Why ClickHouse

Workload Analytics:
- append-heavy event ingestion;
- scans по time range;
- GROUP BY dimensions;
- ratios/averages/time series;
- large historical window.

Это columnar workload, поэтому ClickHouse подходит лучше OLTP PostgreSQL.

### 3. Data model

```entity-relationship-diagram
notation crows-feet
typeface clean
domain_events [icon: bar-chart-3, color: blue] {
  topic LowCardinality_String
  event_id String
  event_type LowCardinality_String
  entity_id String
  ticket_id String
  department_id String
  category_id String
  brigade_id String
  user_id String
  priority LowCardinality_String
  status LowCardinality_String
  latitude Nullable_Float64
  longitude Nullable_Float64
  payload String
  occurred_at DateTime64
  ingested_at DateTime64
  version UInt64
}
```


#### `analytics.domain_events`

Унифицированный event fact table в ClickHouse.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `topic` | `LowCardinality(String)` | NOT NULL by ClickHouse semantics | Source domain stream; LowCardinality экономит память на повторяющихся строках. |
| `event_id` | `String` | ORDER BY part | Стабильный ID event. |
| `event_type` | `LowCardinality(String)` |  | Тип event для фильтрации/агрегации. |
| `entity_id` | `String` |  | Общий affected entity ID. |
| `ticket_id` | `String` |  | Denormalized ticket dimension. |
| `department_id` | `String` |  | Department dimension. |
| `category_id` | `String` |  | Category dimension. |
| `brigade_id` | `String` |  | Brigade dimension. |
| `user_id` | `String` |  | User dimension. |
| `priority` | `LowCardinality(String)` |  | Ticket priority/event dimension. |
| `status` | `LowCardinality(String)` |  | жизненный цикл status/event dimension. |
| `latitude` | `Nullable(Float64)` | NULL | Optional geo dimension. |
| `longitude` | `Nullable(Float64)` | NULL |  |
| `payload` | `String` |  | Raw/normalized JSON payload for dimensions not promoted to columns. |
| `occurred_at` | `DateTime64(3,'UTC')` | partition key month | Source event time. |
| `ingested_at` | `DateTime64(3,'UTC')` | default now64(3) | Analytics ingestion time. |
| `version` | `UInt64` |  | ReplacingMergeTree version used for replacement/dedup semantics. |

**Индексы и типовые запросы**

- `ENGINE = ReplacingMergeTree(version)` — newer version can replace same sorting-key event.
- `PARTITION BY toYYYYMM(occurred_at)` — time partition pruning.
- `ORDER BY (topic,event_id)` — event identity locality.
- `TTL occurred_at + INTERVAL 5 YEAR DELETE` — built-in срок хранения.


### 4. Denormalized dimensions

Поля `ticket_id/department_id/category_id/brigade_id/...` сознательно materialized в fact table.

Если бы Analytics на каждый dashboard делал:
```text
ClickHouse event
 -> gRPC Ticket
 -> gRPC Department
 -> gRPC Brigade
```
то analytical модель для чтения потерял бы смысл.

Event потребитель поэтому извлекает commonly queried dimensions при ingest.

### 5. Методы сервиса

| Метод | Что считает |
| --- | --- |
| `Consume` | Преобразует Kafka event в ClickHouse fact row. |
| `Overview` | Created/completed/canceled/active tickets, completion rate, avg response/resolution. |
| `SLA` | Warnings/breaches/completed и breach rate. |
| `Breakdown` | Grouped count/percent по выбранному dimension. |
| `Daily` | Daily created/completed/canceled/SLA breach series. |
| `AssetSummary` | Asset created/инциденты/repeated/ремонты/осмотры/critical + breakdowns. |


### 6. Ingestion and query flow

```sequence-diagram
typeface clean
autoNumber on
Kafka [icon: kafka] --> Analytics [icon: bar-chart-3]: domain event
Analytics > Analytics: normalize dimensions from payload
Analytics > ClickHouse [icon: clickhouse]: INSERT domain_events(version)
ClickHouse > Analytics: accepted
Admin [icon: user] > Gateway [icon: gateway]: analytics query
Gateway > Analytics: Overview/SLA/Breakdown/Daily
Analytics > ClickHouse: aggregate SQL with filters
ClickHouse > Analytics: aggregate rows
Analytics > Gateway: read model
```


### 7. Replaying events

README прямо указывает, что analytical model можно перестроить через новый Kafka группа потребителей.

Это важное свойство:
- ClickHouse — derived state;
- source events находятся в Kafka в пределах срок хранения;
- новая версия projection может replay history.

Для полного rebuild beyond Kafka срок хранения понадобится надёжно сохраняемое archive/raw events policy.

### 8. ReplacingMergeTree semantics

Sorting key:
```text
(topic,event_id)
```

Version:
```text
UInt64
```

`ReplacingMergeTree(version)` позволяет newer representation одного event вытеснить old при background merge.

Но это **eventual physical deduplication**. Query, требующий немедленно collapse duplicates, должен учитывать ClickHouse semantics (`FINAL` или aggregation strategy), иначе кратковременно могут существовать multiple versions до merge.

### 9. Query filters

`models.Filter`:
- `From/To`;
- `DepartmentID`;
- `CategoryID`;
- `Priority`.

Это соответствует promoted dimensions table и позволяет partition/time + dimension pruning.

### 10. Asset analytics

Asset events также проецируются в generic domain table. `AssetSummary` строит:
- created;
- инциденты;
- repeated отказы;
- ремонты;
- осмотры;
- critical count;
- by type/district breakdown.

То есть Analytics не ограничен Ticket domain.

### 11. текущий HA status

текущий Kubernetes base содержит single ClickHouse workload.

README рекомендует для пригодный для production HA при подтверждённой нагрузке:
- ClickHouse Keeper;
- replicated local tables;
- Distributed tables;
- минимум 2 shards × 2 replicas.

Это **recommended target**, а не текущая implemented topology.

### 12. отказ modes

**ClickHouse down**  
Kafka потребитель lag растёт; transactional services продолжают работать.

**потребитель bug / bad projection**  
Создать new группа потребителей + rebuild fixed модель для чтения.

**Duplicate/reordered events**  
Version + event identity должны нормализовать representation; business aggregate reconstruction требует event-specific ordering logic.

**Analytics unavailable**  
Operational Ticket/Dispatch path не должен зависеть от него. Report generation временно не работает, но core workflow продолжает работать.


## Report Service

### Структура исходного кода

Основные файлы, определяющие фактическую реализацию этого доменный контекст:

```text
Report_Service/
├── models/                 domain structures, enums, input/result DTO
├── src/core/service/       business/application logic
├── src/core/repository/    persistence queries and transactional operations
├── src/core/handler/       gRPC transport mapping (если выделен отдельной папкой)
├── src/cmd/server/         bootstrap, dependencies, workers/consumers
└── scheme/                 SQL/ClickHouse migrations
```

При расхождении старого README с реализацией приоритет имеют `models`, `src/core/service`, фактическое подключение зависимостей при запуске в `src/cmd/server` и `scheme`.

### 1. Назначение и зона ответственности

Report Service — asynchronous document-generation доменный контекст.

Он не должен сам делать тяжёлые joins по operational PostgreSQL. Источник analytical datasets:

```text
Analytics Service
```

Хранение generated binary:

```text
File Service -> MinIO/S3
```

Report хранит только job state и logical `file_id`.

### 2. Why asynchronous jobs

PDF/XLSX generation может:
- читать большой dataset;
- занимать секунды/минуты;
- временно падать из-за Analytics/File;
- требовать повторная попытка.

Поэтому HTTP request не ждёт весь pipeline:

```text
Create -> PENDING -> worker -> COMPLETED/FAILED
```

Client polling/List/Get получает status.

### 3. Report types and formats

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

### 4. Модель данных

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


#### `reports`

Очередь и надёжно сохраняемое состояние generic analytical report jobs.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, gen_random_uuid() | Primary key сущности. |
| `requested_by` | `UUID` | NOT NULL | User, инициировавший report. |
| `actor_roles` | `TEXT[]` | default `{}` | Snapshot roles для authorization/filter semantics обработчик-а. |
| `name` | `VARCHAR(160)` | NOT NULL | Название output document. |
| `type` | `VARCHAR(32)` | CHECK | `TICKET_OVERVIEW\|SLA_SUMMARY\|TICKET_BREAKDOWN\|DAILY_TICKETS`. |
| `format` | `VARCHAR(8)` | CHECK | `PDF\|XLSX\|CSV`. |
| `status` | `VARCHAR(16)` | default PENDING, CHECK | `PENDING\|PROCESSING\|COMPLETED\|FAILED\|CANCELED`. |
| `filter` | `JSONB` | default `{}` | Serialized analytics filter snapshot. |
| `file_id` | `UUID` | NULL | Logical File Service ID generated artifact. |
| `error` | `TEXT` | NULL | Последняя generation error. |
| `attempts` | `INTEGER` | default 0 | повторная попытка count. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |
| `completed_at` | `TIMESTAMPTZ` | NULL | Когда artifact готов. |

**Индексы и типовые запросы**

- `(requested_by,created_at DESC)` — user report history.
- Partial `reports_pending_idx(created_at) WHERE status=PENDING` — обработчик queue.

#### `outbox_events`

Report completion/жизненный цикл events для Kafka.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `aggregate_id` | `UUID` | NOT NULL | Report ID. |
| `event_type` | `TEXT` | NOT NULL | Тип доменного/интеграционного события. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять event contract без жёсткой табличной схемы. |
| `status` | `TEXT` | default PENDING | Текущее состояние сущности/процесса; допустимые значения ограничиваются доменной машина состояний. |
| `attempts` | `INTEGER` | default 0 | Количество попыток обработки/доставки; используется повторная попытка/backoff логикой. |
| `next_attempt_at` | `TIMESTAMPTZ` | default now() | Не раньше какого момента обработчик может повторить обработку. |
| `locked_at` | `TIMESTAMPTZ` | NULL | Время захвата записи обработчик-ом; помогает координировать конкурентных потребители/обработчики. |
| `sent_at` | `TIMESTAMPTZ` | NULL | Время успешной публикации/доставки. |
| `last_error` | `TEXT` | NULL | Последняя техническая ошибка; нужна для диагностики и повторная попытка policy. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |

**Индексы и типовые запросы**

- Partial pending index `(next_attempt_at,created_at) WHERE status IN(PENDING,FAILED)`.


### 5. Методы сервиса

| Метод | Назначение | Side effects |
| --- | --- | --- |
| `Create` | Валидирует request и ставит generic report job в очередь. | INSERT `reports(PENDING)`. |
| `Get` | Получает report с owner/privileged access check. | Read PostgreSQL. |
| `List` | User-scoped или privileged report list. | Filter by requester/status. |
| `Cancel` | Отменяет допустимый pending job. | State transition CANCELED. |
| `Retry` | Возвращает failed job в повторная попыткаable state. | State reset/attempt workflow. |
| `Download` | Проверяет COMPLETED/file_id и просит File Service presigned URL. | Report → File. |
| `ProcessNext` | обработчик: claim → Analytics → generate → File upload → complete. | SKIP LOCKED + cross-service workflow. |


### 6. Generic report generation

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


обработчик `Claim` использует `FOR UPDATE SKIP LOCKED`. Несколько replicas могут одновременно обрабатывать queue без двойного claim одной job.

### 7. Authorization snapshot

`actor_roles` сохраняются вместе с job.

Причина: обработчик выполняется позже, когда исходный HTTP request уже закончился. Чтобы dataset generation не потерял security context, job содержит snapshot authorization context.

Для высокорисковых environments можно дополнительно revalidate текущий permissions перед processing/download, потому что роли могли быть отозваны после Create.

### 8. File separation

Generator возвращает `Artifact`:
- name;
- content type;
- bytes.

После этого File adapter загружает artifact через File Service/S3 flow. Report DB не хранит blob.

Это сохраняет:
- маленькую OLTP database;
- unified authorization/download;
- object-storage жизненный цикл.

### 9. Completion report snapshot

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
- Итоговый расчёт PDF воспроизводим;
- последующее изменение Profile/Brigade name не перепишет исторический акт;
- Report не должен синхронно собирать mutable domain data спустя время.

Это сильный design choice для документов юридического/операционного характера.

### 10. Kafka

Input:
```text
tickets.events.v1
```

Output:
```text
reports.events.v1
```

Ticket consumes reports events для completion workflow.

Generic report job и Ticket completion report — связанные, но разные use cases; event type должен позволять потребитель-у различать их.

### 11. Job state

```text
PENDING -> PROCESSING -> COMPLETED
                    \-> FAILED

PENDING -> CANCELED
FAILED  -> retry -> PENDING/PROCESSING
```

`error` хранит diagnostic reason, но API не должен раскрывать sensitive internal stack/SQL details end user-у.

### 12. Сценарии отказов

**Analytics unavailable**  
Job → FAILED/повторная попытка; core platform продолжает работать.

**Generation error**  
No File upload; сохраняется error.

**File upload failed**  
Report не становится COMPLETED; повторная попытка должен избегать orphan duplicate objects либо использовать deterministic/idempotent upload semantics.

**обработчик dies after claim**  
Claim репозиторий данных должен возвращать stale PROCESSING rows в повторная попытка policy/recovery state.

**Kafka down after completion**  
Report state commits, outbox delivers completion event later.


## Asset Service

### Структура исходного кода

Основные файлы, определяющие фактическую реализацию этого доменный контекст:

```text
Asset_Service/
├── models/                 domain structures, enums, input/result DTO
├── src/core/service/       business/application logic
├── src/core/repository/    persistence queries and transactional operations
├── src/core/handler/       gRPC transport mapping (если выделен отдельной папкой)
├── src/cmd/server/         bootstrap, dependencies, workers/consumers
└── scheme/                 SQL/ClickHouse migrations
```

При расхождении старого README с реализацией приоритет имеют `models`, `src/core/service`, фактическое подключение зависимостей при запуске в `src/cmd/server` и `scheme`.

### 1. Назначение и зона ответственности

Asset Service — реестр физических объектов городской инфраструктуры + эксплуатационная история + explainable модель риска отказа.

Он объединяет четыре связанные подмодели:
1. **реестр** — что за объект и где он находится.
2. **эксплуатационная история** — инциденты/ремонты/осмотры.
3. **обслуживание** — планы профилактического обслуживания.
4. **Risk** — объяснимый прогноз на 90 дней.

Ticket может ссылаться на Asset через `asset_id`, но жизненный цикл Ticket и Asset остаются независимыми доменные контексты.

### 2. Asset statuses

Модель в Go:

```text
PLANNED
ACTIVE
DAMAGED
UNDER_REPAIR
NEEDS_REPLACEMENT
DECOMMISSIONED
```

Risk:

```text
LOW
MEDIUM
HIGH
CRITICAL
```

### 3. Модель данных

```entity-relationship-diagram
notation crows-feet
typeface clean
assets [icon: building-2, color: blue] {
  id uuid pk
  external_id text unique
  department_id uuid
  type text
  name text
  address text
  district text
  municipality text
  geometry geometry
  status text
  installation_year int
  service_life_years int
  criticality float
  risk_score float
  risk_level text
}
asset_status_history [icon: history, color: gray] {
  id uuid pk
  asset_id uuid fk
  old_status text
  new_status text
  reason text
  changed_by uuid
}
asset_incidents [icon: alert-triangle, color: red] {
  id uuid pk
  asset_id uuid fk
  ticket_id uuid
  failure_type text
  priority text
  repeated bool
  occurred_at timestamptz
}
asset_repairs [icon: wrench, color: orange] {
  id uuid pk
  asset_id uuid fk
  incident_id uuid
  ticket_id uuid
  brigade_id uuid
  duration_minutes int
  completed_at timestamptz
}
asset_inspections [icon: clipboard-check, color: green] {
  id uuid pk
  asset_id uuid fk
  inspector_user_id uuid
  condition_score float
  defect_found bool
  inspected_at timestamptz
}
maintenance_plans [icon: calendar, color: purple] {
  id uuid pk
  asset_id uuid fk
  kind text
  interval_days int
  next_due_at timestamptz
  active bool
}
failure_predictions [icon: activity, color: red] {
  id uuid pk
  asset_id uuid fk
  risk_score float
  risk_level text
  failure_probability_90d float
  factors jsonb
  recommended_action text
}
assets.id < asset_status_history.asset_id
assets.id < asset_incidents.asset_id
assets.id < asset_repairs.asset_id
assets.id < asset_inspections.asset_id
assets.id < maintenance_plans.asset_id
assets.id < failure_predictions.asset_id
```


#### `assets`

основной реестр городской инфраструктуры.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK, gen_random_uuid() | Internal asset ID. |
| `external_id` | `TEXT` | NULL, UNIQUE | ID из внешнего реестра/legacy system. |
| `department_id` | `UUID` | NOT NULL | Logical owner Department. |
| `type` | `TEXT` | NOT NULL | Тип объекта: инфраструктурная category. |
| `name` | `TEXT` | NOT NULL | Название/label. |
| `address` | `TEXT` | default `''` | Postal/human address. |
| `district` | `TEXT` | default `''` | District dimension для поиска/analytics. |
| `municipality` | `TEXT` | default `''` | Municipality dimension. |
| `geometry` | `geometry(Geometry,4326)` | NOT NULL | PostGIS geometry; может быть point/line/polygon в зависимости asset type. |
| `status` | `TEXT` | default ACTIVE | Operational жизненный цикл. |
| `model` | `TEXT` | default `''` | Модель оборудования. |
| `serial_number` | `TEXT` | default `''` | Серийный номер. |
| `installation_year` | `INT` | NULL | Используется модель риска age/service-life ratio. |
| `service_life_years` | `INT` | NULL | Нормативный срок службы. |
| `warranty_until` | `TIMESTAMPTZ` | NULL | Гарантийная дата. |
| `owner` | `TEXT` | default `''` | Юридический/операционный owner. |
| `service_organization` | `TEXT` | default `''` | Обслуживающая организация. |
| `contractor` | `TEXT` | default `''` | Текущий подрядчик. |
| `inspection_interval_days` | `INT` | default 365 | Норматив осмотр cadence. |
| `response_norm_minutes` | `INT` | default 60 | Норматив реакции. |
| `repair_norm_minutes` | `INT` | default 1440 | Норматив ремонта. |
| `criticality` | `DOUBLE PRECISION` | default 0.5 | 0..1 application-level validation; вес риска. |
| `risk_score` | `DOUBLE PRECISION` | default 0 | Последний calculated score 0..100. |
| `risk_level` | `TEXT` | default LOW | `LOW\|MEDIUM\|HIGH\|CRITICAL` по service model. |
| `last_repair_at` | `TIMESTAMPTZ` | NULL | Последний завершённый ремонт. |
| `next_inspection_at` | `TIMESTAMPTZ` | NULL | Следующая planned осмотр. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |
| `updated_at` | `TIMESTAMPTZ` | default now() | Время последнего изменения записи. |

**Индексы и типовые запросы**

- GiST(`geometry`) — spatial nearby/intersection queries.
- `(department_id,type,status,risk_level)` — operational filters.

#### `asset_status_history`

История жизненный цикл status.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `asset_id` | `UUID` | FK → assets | Идентификатор связанной сущности. |
| `old_status` | `TEXT` | NULL |  |
| `new_status` | `TEXT` | NOT NULL |  |
| `reason` | `TEXT` | NOT NULL |  |
| `changed_by` | `UUID` | NOT NULL |  |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |

#### `asset_incidents`

Факты отказов/инцидентов.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `asset_id` | `UUID` | FK → assets | Идентификатор связанной сущности. |
| `ticket_id` | `UUID` | NULL | Optional link на Ticket. |
| `failure_type` | `TEXT` | NOT NULL | Классификация отказа. |
| `description` | `TEXT` | NOT NULL |  |
| `source` | `TEXT` | NOT NULL | Откуда получен инцидент. |
| `priority` | `TEXT` | NOT NULL |  |
| `repeated` | `BOOL` | default false | Признак повторного отказ, влияет на risk. |
| `occurred_at` | `TIMESTAMPTZ` | NOT NULL | Timestamp доменного события/изменения состояния. |

#### `asset_repairs`

История завершённых ремонтов.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `asset_id` | `UUID` | FK → assets | Идентификатор связанной сущности. |
| `incident_id` | `UUID` | NULL | Logical/local инцидент link; migration не объявляет FK. |
| `ticket_id` | `UUID` | NULL | Логическая ссылка на Ticket Service либо локальный FK внутри Ticket domain. |
| `brigade_id` | `UUID` | NULL | Логическая ссылка на Brigade Service либо локальный FK, если таблица принадлежит Brigade Service. |
| `description` | `TEXT` | NOT NULL |  |
| `replaced_components` | `TEXT` | NOT NULL | Что заменено. |
| `duration_minutes` | `INT` | NOT NULL | Фактическая длительность. |
| `completed_at` | `TIMESTAMPTZ` | NOT NULL | Timestamp доменного события/изменения состояния. |

#### `asset_inspections`

Результаты осмотров.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `asset_id` | `UUID` | FK → assets | Идентификатор связанной сущности. |
| `inspector_user_id` | `UUID` | NOT NULL | Идентификатор связанной сущности. |
| `kind` | `TEXT` | NOT NULL |  |
| `result` | `TEXT` | NOT NULL |  |
| `defect_found` | `BOOL` | NOT NULL | Булевый флаг состояния/поведения. |
| `condition_score` | `DOUBLE PRECISION` | NOT NULL; app validates 0..1 | Последняя condition component модель риска. |
| `recommendation` | `TEXT` | NOT NULL |  |
| `inspected_at` | `TIMESTAMPTZ` | NOT NULL | Timestamp доменного события/изменения состояния. |

#### `maintenance_plans`

Recurring профилактическое обслуживание plans.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `asset_id` | `UUID` | FK → assets | Идентификатор связанной сущности. |
| `kind` | `TEXT` | NOT NULL |  |
| `interval_days` | `INT` | NOT NULL; service requires >0 |  |
| `next_due_at` | `TIMESTAMPTZ` | NOT NULL | Timestamp доменного события/изменения состояния. |
| `active` | `BOOL` | default true | Булевый флаг состояния/поведения. |
| `last_completed_at` | `TIMESTAMPTZ` | NULL | Timestamp доменного события/изменения состояния. |

**Индексы и типовые запросы**

- UNIQUE `(asset_id,kind)` — один plan данного типа на asset.

#### `failure_predictions`

История/records объяснимого расчёт риска.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `asset_id` | `UUID` | FK → assets | Идентификатор связанной сущности. |
| `risk_score` | `DOUBLE PRECISION` | NOT NULL | 0..100 calculated score. |
| `risk_level` | `TEXT` | NOT NULL |  |
| `failure_probability_90d` | `DOUBLE PRECISION` | NOT NULL | Derived probability for 90-day horizon. |
| `factors` | `JSONB` | NOT NULL | Human-readable факторы/feature explanations. |
| `recommended_action` | `TEXT` | NOT NULL | Operational recommendation. |
| `calculated_at` | `TIMESTAMPTZ` | default now() | Timestamp доменного события/изменения состояния. |

#### `outbox_events`

Asset доменное событие outbox.

| Поле | Тип | Ограничения / default | Зачем нужно |
| --- | --- | --- | --- |
| `id` | `UUID` | PK | Primary key сущности. |
| `aggregate_id` | `UUID` | NOT NULL | Идентификатор связанной сущности. |
| `event_type` | `TEXT` | NOT NULL | Тип доменного/интеграционного события. |
| `payload` | `JSONB` | NOT NULL | Сериализованное тело события; JSONB позволяет сохранять event contract без жёсткой табличной схемы. |
| `status` | `TEXT` | default PENDING | Текущее состояние сущности/процесса; допустимые значения ограничиваются доменной машина состояний. |
| `attempts` | `INT` | default 0 | Количество попыток обработки/доставки; используется повторная попытка/backoff логикой. |
| `next_attempt_at` | `TIMESTAMPTZ` | default now() | Не раньше какого момента обработчик может повторить обработку. |
| `locked_at` | `TIMESTAMPTZ` | NULL | Время захвата записи обработчик-ом; помогает координировать конкурентных потребители/обработчики. |
| `sent_at` | `TIMESTAMPTZ` | NULL | Время успешной публикации/доставки. |
| `last_error` | `TEXT` | NULL | Последняя техническая ошибка; нужна для диагностики и повторная попытка policy. |
| `created_at` | `TIMESTAMPTZ` | default now() | Время создания записи; используется для аудита, сортировки и срок хранения/типовые запросы. |


### 4. Методы сервиса

| Метод | Назначение |
| --- | --- |
| `Create` | Создаёт asset с geometry/владение/Критичность объекта. |
| `Get` / `List` | Read и filtered реестр. |
| `Update` | Patch name/address/geometry/contractor/Критичность объекта. |
| `ChangeStatus` | жизненный цикл transition + history. |
| `Nearby` | PostGIS nearby query. |
| `Incident` | Пишет инцидент и пересчитывает risk. |
| `Repair` | Пишет ремонт и пересчитывает risk. |
| `Inspection` | Пишет осмотр и пересчитывает risk. |
| `CreatePlan` | Создаёт профилактическое обслуживание plan. |
| `Due` | Список due plans. |
| `Prediction` | текущий прогноз; при отсутствии рассчитывает. |
| `Recalculate` | массовый пересчёт риска по department/all assets. |


### 5. Географическая модель

`assets.geometry` использует generic PostGIS `geometry(Geometry,4326)`, а не только Point.

Это позволяет хранить:
- точечные объекты: люк, опора, шкаф;
- линии: трубопровод/кабель;
- polygons: площадка/сооружение.

GiST index поддерживает nearby/spatial filtering.

### 6. Процесс пересчёта риска

```sequence-diagram
typeface clean
autoNumber on
Operator [icon: user] > Gateway [icon: gateway]: Record incident/repair/inspection
Gateway > Asset [icon: building-2]: domain command
Asset > PostgreSQL [icon: postgresql]: persist operational fact
Asset > PostgreSQL: query RiskFacts(last 90d, age, inspection, condition)
Asset > Asset: calculate explainable score
Asset > PostgreSQL: save failure_prediction + asset risk snapshot
Asset > PostgreSQL: append outbox event
Asset > Gateway: domain record + prediction
Asset --> Kafka [icon: kafka]: assets.events.v1
```


Risk пересчитывается после:
- инцидент;
- ремонт;
- осмотр;
- explicit bulk recalculate.

То есть прогноз является материализованное вычисляемое состояние, а не статическое поле, введённым оператор-ом.

### 7. Формула расчёта риска в текущем коде

текущий `calculate` logic формирует score из нескольких explainable components.

#### Критичность объекта

```text
criticality * 20
```

При `criticality=1` объект получает 20 баллов риска только за высокую критичность для городской инфраструктуры.

#### Возраст относительно нормативного срока службы

Если заданы installation year + нормативный срок службы:

```text
age_ratio = age / service_life_years
contribution = min(25, age_ratio * 25)
```

Если объект выработал не менее 80% нормативного срока службы, в объяснение прогноза добавляется причина:

```text
"service life is nearly exhausted"
```

#### Инциденты за последние 90 дней

```text
min(25, incidents90 * 7 + repeat90 * 5)
```

Повторные отказы дополнительно повышают балл и отдельно указываются среди причин высокого риска.

#### Просроченный осмотр

```text
min(15, days_inspection_overdue / 10)
```

#### Последняя оценка технического состояния

Если есть оценка технического состояния:

```text
(1 - condition) * 15
```

Если `condition_score < 0.5`, в объяснение добавляется неудовлетворительное техническое состояние.

#### Итоговый расчёт

```text
score = min(100, round(score, 1 decimal))
```

уровень риска:
- `<35` LOW;
- `35..59.9` MEDIUM;
- `60..74.9` HIGH;
- `>=75` CRITICAL.

Probability:

```text
P(90d) = 1 - exp(-score/55)
```

Результат переводится в проценты и округляется.

Это **объяснимая эвристическая модель**, а не машинное обучение. Диспетчер или инженер может увидеть, какие именно эксплуатационные факторы привели объект к высокому уровню риска.

### 8. Рекомендуемые действия

Code возвращает action:
- LOW: normal scheduled обслуживание;
- MEDIUM: shorten осмотр interval;
- HIGH: priority осмотр and preventive ремонт;
- CRITICAL: immediate осмотр and replacement planning.

Таким образом прогноз используется для выбора конкретного эксплуатационного действия, а не остаётся только числовым показателем.

### 9. Событийное взаимодействие

Asset публикует:

```text
assets.events.v1
```

через outbox после эксплуатационных events.

Analytics consumes asset доменные события и строит summary/breakdowns.

### 10. Владение данными

логические ссылки:
- `department_id` → Department;
- `ticket_id` → Ticket;
- `brigade_id` → Brigade;
- `inspector_user_id/changed_by` → Auth/Profile identity.

Они не являются cross-service DB foreign keys.

### 11. Логика планов обслуживания

`UNIQUE(asset_id,kind)` предотвращает duplicate recurring plan одного типа.

`next_due_at` позволяет indexed scheduler/query (в текущей migration отдельный index не виден; при большой таблице он станет полезен).

### 12. Возможности усиления ограничений схемы БД

Часть invariants в текущий Asset migration проверяется только Go code:
- `criticality 0..1`;
- `condition_score 0..1`;
- allowed `status/risk_level`;
- positive intervals/durations.

Для defense-in-depth production schema можно добавить CHECK constraints, чтобы direct SQL/bug не записал невозможное состояние.

### 13. Сценарии отказов

- расчёт риска fails после инцидент хранение данных: operation сейчас возвращает error после факта; нужна ясная transaction/повторная попытка policy, чтобы инцидент не «исчезал».
- Kafka down: outbox повторные попытки.
- Invalid PostGIS geometry: service/репозиторий данных должен validate before insert/update.
- External ID collision: unique constraint protects реестр.
- Bulk Recalculate может быть долгим для большого реестр; в будущем лучше background batch job.


# Платформа данных


## PostgreSQL Platform и PgBouncer

### PostgreSQL Platform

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

### Database владение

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

Каждый service сохраняет logical владение своей database.

Production standalone base Postgres StatefulSets патчатся в:

```text
replicas: 0
```

чтобы не конкурировать с HA platform.

### текущий Patroni resource baseline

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

PVC срок хранения:

```text
whenDeleted: Retain
whenScaled: Retain
```

---

### PgBouncer

Database clients проходят через PgBouncer.

Logical endpoints:

```text
pgbouncer-platform-primary
pgbouncer-platform-replicas

pgbouncer-ticket-primary
pgbouncer-ticket-replicas
```

Назначение:
- connection pooling;
- control of DB connection fan-out;
- write/read routing.

Primary endpoint используется для writes.

Replica endpoint используется сервисами с separate read pool.

---


---


## Распределённая БД Ticket Service на Citus

### Ticket Database — Citus

Ticket вынесен в distributed PostgreSQL topology.

Coordinator:

```text
Citus group 0
Patroni replicas: 3
```

обработчик Group 1:

```text
Citus group 1
Patroni replicas: 2
```

обработчик Group 2:

```text
Citus group 2
Patroni replicas: 2
```

Поток:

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

Coordinator/обработчик pods используют Patroni API и postgres-exporter.

---


---


## Redis

### Архитектура Redis

Redis используется для разных operational concerns.

### Gateway Redis

```text
API Gateway -> Redis
```

Назначение:

```text
rate limiting
```

### Notification Redis

```text
Notification -> Redis
```

Назначение:

```text
live Pub/Sub fan-out
```

PostgreSQL остаётся надёжно сохраняемое notification source.

### Location Redis HA

Topology:

```text
1 master
2 replicas
3 Sentinel
```

Назначение:
- latest positions;
- GEO index;
- sequence state;
- signal status;
- live оперативное состояние;
- Redis Stream for lost-signal delivery.

---


---


## MinIO и объектное хранилище

### MinIO

MinIO — S3-compatible object storage.

потребители:

```text
File Service
pgBackRest
```

Сценарии использования:
- attachments;
- user files;
- generated reports;
- PostgreSQL backups.

Production storage baseline:

```text
100Gi
```

текущий репозиторий данных topology не подтверждает distributed MinIO HA.

Поэтому MinIO — отдельная production availability concern.

---


---


## Резервное копирование и восстановление

### Резервное копирование и восстановление PostgreSQL

PostgreSQL HA image использует:

```text
pgBackRest
```

репозиторий данных:

```text
S3 / MinIO
```

Bucket:

```text
postgres-backups
```

Возможности:
- zstd compression;
- async WAL archive;
- срок хранения configuration.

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


---


# Наблюдаемость


## Стек наблюдаемости

### Observability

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

### Jaeger

Traces отправляются в Jaeger через OTLP.

Collector включает sending queue и повторная попытка-on-отказ.

### Prometheus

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

### Grafana

Provisioned datasources:
- Prometheus;
- Jaeger.

Поддерживаются exemplar links metrics -> traces.

### Kiali

Kiali конфигурация существует в:

```text
k8s/mesh/kiali-values.yaml
k8s/mesh/kiali-values-prod.yaml
```

Но Kiali не входит непосредственно в prod Kustomization aggregate и устанавливается отдельно как platform component.

---


---


## Централизованные логи / ELK

### Централизованные логи

репозиторий данных содержит manifests для:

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

### текущий prod status

`k8s/base/logging` существует, но `k8s/overlays/prod/kustomization.yaml` его сейчас не включает.

Следовательно ELK — **implemented репозиторий данных component, but separate/not part of текущий prod aggregate**.

---


---


## Ограничения production-наблюдаемости

### Ограничения наблюдаемости в production

текущий base observability README предупреждает, что telemetry storage ещё не production-retained.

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


---


# Эксплуатация


## CI/CD

### CI/CD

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

реестр:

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
- среда выполнения-secrets;
- jwt-private-key;
- jwt-public-key.

GitHub Environments предоставляют:
- `KUBECONFIG_B64`;
- `RUNTIME_ENV_B64`;
- `JWT_PRIVATE_KEY_B64`;
- `JWT_PUBLIC_KEY_B64`.

текущий promotion model rebuilds images для production commit.

Следующий maturity step:

```text
build once
verify digest
promote exact same digest
```

---


---


## Согласованность данных и обработка отказов

### Модель согласованности данных

Система использует несколько Модель согласованности данныхs.

### Local строгая согласованность

Внутри одного service:

```text
domain state + history + outbox
```

пишутся одной DB transaction.

### Cross-service согласованность в конечном счёте

```text
Kafka event
 -> consumer
 -> local projection
```

### Location hot-state model

```text
Redis latest state
 -> async history buffer
 -> PostgreSQL/PostGIS
```

Latest оперативное состояние в Redis приоритетен для dispatch/routing.

### Analytics

```text
Kafka
 -> ClickHouse read model
```

Analytics не является transactional Источник истины.

---

### Обработка отказов

### API Gateway
- request timeout;
- 503/504 normalization;
- bounded transient повторные попытки;
- отсутствие unsafe повторные попытки arbitrary writes.

### Kafka
Транзакционный Outbox защищает DB commit -> broker publication.

потребители должны быть idempotent по event/message ID.

### Location
- duplicate event не применяется повторно;
- out-of-order sequence отклоняется;
- Redis Stream сохраняет lost-signal event до Kafka acknowledgement.

### Dispatch
Compensation:
- release brigade;
- cancel route;
- mark failed operation.

### SLA / Report
`FOR UPDATE SKIP LOCKED` обеспечивает multi-обработчик coordination.

---


---


## Усиление production-конфигурации

### Рекомендуемое усиление production-конфигурации

1. Отдельный Kubernetes ServiceAccount для каждого service.
2. Istio AuthorizationPolicy enforcement по SPIFFE identities.
3. HPA/PDB/topology spread для critical backend Deployments.
4. Production persistent observability storage.
5. Отдельный prod observability overlay.
6. Включить Централизованные логи stack в prod или вынести logs во внешний backend.
7. Distributed MinIO или external S3.
8. ClickHouse Keeper + replicated topology при подтверждённой нагрузке.
9. Регулярные restore drills Platform/PostgreSQL/Citus.
10. Promotion-by-digest вместо rebuild production artifacts.
11. Явная production ingress host/certificate configuration.
12. SLO и alert rules для user workflows.
13. автоматическое переключение при отказе/chaos tests:
   - Patroni leader loss;
   - Kafka broker loss;
   - Redis master автоматическое переключение при отказе;
   - PgBouncer restart;
   - Valhalla unavailable;
   - MinIO unavailable;
   - OTel Collector unavailable.

---


---


## Рекомендуемые SLO

### Рекомендуемые области SLO

### API Gateway
- availability;
- p95/p99 latency;
- 5xx rate;
- gRPC upstream error rate.

### Dispatch
- Preview latency;
- reservation success;
- AutoDispatch success;
- compensation count.

### Location
- telemetry ingestion success;
- freshness ratio;
- stale/offline brigade ratio;
- lost-signal detection delay.

### Kafka
- потребитель lag;
- under-replicated partitions;
- ISR;
- outbox backlog;
- DLQ rate.

### PostgreSQL
- leader availability;
- replication lag;
- PgBouncer saturation;
- slow queries;
- backup age.

### Notification
- delivery success;
- повторная попытка backlog;
- DEAD delivery count;
- active WebSocket sessions.

---


---


## Правила сопровождения документации

Эта страница задаёт правило обновления архитектурной документации и помогает не допускать повторного
расхождения между диаграммами, README и фактическим фактическое подключение зависимостей при запуске.

### Правило сопровождения документации

При изменении системы documentation update order:

```text
1. Code/bootstrap dependencies
2. Kafka producer/consumer wiring
3. Kubernetes manifests
4. Architecture diagrams
5. Eraser documentation
```

Если README противоречит среда выполнения code или текущий manifests, Источник истины:

```text
текущий code + текущий deployment manifests
```

Расхождение фиксируется как Architecture Debt / ADR.

---


---


# Справочник


## HTTP API

### API Gateway HTTP Surface

Все группы кроме public Auth, JWKS и health защищены JWT middleware.

### Health

```text
GET /health
GET /livez
GET /readyz
```

### Public Auth

```text
POST /auth/register
POST /auth/login
POST /auth/refresh
POST /auth/verify-email
POST /auth/request-password-reset
POST /auth/reset-password
GET  /.well-known/jwks.json
```

### Private Auth

```text
POST /auth/logout
POST /auth/logout-all
GET  /auth/me
POST /auth/change-password
POST /auth/send-verification-email
```

### Tickets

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

### Ticket Categories

```text
POST /ticket-categories/create
POST /ticket-categories/get
POST /ticket-categories/list
POST /ticket-categories/update
POST /ticket-categories/delete
```

### Departments

```text
POST /departments/create
POST /departments/get
POST /departments/list
POST /departments/update
POST /departments/delete
```

### Brigades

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

### Brigade Members

```text
POST /brigade-members/add
POST /brigade-members/remove
POST /brigade-members/change-role
POST /brigade-members/set-availability
POST /brigade-members/list
POST /brigade-members/history
POST /brigade-members/status-history
```

### Skills / Brigade Skills

```text
POST /skills/create
POST /skills/update
POST /skills/deactivate
POST /skills/list

POST /brigade-skills/add
POST /brigade-skills/remove
POST /brigade-skills/list
```

### Brigade Schedule / Zones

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

### User Profiles

```text
POST /user-profiles/create
POST /user-profiles/get
POST /user-profiles/get-by-user
GET  /user-profiles/me
POST /user-profiles/list
POST /user-profiles/update
```

### Work Profiles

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

### Profile checks / certifications / skills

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

### Location / Geo Zones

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

### Routing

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

### Dispatch

```text
POST /dispatch/preview
POST /dispatch/reserve
POST /dispatch/confirm
POST /dispatch/auto
POST /dispatch/get
POST /dispatch/list
POST /dispatch/cancel
```

### Files

```text
POST /files/uploads/create
POST /files/uploads/confirm
POST /files/link
POST /files/download-url
POST /files/list
POST /files/delete
```

### SLA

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

### Notifications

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

### Audit

```text
POST /audit/get
POST /audit/list
```

### Analytics

```text
POST /analytics/tickets/overview
POST /analytics/sla/summary
POST /analytics/tickets/breakdown
POST /analytics/tickets/daily
POST /analytics/assets/summary
```

### Reports

```text
POST /reports/create
POST /reports/completion/create
POST /reports/get
POST /reports/list
POST /reports/cancel
POST /reports/retry
POST /reports/download-url
```

### Assets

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


---


## Порты

### Port Map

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


---


## Владение данными

### Principle

A service can own:
- its tables;
- its state transitions;
- its validation rules;
- its outbox/inbox/projections.

A service must not enforce a database FK to a table owned by another service/database.

### Important логические ссылки

| Stored by | Field | Owned by |
|---|---|---|
| Profile | `user_id` | Auth |
| Profile | `department_id` | Department |
| Profile | `skill_id` | Brigade skill catalogue |
| Profile | `certificate_file_id/avatar_file_id` | File |
| Brigade | `department_id` | Department |
| Brigade | `user_id/profile_id/work_profile_id` | Auth/Profile |
| Brigade | projected `ticket_id/route_id` | Ticket/Routing |
| Ticket | `user_id` | Auth |
| Ticket | `brigade_id` | Brigade |
| Ticket | `asset_id` | Asset |
| Location | `brigade_id` | Brigade |
| Dispatch | ticket/brigade/route IDs | Ticket/Brigade/Routing |
| Routing | `ticket_id/brigade_id` | Ticket/Brigade |
| File | `resource_type/resource_id` | polymorphic external domain resource |
| SLA | ticket/department/category IDs | Ticket/Department/Ticket category |
| Asset | ticket/brigade/department/user IDs | respective services |

### Why

This avoids:
- distributed FK availability coupling;
- cross-service migration ordering;
- impossible independent restore;
- hidden writes to another доменный контекст;
- Citus/Patroni topology leaking into unСвязанные разделы services.

Correct integrity mechanisms are:
- synchronous domain validation for write-critical references;
- asynchronous local projection for read-heavy paths;
- reconciliation jobs where согласованность в конечном счёте is acceptable.


## Сводная схема БД

> Быстрый индекс владение таблиц. Полное описание каждого поля находится на странице соответствующего сервиса.

| Service | Storage | Tables / structures |
|---|---|---|
| [Auth](../services/auth.md) | PostgreSQL | `users`, `sessions`, `refresh_tokens`, `signing_keys`, `roles`, `user_roles`, `one_time_tokens`, `outbox_events`, `idempotency_keys` |
| [Profile](../services/profile.md) | PostgreSQL | `user_profiles`, `work_profiles`, `work_profile_status_history`, `certification_types`, `certification_type_skills`, `work_profile_certifications`, `work_profile_skill_grants`, `processed_events`, `outbox_events`, `idempotency_keys` |
| [Department](../services/department.md) | PostgreSQL | `departments`, `outbox_events`, `idempotency_keys` |
| [Brigade](../services/brigade.md) | PostgreSQL/PostGIS | `brigades`, `brigade_members`, `brigade_member_history`, `brigade_member_status_history`, `skills`, `brigade_skills`, `brigade_schedule`, `brigade_status_history`, `brigade_zones`, `inbox_events`, `brigade_member_skills`, `routing_inbox_events`, `brigade_route_projection`, `ticket_inbox_events`, outbox/idempotency |
| [Ticket](../services/ticket.md) | PostgreSQL/Citus | `ticket_categories`, `tickets`, `ticket_status_history`, `ticket_reports`, `ticket_report_files`, `completion_report_inbox`, `routing_inbox_events`, `outbox_events`, `idempotency_keys` |
| [Location](../services/location.md) | Redis + PostgreSQL/PostGIS | `position_history` partitions, `geo_zones`; Redis текущий-state keys/Stream |
| [Routing](../services/routing.md) | PostgreSQL | `routes`, `outbox_events`, `ticket_inbox_events` |
| [Dispatch](../services/dispatch.md) | PostgreSQL | `dispatch_operations` |
| [File](../services/file.md) | PostgreSQL + MinIO | `files`; binary objects in S3-compatible storage |
| [SLA](../services/sla.md) | PostgreSQL | `sla_rules`, `ticket_slas`, `sla_history`, `ticket_event_inbox`, `outbox_events` |
| [Notification](../services/notification.md) | PostgreSQL + Redis | `notification_preferences`, `devices`, `notification_templates`, `notifications`, `deliveries`, `event_inbox`, `ticket_recipients` |
| [Audit](../services/audit.md) | PostgreSQL | immutable `audit_entries` |
| [Analytics](../services/analytics.md) | ClickHouse | `analytics.domain_events` |
| [Report](../services/report.md) | PostgreSQL | `reports`, `outbox_events` |
| [Asset](../services/asset.md) | PostgreSQL/PostGIS | `assets`, `asset_status_history`, `asset_incidents`, `asset_repairs`, `asset_inspections`, `maintenance_plans`, `failure_predictions`, `outbox_events` |

### владение rule

Cross-service IDs are логические ссылки. Foreign keys are used inside one доменный контекст/database, but not across service-owned databases.

Examples:

```text
Profile.work_profiles.department_id
    -> logical Department ID

Ticket.tickets.brigade_id
    -> logical Brigade ID

File.files.resource_id
    -> polymorphic logical resource ID
```

This preserves independent schema migration, restore, автоматическое переключение при отказе and service владение.


## Каталог событий

### Active производитель событий topics

| производитель событий | Topic | Delivery pattern | Main потребители |
|---|---|---|---|
| Auth | `auth.events.v1` | PostgreSQL Транзакционный Outbox | configured audit/analytics/notification потребители as applicable |
| Profile | `profiles.events.v1` | Транзакционный Outbox | Brigade projection |
| Department | `departments.events.v1` | Транзакционный Outbox | Notification/Audit/Analytics as configured |
| Brigade | `brigades.events.v1` | Транзакционный Outbox | Notification/Audit/Analytics |
| Ticket | `tickets.events.v1` | Транзакционный Outbox | Brigade, Routing, SLA, Report, Notification, Analytics, Audit |
| Location | `locations.events.v1` | Redis Stream relay | Notification/Audit/Analytics as configured |
| Routing | `routing.events.v1` | Транзакционный Outbox | Brigade, Ticket, Notification, Audit/Analytics |
| SLA | `sla.events.v1` | Транзакционный Outbox | Notification, Analytics, Audit |
| Report | `reports.events.v1` | Транзакционный Outbox | Ticket, Notification/Audit/Analytics |
| Asset | `assets.events.v1` | Транзакционный Outbox | Analytics/Audit and configured потребители |

### Topics present in integration configuration but without confirmed текущий производитель событий wiring

- `dispatch.events.v1`
- `files.events.v1`

Do not document these as guaranteed active производители событий until their service инициализация при запуске contains производитель событий/outbox wiring.

### потребитель-side dedup structures

- Brigade: `inbox_events`, `routing_inbox_events`, `ticket_inbox_events`
- Ticket: `routing_inbox_events`, `completion_report_inbox`
- Routing: `ticket_inbox_events`
- SLA: `ticket_event_inbox`
- Notification: `event_inbox`
- Audit: `UNIQUE(topic,event_id)`
- Analytics: `ReplacingMergeTree(version)` keyed by `(topic,event_id)`

### повторная попытка / DLQ

репозиторий данных topic initialization creates `.retry` and `.dlq` variants for:
- `profiles.events.v1`
- `tickets.events.v1`
- `routing.events.v1`

See [Архитектура Kafka](../architecture/kafka-event-architecture.md).


## Индекс методов сервисов

> High-level method catalogue. Detailed preconditions, side effects and diagrams are on each service page.

| Service | Main application/Методы сервиса |
|---|---|
| [Auth](../services/auth.md) | Register, Login, Refresh, Logout, LogoutAll, GetUserAuthInfo, GetJWKS, ChangePassword, SendVerification, VerifyEmail, RequestPasswordReset, ResetPassword |
| [Profile](../services/profile.md) | UserProfile CRUD; WorkProfile жизненный цикл; ResolveWorkingDepartment; CheckProfileCanJoinBrigade; certification жизненный цикл; effective skill grants/checks |
| [Department](../services/department.md) | Create, Get, List, Update, Delete/Archive Department |
| [Brigade](../services/brigade.md) | Brigade жизненный цикл, members, member availability, skills, schedule, zones, GetAvailableBrigades, CheckBrigadeCanHandleTicket |
| [Ticket](../services/ticket.md) | Ticket CRUD/жизненный цикл, AssignBrigade, category CRUD, work reports |
| [Location](../services/location.md) | RecordPosition, GetтекущийLocation(s), ListPositionHistory, FindNearbyBrigades, DetectLostSignals, GeoZone CRUD/check |
| [Routing](../services/routing.md) | BuildRoute, BuildMatrix, RankCandidates, Create/Get/Recalculate/SetStatus/List Routes |
| [Dispatch](../services/dispatch.md) | Preview, Reserve, Confirm, AutoDispatch, Get, List, Cancel |
| [File](../services/file.md) | CreateUpload, Confirm, Link, Download, Delete, List |
| [SLA](../services/sla.md) | Rule CRUD/list, Get/List TicketSLA, history, Consume, CheckDeadlines |
| [Notification](../services/notification.md) | Consume, inbox read APIs, preferences, devices, templates, deliveries |
| [Audit](../services/audit.md) | Consume, Get, List |
| [Analytics](../services/analytics.md) | Consume, Overview, SLA, Breakdown, Daily, AssetSummary |
| [Report](../services/report.md) | Create, Get, List, Cancel, повторная попытка, Download, ProcessNext |
| [Asset](../services/asset.md) | Create/Get/Update/List, ChangeStatus, Nearby, инцидент, ремонт, осмотр, CreatePlan, Due, прогноз, Recalculate |


## Карта исходников

### репозиторий данных Source Map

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


---

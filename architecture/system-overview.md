# System Overview

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

## Executive Summary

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

## High-Level Runtime Flow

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

## Service Catalogue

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

## Final Architecture Principle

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


---

## Related documentation

- [Ingress & API Gateway](ingress-api-gateway.md)
- [Service Communication](service-communication.md)
- [Kubernetes Production Architecture](kubernetes-production.md)
- [Services Index](../services/README.md)

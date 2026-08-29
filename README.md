# Automatic System — Architecture Documentation

Полная архитектурная документация платформы **Automatic System**, подготовленная для **GitHub + Eraser Git Sync**.

**Source of truth:** branch `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`.

## Documentation map

### Architecture

- [System Overview](architecture/system-overview.md)
- [Ingress & API Gateway](architecture/ingress-api-gateway.md)
- [Service Communication](architecture/service-communication.md)
- [Kafka & Event-Driven Architecture](architecture/kafka-event-architecture.md)
- [Kubernetes Production Architecture](architecture/kubernetes-production.md)
- [Security Architecture](architecture/security.md)
- [Reliability & High Availability](architecture/reliability-ha.md)
- [Architecture Caveats & Roadmap](architecture/caveats-roadmap.md)
- [Recommended Eraser Diagrams](architecture/diagrams.md)

### Domain Services

- [Services Index](services/README.md)
- [Auth](services/auth.md)
- [Profile](services/profile.md)
- [Department](services/department.md)
- [Brigade](services/brigade.md)
- [Ticket](services/ticket.md)
- [Dispatch](services/dispatch.md)
- [Location](services/location.md)
- [Routing](services/routing.md)
- [File](services/file.md)
- [SLA](services/sla.md)
- [Notification](services/notification.md)
- [Audit](services/audit.md)
- [Analytics](services/analytics.md)
- [Report](services/report.md)
- [Asset](services/asset.md)

### Data Platform

- [Data Platform Index](data-platform/README.md)
- [PostgreSQL Platform & PgBouncer](data-platform/postgresql-platform.md)
- [Ticket Citus Cluster](data-platform/ticket-citus.md)
- [Redis Architecture](data-platform/redis.md)
- [MinIO & Object Storage](data-platform/minio.md)
- [Backup & Recovery](data-platform/backup-recovery.md)

### Observability

- [Observability Stack](observability/README.md)
- [Logging / ELK](observability/logging.md)
- [Production Observability Caveats](observability/production-caveats.md)

### Operations

- [CI/CD](operations/cicd.md)
- [Consistency & Failure Handling](operations/consistency-failure-handling.md)
- [Production Hardening](operations/production-hardening.md)
- [Suggested SLOs](operations/slos.md)
- [Documentation Maintenance](operations/documentation-maintenance.md)

### Reference

- [Database Schema Index](reference/database-schema-index.md)
- [Service Method Index](reference/service-method-index.md)
- [Event Catalog](reference/event-catalog.md)
- [Data Ownership](reference/data-ownership.md)
- [Eraser Diagram Sources](diagrams/README.md)

- [HTTP API Surface](reference/http-api.md)
- [Port Map](reference/ports.md)
- [Repository Source Map](reference/source-map.md)

## How to use with Eraser

1. Commit this `docs/` directory into the repository.
2. Connect the repository to Eraser through Git Sync.
3. Pull Markdown documents into the Eraser workspace.
4. Keep the main Kubernetes architecture diagram on `architecture/system-overview.md` or as a linked Eraser diagram.
5. Keep detailed sequence/event/data diagrams on `architecture/diagrams.md`.

## Documentation rule

When code and old prose disagree, prefer:

```text
current runtime code
+ current Kubernetes manifests
```

Then update the documentation and architecture diagrams accordingly.

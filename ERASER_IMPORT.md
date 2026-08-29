# Eraser Import Guide

This documentation is intentionally plain Markdown so that it remains portable between GitHub and Eraser.

## Recommended workflow

1. Copy `docs/` into the repository root.
2. Commit and push it.
3. Connect the repository in Eraser using Git Sync.
4. Pull documents into the workspace.
5. Use `docs/README.md` as the documentation home page.

## Diagram placement

Recommended:
- main Kubernetes diagram -> `architecture/system-overview.md`;
- sync dependency diagram -> `architecture/service-communication.md`;
- Kafka producers/topics/consumers -> `architecture/kafka-event-architecture.md`;
- PostgreSQL Patroni/Citus diagram -> `data-platform/postgresql-platform.md`;
- sequence diagrams -> service pages, especially Dispatch and Location.

## Link format

The package uses ordinary relative Markdown links instead of vendor-specific wiki syntax. This keeps navigation valid both in GitHub and Eraser.

## Update discipline

Do not update the architecture diagram from old documentation alone. Re-check:
1. service bootstrap / clients;
2. Kafka wiring;
3. K8s manifests;
4. then documentation and diagrams.

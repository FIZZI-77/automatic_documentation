# Recommended Eraser Diagrams

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

Эта страница — backlog диаграмм для Eraser. Основную Kubernetes diagram стоит держать обзорной,
а сложные flows выносить в отдельные sequence/data/event diagrams.

## Additional Eraser Diagrams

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


---

## Related documentation

- [System Overview](system-overview.md)
- [Service Communication](service-communication.md)
- [Kafka & Event-Driven Architecture](kafka-event-architecture.md)

# Рекомендуемые диаграммы Eraser

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и манифестами Kubernetes.

Эта страница — backlog диаграмм для Eraser. Основную Kubernetes diagram стоит держать обзорной,
а сложные flows выносить в отдельные sequence/data/event diagrams.

## Дополнительные диаграммы Eraser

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


---

## Связанные разделы

- [Обзор системы](system-overview.md)
- [Взаимодействие сервисов](service-communication.md)
- [Kafka и событийная архитектура](kafka-event-architecture.md)

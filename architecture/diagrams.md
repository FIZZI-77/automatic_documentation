# Рекомендуемые диаграммы Eraser

> **Источник истины:** ветка `test`, фиксация `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и манифестами Kubernetes.

Эта страница — накопившаяся очередь диаграмм для Eraser. Основную Kubernetes диаграмма стоит держать обзорной,
а сложные процессы выносить в отдельные последовательность/data/событие диаграммы.

## Дополнительные диаграммы Eraser

Кроме итоговой Kubernetes диаграмма полезно добавить:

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

Только реальные синхронный gRPC зависимости.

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

## наблюдаемость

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

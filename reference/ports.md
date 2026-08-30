# Карта портов

> **Источник истины:** ветка `test`, фиксация `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и манифестами Kubernetes.

## Карта портов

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
| файл gRPC | 50059 |
| SLA gRPC | 50060 |
| Notification gRPC | 50061 |
| аудит gRPC | 50062 |
| аналитика gRPC | 50063 |
| Report gRPC | 50064 |
| Report внутренний HTTP | 8084 |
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

## Связанные разделы

- [Обзор системы](../architecture/system-overview.md)
- [продакшен-архитектура Kubernetes](../architecture/kubernetes-production.md)

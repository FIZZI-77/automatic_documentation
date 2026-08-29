# Карта портов

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и манифестами Kubernetes.

## Карта портов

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

## Связанные разделы

- [Обзор системы](../architecture/system-overview.md)
- [Production-архитектура Kubernetes](../architecture/kubernetes-production.md)

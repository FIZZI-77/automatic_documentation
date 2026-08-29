# Service Communication

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

Эта страница фиксирует **только фактические synchronous service-to-service dependencies** текущего кода.
Асинхронные зависимости вынесены отдельно в Kafka architecture.

## Correct Synchronous Dependency Graph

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

## Related documentation

- [Kafka & Event-Driven Architecture](kafka-event-architecture.md)
- [Dispatch Service](../services/dispatch.md)
- [Services Index](../services/README.md)

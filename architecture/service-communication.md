# Взаимодействие сервисов

> **Источник истины:** ветка `test`, фиксация `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и манифестами Kubernetes.

Эта страница фиксирует **только фактические synchronous межсервисные зависимости** текущего кода.
Асинхронные зависимости вынесены отдельно в Kafka архитектура.

## Фактический граф синхронных зависимостей

Текущий код подтверждает только следующие прямые межсервисные зависимости.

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

Устаревшие связи, которые **не должны** изображаться как текущие синхронный gRPC:

```text
Ticket -> Department
Ticket -> Brigade

Routing -> Location
Routing -> Brigade
```

Логическая зависимость может существовать через UUID, проекции и Kafka, но это не прямой gRPC-вызов.

---


---

## Связанные разделы

- [Kafka и событийная архитектура](kafka-event-architecture.md)
- [Dispatch Service](../services/dispatch.md)
- [Индекс сервисов](../services/README.md)

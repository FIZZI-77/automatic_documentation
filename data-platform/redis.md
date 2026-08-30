# Архитектура Redis

> **Источник истины:** ветка `test`, фиксация `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и манифестами Kubernetes.

## Архитектура Redis

Redis используется для разных эксплуатационных задач.

## Gateway Redis

```text
API Gateway -> Redis
```

Purpose:

```text
rate limiting
```

## Notification Redis

```text
Notification -> Redis
```

Purpose:

```text
live Pub/Sub fan-out
```

PostgreSQL остаётся надёжный источник уведомлений.

## Location Redis HA

Topology:

```text
1 master
2 replicas
3 Sentinel
```

Purpose:
- последние позиции;
- географический-индекс;
- состояние последовательность;
- состояние сигнала;
- текущее оперативное состояние;
- Redis Stream для доставки событий потери сигнала.

---


---

## Связанные разделы

- [Location Service](../services/location.md)
- [Notification Service](../services/notification.md)
- [API Gateway](../architecture/ingress-api-gateway.md)

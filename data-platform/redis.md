# Redis Architecture

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

## Redis Architecture

Redis используется для разных operational concerns.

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

PostgreSQL остаётся durable notification source.

## Location Redis HA

Topology:

```text
1 master
2 replicas
3 Sentinel
```

Purpose:
- latest positions;
- GEO index;
- sequence state;
- signal status;
- live operational state;
- Redis Stream for lost-signal delivery.

---


---

## Related documentation

- [Location Service](../services/location.md)
- [Notification Service](../services/notification.md)
- [API Gateway](../architecture/ingress-api-gateway.md)

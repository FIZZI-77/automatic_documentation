# Routing Service

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

## Routing Service

Routing отвечает за:
- road routes;
- ETA;
- distance matrix;
- candidate ranking;
- persisted route lifecycle.

External engine:

```text
Routing -> Valhalla
```

Valhalla calls:

```text
POST /route
POST /sources_to_targets
```

Поддерживается truck costing.

Route status:

```text
PLANNED -> ACTIVE -> COMPLETED
    \         \
     \         -> CANCELLED
      -> CANCELLED
```

Routing **не назначает brigade**. Это responsibility Dispatch.

Kafka:

```text
consume: tickets.events.v1
produce: routing.events.v1
```

---


---

## Related documentation

- [Dispatch Service](dispatch.md)
- [Location Service](location.md)

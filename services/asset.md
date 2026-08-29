# Asset Service

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

## Asset Service

Asset — registry городской infrastructure.

Владеет:
- asset cards;
- geometry;
- statuses;
- incidents;
- repairs;
- inspections;
- maintenance plans;
- failure-risk predictions.

Storage:

```text
PostgreSQL/PostGIS
```

Поддерживает geo nearby search.

Risk model учитывает:
- criticality;
- installation age;
- service life;
- incidents in 90 days;
- repeat failures;
- overdue inspection;
- latest condition score.

Risk levels:

```text
LOW
MEDIUM
HIGH
CRITICAL
```

Prediction содержит:
- risk score;
- probability;
- explaining factors;
- recommended action.

Kafka output:

```text
assets.events.v1
```

через Transactional Outbox.

---


---

## Related documentation

- [Analytics Service](analytics.md)
- [Kafka Architecture](../architecture/kafka-event-architecture.md)

# Documentation Maintenance

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

Эта страница задаёт правило обновления архитектурной документации и помогает не допускать повторного
расхождения между диаграммами, README и фактическим runtime wiring.

## Documentation Maintenance Rule

При изменении системы documentation update order:

```text
1. Code/bootstrap dependencies
2. Kafka producer/consumer wiring
3. Kubernetes manifests
4. Architecture diagrams
5. Eraser documentation
```

Если README противоречит runtime code или current manifests, source of truth:

```text
current code + current deployment manifests
```

Расхождение фиксируется как Architecture Debt / ADR.

---


---

## Related documentation

- [Repository Source Map](../reference/source-map.md)
- [Architecture Caveats](../architecture/caveats-roadmap.md)

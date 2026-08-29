# Production Observability Caveats

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

## Observability Production Caveats

Current base observability README предупреждает, что telemetry storage ещё не production-retained.

Нужны persistent backends для:
- Prometheus;
- Grafana state;
- Jaeger history.

Кроме того текущие base configs содержат local environment labels:

```text
Prometheus environment = local-ha
OTel cluster = automatic-system-local
Filebeat environment = local-ha
```

Если использовать их в prod без patches, telemetry metadata будет неверной.

Нужен отдельный production observability overlay.

---


---

## Related documentation

- [Observability Stack](README.md)
- [Architecture Caveats](../architecture/caveats-roadmap.md)

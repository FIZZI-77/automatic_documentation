# Logging / ELK

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

## Logging

Repository содержит manifests для:

```text
Elasticsearch
Filebeat
Kibana
```

Filebeat читает Kubernetes pod logs:

```text
/var/log/pods/*/*/*.log*
```

и:
- parses container logs;
- декодирует JSON;
- normalizes log level;
- добавляет Kubernetes metadata;
- удаляет noise от health/metrics;
- отправляет events в Elasticsearch.

Index pattern:

```text
logs-automatic-system-YYYY.MM.dd
```

## Current prod status

`k8s/base/logging` существует, но `k8s/overlays/prod/kustomization.yaml` его сейчас не включает.

Следовательно ELK — **implemented repository component, but separate/not part of current prod aggregate**.

---


---

## Related documentation

- [Observability Stack](README.md)
- [Production Caveats](production-caveats.md)

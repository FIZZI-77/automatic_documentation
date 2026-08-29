# Централизованные логи / ELK

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и манифестами Kubernetes.

## Logging

Repository содержит манифесты для:

```text
Elasticsearch
Filebeat
Kibana
```

Filebeat читает Kubernetes логи pods:

```text
/var/log/pods/*/*/*.log*
```

и:
- разбирает контейнерные логи;
- декодирует JSON;
- нормализует уровень логирования;
- добавляет Kubernetes metadata;
- удаляет noise от health/metrics;
- отправляет events в Elasticsearch.

Index pattern:

```text
logs-automatic-system-YYYY.MM.dd
```

## Текущее состояние в production

`k8s/base/logging` существует, но `k8s/overlays/prod/kustomization.yaml` его сейчас не включает.

Следовательно ELK — **реализованный компонент репозитория, but separate/не входит в текущую production-сборку**.

---


---

## Связанные разделы

- [Стек наблюдаемости](README.md)
- [Production Caveats](production-caveats.md)

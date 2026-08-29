# Ограничения наблюдаемости в production

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и манифестами Kubernetes.

## Ограничения наблюдаемости в production

Current base observability README предупреждает, что хранилище телеметрии ещё не production-retained.

Нужны постоянные хранилища для:
- Prometheus;
- Grafana state;
- Jaeger history.

Кроме того текущие base configs содержат метки локального окружения:

```text
Prometheus environment = local-ha
OTel cluster = automatic-system-local
Filebeat environment = local-ha
```

Если использовать их в prod без patches, метаданные телеметрии будет неверной.

Нужен отдельный отдельный production overlay наблюдаемости.

---


---

## Связанные разделы

- [Стек наблюдаемости](README.md)
- [Ограничения архитектуры](../architecture/caveats-roadmap.md)

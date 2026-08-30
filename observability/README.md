# Стек наблюдаемости

> **Источник истины:** ветка `test`, фиксация `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и манифестами Kubernetes.

## наблюдаемость

Все серверная часть сервисы и API Gateway инициализируют OpenTelemetry.

OTel Collector принимает:

```text
OTLP gRPC :4317
OTLP HTTP :4318
```

Processors:
- ограничитель памяти;
- атрибуты Kubernetes;
- обогащение ресурсными атрибутами;
- фильтрация spans проверок состояния;
- нормализация зависимостей;
- batching.

Collector формирует:
- метрики на основе spans;
- метрики графа сервисов;
- exemplars.

состояние-проверка spans фильтруются.

зависимость transform выставляет `peer.service` для PostgreSQL и Kafka.

## Jaeger

трассировки отправляются в Jaeger через OTLP.

Collector включает очередь отправки и повтор отправки при ошибке.

## Prometheus

Prometheus собирает:
- метрики приложений;
- OTel метрики, производные от трассировок;
- Istio sidecars;
- Istio управление слой;
- PostgreSQL exporters;
- Patroni;
- PgBouncer exporter;
- Redis exporter;
- Kafka exporter;
- MinIO;
- ClickHouse;
- kube-state-metrics;
- node-exporter;
- kubelet;
- cAdvisor;
- etcd метрики.

## Grafana

Преднастроенные источники данных:
- Prometheus;
- Jaeger.

Поддерживаются exemplar ссылки метрики -> трассировки.

## Kiali

Kiali конфигурация существует в:

```text
k8s/mesh/kiali-values.yaml
k8s/mesh/kiali-values-prod.yaml
```

Но Kiali не входит непосредственно в продакшен Kustomization агрегат и устанавливается отдельно как компонент платформы.

---


---

## Связанные разделы

- [Централизованные логи / ELK](logging.md)
- [продакшен Caveats](production-caveats.md)
- [Suggested SLOs](../operations/slos.md)

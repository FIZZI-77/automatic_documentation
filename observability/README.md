# Observability Stack

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

## Observability

Все backend services и API Gateway инициализируют OpenTelemetry.

OTel Collector принимает:

```text
OTLP gRPC :4317
OTLP HTTP :4318
```

Processors:
- memory limiter;
- Kubernetes attributes;
- resource enrichment;
- health-span filtering;
- dependency transformation;
- batching.

Collector формирует:
- span metrics;
- service graph metrics;
- exemplars.

Health-check spans фильтруются.

Dependency transform выставляет `peer.service` для PostgreSQL и Kafka.

## Jaeger

Traces отправляются в Jaeger через OTLP.

Collector включает sending queue и retry-on-failure.

## Prometheus

Prometheus собирает:
- application metrics;
- OTel trace-derived metrics;
- Istio sidecars;
- Istio control plane;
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
- etcd metrics.

## Grafana

Provisioned datasources:
- Prometheus;
- Jaeger.

Поддерживаются exemplar links metrics -> traces.

## Kiali

Kiali конфигурация существует в:

```text
k8s/mesh/kiali-values.yaml
k8s/mesh/kiali-values-prod.yaml
```

Но Kiali не входит непосредственно в prod Kustomization aggregate и устанавливается отдельно как platform component.

---


---

## Related documentation

- [Logging / ELK](logging.md)
- [Production Caveats](production-caveats.md)
- [Suggested SLOs](../operations/slos.md)

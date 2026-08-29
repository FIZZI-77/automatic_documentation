# Architecture Caveats & Roadmap

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

## Known Architecture Caveats

Этот раздел отделяет фактическую implementation от красивой target diagram.

## Old communication docs partially stale

Старые docs показывают direct calls:

```text
Ticket -> Department/Brigade
Routing -> Location/Brigade
```

Current code их не создаёт.

## Kubernetes root README partially predates HA work

`k8s/README.md` всё ещё называет Patroni/Istio/Citus будущим развитием, но current branch уже содержит production HA overlay и mesh manifests.

Current source of truth для production topology:
- `k8s/overlays/prod`;
- `k8s/mesh`;
- application code.

## Istio ingress separate

Prod aggregate включает policies, но не ingress resources.

## Kiali separate

Kiali values есть, но prod aggregate его автоматически не ставит.

## ELK separate

Logging manifests есть, но prod Kustomization сейчас их не включает.

## Observability retention incomplete

Prometheus/Grafana/Jaeger current storage не следует считать production incident archive.

## Environment labels stale

Base telemetry/logging configs используют `local-ha` / `automatic-system-local`.

## Stateless HA incomplete

API Gateway имеет полноценные HPA/PDB/topology-spread настройки.

Остальные backend Deployments пока не получают одинаковый HA baseline.

## ClickHouse not HA

Current deployment не реализует Keeper + replicated shards.

## MinIO not distributed HA

MinIO является потенциальным single stateful dependency для files/backups.

## Istio service identity not enforced

AuthorizationPolicy остаётся AUDIT до per-service ServiceAccounts.

---

## Recommended Production Hardening

1. Отдельный Kubernetes ServiceAccount для каждого service.
2. Istio AuthorizationPolicy enforcement по SPIFFE identities.
3. HPA/PDB/topology spread для critical backend Deployments.
4. Production persistent observability storage.
5. Отдельный prod observability overlay.
6. Включить logging stack в prod или вынести logs во внешний backend.
7. Distributed MinIO или external S3.
8. ClickHouse Keeper + replicated topology при подтверждённой нагрузке.
9. Регулярные restore drills Platform/PostgreSQL/Citus.
10. Promotion-by-digest вместо rebuild production artifacts.
11. Явная production ingress host/certificate configuration.
12. SLO и alert rules для user workflows.
13. Failover/chaos tests:
   - Patroni leader loss;
   - Kafka broker loss;
   - Redis master failover;
   - PgBouncer restart;
   - Valhalla unavailable;
   - MinIO unavailable;
   - OTel Collector unavailable.

---


---

## Related documentation

- [Production Hardening](../operations/production-hardening.md)
- [Observability Caveats](../observability/production-caveats.md)
- [Documentation Maintenance](../operations/documentation-maintenance.md)

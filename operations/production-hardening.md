# Production Hardening

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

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

- [Architecture Caveats](../architecture/caveats-roadmap.md)
- [Reliability & High Availability](../architecture/reliability-ha.md)
- [Suggested SLOs](slos.md)

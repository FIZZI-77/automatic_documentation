# Усиление production-конфигурации

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и манифестами Kubernetes.

## Рекомендуемое усиление production-конфигурации

1. Отдельный Kubernetes ServiceAccount для каждого service.
2. Istio AuthorizationPolicy Принудительное применение по SPIFFE identities.
3. HPA/PDB/Распределение pods по топологии для critical серверная часть Deployments.
4. Production persistent observability Хранилище.
5. Отдельный prod observability overlay.
6. Включить стек централизованных логов в prod или вынести logs во внешний серверная часть.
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

## Связанные разделы

- [Ограничения архитектуры](../architecture/caveats-roadmap.md)
- [Отказоустойчивость и высокая доступность](../architecture/reliability-ha.md)
- [Suggested SLOs](slos.md)

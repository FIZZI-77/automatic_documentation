# Ограничения архитектуры и направления развития

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и манифестами Kubernetes.

## Известные ограничения архитектуры

Этот раздел отделяет фактическую implementation от красивой target diagram.

## Старая документация по взаимодействиям частично устарела

Старые docs показывают direct calls:

```text
Ticket -> Department/Brigade
Routing -> Location/Brigade
```

Current code их не создаёт.

## Корневой Kubernetes README частично устарел относительно HA-реализации

`k8s/README.md` всё ещё называет Patroni/Istio/Citus будущим развитием, но current branch уже содержит production HA overlay и mesh манифесты.

Current Источник истины для production topology:
- `k8s/overlays/prod`;
- `k8s/mesh`;
- application code.

## Istio Ingress разворачивается отдельно

Prod aggregate включает policies, но не ingress resources.

## Kiali устанавливается отдельно

Kiali values есть, но prod aggregate его автоматически не ставит.

## ELK подключается отдельно

Logging манифесты есть, но prod Kustomization сейчас их не включает.

## Долговременное хранение данных наблюдаемости пока не завершено

Prometheus/Grafana/Jaeger current Хранилище не следует считать production incident archive.

## Метки окружения требуют актуализации

Base телеметрия/logging configs используют `local-ha` / `automatic-system-local`.

## HA для stateless-сервисов реализована не полностью

API Gateway имеет полноценные HPA/PDB/topology-spread настройки.

Остальные серверная часть Deployments пока не получают одинаковый HA baseline.

## ClickHouse пока не имеет HA-топологии

Current deployment не реализует Keeper + replicated shards.

## MinIO пока не работает в распределённой HA-конфигурации

MinIO является потенциальным single stateful dependency для files/backups.

## Изоляция сервисных идентификаторов Istio пока не принудительная

AuthorizationPolicy остаётся AUDIT до per-service ServiceAccounts.

---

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

- [Production Hardening](../operations/production-hardening.md)
- [Observability Caveats](../observability/production-caveats.md)
- [Documentation Обслуживание](../operations/documentation-maintenance.md)

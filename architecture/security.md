# Security Architecture

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

Security строится в несколько слоёв: edge authentication, JWT actor context, Kubernetes NetworkPolicy,
Istio STRICT mTLS и workload security contexts.

## Istio Service Mesh

Namespace-wide PeerAuthentication:

```text
mtls.mode = STRICT
```

Application workloads находятся внутри mesh.

Stateful infrastructure — вне mesh.

## Explicit plaintext infrastructure rules

DestinationRules отключают Istio TLS для:
- PgBouncer platform;
- PgBouncer ticket;
- MinIO;
- Gateway Redis;
- Location Redis;
- Location Sentinel;
- Notification Redis.

Это intentional design: native stateful protocols не помещаются под wildcard `ISTIO_MUTUAL`.

## Application connection pool baseline

```text
TCP connect timeout: 3s
max TCP connections: 100

HTTP/2 max requests: 1000
max requests per connection: 100
max retries: 3
```

## Authorization status

Current Istio AuthorizationPolicy работает в:

```text
AUDIT
```

для detection unauthenticated backend traffic.

Enforcement отложен, потому что workloads пока не имеют уникальные per-service Kubernetes ServiceAccounts.

Для корректного SPIFFE-based enforcement нужны отдельные service identities.

## Retry principle

Business writes нельзя безусловно retry-ить на mesh уровне.

В canary scenario retries ограничены health endpoints, потому что idempotency business operations нельзя предполагать автоматически.

---

## Network Security

Production network manifests включают:
- default-deny ingress;
- default-deny egress;
- segmented internal communication;
- API Gateway ingress;
- metrics scraping allowances.

Base также имеет:
- default-deny-ingress;
- allow-internal-ingress;
- allow-api-gateway-ingress.

Security boundary состоит из двух слоёв:

```text
Kubernetes NetworkPolicy
+
Istio mTLS / policies
```

---

## Kubernetes Workload Security

Base manifests используют production-oriented hardening:
- explicit resource requests/limits;
- RuntimeDefault seccomp;
- dropped Linux capabilities;
- no privilege escalation;
- service-account token disabling where possible;
- readiness/liveness/startup probes;
- rolling updates;
- PVC retention;
- Job deadlines and TTL.

Patroni intentionally имеет Kubernetes ServiceAccount token, потому что использует Kubernetes как DCS/discovery mechanism.

---


---

## Related documentation

- [Ingress & API Gateway](ingress-api-gateway.md)
- [Auth Service](../services/auth.md)
- [Kubernetes Production Architecture](kubernetes-production.md)

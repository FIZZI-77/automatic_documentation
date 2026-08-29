# Ingress & API Gateway

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

## Ingress and Edge

Istio ingress manifests расположены в:

```text
k8s/mesh/ingress
```

Gateway принимает:
- HTTP :80;
- HTTPS :443;
- HTTP перенаправляется на HTTPS.

Для local mesh определены:

```text
https://city.localhost
https://api.city.localhost
```

Routes:

```text
city.localhost
 -> frontend:3000

api.city.localhost
 -> api-gateway:8081
```

Browser -> ingress использует TLS и HTTP/2 через ALPN.  
Ingress -> API Gateway использует h2c.  
Ingress -> Frontend остаётся HTTP/1.1.

Важно: `k8s/overlays/prod/kustomization.yaml` включает mesh policies, но **не включает `k8s/mesh/ingress` напрямую**. Поэтому Istio installation и ingress setup являются отдельным platform deployment step.

---

## API Gateway

API Gateway — внешний application gateway и единая точка доступа к backend.

Он отвечает за:
- HTTP/REST;
- JWT validation;
- actor context;
- request ID;
- idempotency metadata;
- Redis rate limiting;
- CORS;
- gRPC clients;
- error normalization;
- request logging;
- HTTP DTO <-> protobuf mapping.

Gateway не должен владеть domain data или переносить к себе бизнес-логику сервисов.

Runtime port:

```text
8081
```

Gateway поддерживает HTTP/1.1 и h2c.

## gRPC clients

| Service | Port |
|---|---:|
| Auth | 50051 |
| Ticket | 50052 |
| Department | 50053 |
| Brigade | 50054 |
| Profile | 50055 |
| Location | 50056 |
| Routing | 50057 |
| Dispatch | 50058 |
| File | 50059 |
| SLA | 50060 |
| Notification | 50061 |
| Audit | 50062 |
| Analytics | 50063 |
| Report | 50064 |
| Asset | 50065 |

Client chain включает:
- OpenTelemetry;
- request-id propagation;
- idempotency propagation;
- retry interceptor для transient failures.

## Rate limiting

Global baseline:

```text
300 requests/minute
burst 100
```

Public Auth:

```text
20 requests/minute
burst 10
```

Private Auth:

```text
30 requests/minute
burst 10
```

Health endpoints исключены из global limiter:

```text
GET /health
GET /livez
GET /readyz
```

## JWT

Gateway проверяет access JWT локально RSA public key.

Issuer:

```text
auth-jwt
```

Audience:

```text
api-gateway
```

User ID и roles для защищённых операций должны поступать из проверенного token context, а не считаться доверенными значениями request body.

---


---

## Related documentation

- [System Overview](system-overview.md)
- [HTTP API Surface](../reference/http-api.md)
- [Security Architecture](security.md)

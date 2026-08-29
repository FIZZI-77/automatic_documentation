# Входящий трафик и API Gateway

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и манифестами Kubernetes.

## Ingress и пограничный слой

Istio манифесты ingress расположены в:

```text
k8s/mesh/ingress
```

Gateway принимает:
- HTTP :80;
- HTTPS :443;
- HTTP перенаправляется на HTTPS.

Для локальная service mesh определены:

```text
https://city.localhost
https://api.city.localhost
```

Маршруты:

```text
city.localhost
 -> frontend:3000

api.city.localhost
 -> api-gateway:8081
```

Browser -> ingress использует TLS и HTTP/2 через ALPN.  
Ingress -> API Gateway использует h2c.  
Ingress -> Frontend остаётся HTTP/1.1.

Важно: `k8s/overlays/prod/kustomization.yaml` включает mesh policies, но **не включает `k8s/mesh/ingress` напрямую**. Поэтому Istio installation и настройка ingress являются отдельным отдельный шаг развёртывания платформы.

---

## API Gateway

API Gateway — внешний прикладной шлюз и единая точка доступа к серверная часть.

Он отвечает за:
- HTTP/REST;
- JWT validation;
- контекст инициатора;
- request ID;
- метаданные идемпотентности;
- Redis ограничение частоты запросов;
- CORS;
- gRPC-клиенты;
- нормализация ошибок;
- журналирование запросов;
- HTTP DTO <-> protobuf mapping.

Gateway не должен владеть доменные данные или переносить к себе бизнес-логику сервисов.

Порт приложения:

```text
8081
```

Gateway поддерживает HTTP/1.1 и h2c.

## gRPC-клиенты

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

Цепочка клиентских interceptors включает:
- OpenTelemetry;
- передача request-id;
- передача ключа идемпотентности;
- повторная попытка interceptor для transient failures.

## ограничение частоты запросов

Общее ограничение:

```text
300 requests/minute
burst 100
```

Публичные методы Auth:

```text
20 requests/minute
burst 10
```

Защищённые методы Auth:

```text
30 requests/minute
burst 10
```

Эндпоинты проверки состояния исключены из общий ограничитель:

```text
GET /health
GET /livez
GET /readyz
```

## JWT

Gateway проверяет access JWT локально открытый RSA-ключ.

Issuer:

```text
auth-jwt
```

Audience:

```text
api-gateway
```

User ID и roles для защищённых операций должны поступать из проверенного контекст проверенного токена, а не считаться доверенными значениями тело запроса.

---


---

## Связанные разделы

- [Обзор системы](system-overview.md)
- [HTTP API](../reference/http-api.md)
- [Архитектура безопасности](security.md)

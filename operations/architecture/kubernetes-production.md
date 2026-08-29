# Production-архитектура Kubernetes

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и манифестами Kubernetes.

## Service Mesh на Istio

пространство имён-wide PeerAuthentication:

```text
mtls.mode = STRICT
```

Прикладные workloads находятся внутри mesh.

Инфраструктура с состоянием — вне mesh.

## Явные правила для инфраструктуры без Istio TLS

DestinationRules отключают Istio TLS для:
- PgBouncer platform;
- PgBouncer ticket;
- MinIO;
- Gateway Redis;
- Location Redis;
- Location Sentinel;
- Notification Redis.

Это намеренное архитектурное решение: нативные протоколы stateful-компонентов не помещаются под wildcard `ISTIO_MUTUAL`.

## Базовые ограничения пула соединений приложений

```text
TCP connect timeout: 3s
max TCP connections: 100

HTTP/2 max requests: 1000
max requests per connection: 100
max retries: 3
```

## Текущее состояние авторизации в mesh

Current Istio AuthorizationPolicy работает в:

```text
AUDIT
```

для выявление неаутентифицированного межсервисного трафика.

Принудительное применение отложен, потому что workloads пока не имеют уникальные per-service Kubernetes ServiceAccounts.

Для корректного SPIFFE-based Принудительное применение нужны отдельные идентификаторы сервисов.

## Принцип повторных попыток

Операции записи бизнес-данных нельзя безусловно повторная попытка-ить на mesh уровне.

В сценарий canary-развёртывания повторные попытки ограничены Эндпоинты проверки состояния, потому что idempotency business operations нельзя предполагать автоматически.

---

## Сетевая безопасность

Production-манифесты сетевых политик включают:
- default-deny ingress;
- default-deny egress;
- сегментированные правила внутреннего взаимодействия;
- API Gateway ingress;
- разрешения на сбор метрик.

Base также имеет:
- default-deny-ingress;
- allow-internal-ingress;
- allow-api-gateway-ingress.

Граница безопасности состоит из двух слоёв:

```text
Kubernetes NetworkPolicy
+
Istio mTLS / policies
```

---

## Безопасность workloads в Kubernetes

Base манифесты используют настройки усиления безопасности для production:
- explicit resource requests/limits;
- RuntimeDefault seccomp;
- отключённые Linux capabilities;
- запрет повышения привилегий;
- отключение ServiceAccount token там, где он не нужен;
- readiness/liveness/startup probes;
- пошаговое обновление pods;
- политика сохранения PVC;
- Job deadlines and TTL.

Patroni intentionally имеет Kubernetes ServiceAccount token, потому что использует Kubernetes как механизм DCS и обнаружения участников.

---

## Высокая доступность

## API Gateway

Production:

```text
replicas = 2
```

HPA:

```text
minReplicas: 2
maxReplicas: 6

CPU target: 70%
memory target: 80%
```

Стабилизация при масштабировании вверх:

```text
30s
```

Стабилизация при масштабировании вниз:

```text
300s
```

PDB:

```text
minAvailable: 1
```

Распределение pods по топологии:

```text
topologyKey: kubernetes.io/hostname
maxSkew: 1
```

## Остальные прикладные сервисы

Prod overlay не задаёт аналогичный HPA/PDB baseline для всех серверная часть services.

Они наследуют базовое количество replicas.

То есть текущая HA-конфигурация stateless-сервисов наиболее полно реализован для API Gateway.

## Kafka

```text
3 KRaft brokers
RF=3
min ISR=2
```

Production добавляет Kafka PDB.

## Redis

Location Redis использует replication + Sentinel.

Production добавляет PDB для кворум Sentinel.

## PostgreSQL

Platform:

```text
Patroni x3
```

Ticket:

```text
Coordinator x3
Worker Group 1 x2
Worker Group 2 x2
```


---


---

## Связанные разделы

- [Обзор системы](system-overview.md)
- [Архитектура безопасности](security.md)
- [Отказоустойчивость и высокая доступность](reliability-ha.md)
- [PostgreSQL Platform](../data-platform/postgresql-platform.md)

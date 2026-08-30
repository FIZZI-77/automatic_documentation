# продакшен-архитектура Kubernetes

> **Источник истины:** ветка `test`, фиксация `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и манифестами Kubernetes.

## Service Mesh на Istio

пространство имён-уровня пространства имён PeerAuthentication:

```text
mtls.mode = STRICT
```

Прикладные нагрузки находятся внутри mesh.

Инфраструктура с состоянием — вне mesh.

## Явные правила для инфраструктуры без Istio TLS

DestinationRules отключают Istio TLS для:
- PgBouncer платформа;
- PgBouncer ticket;
- MinIO;
- Gateway Redis;
- Location Redis;
- Location Sentinel;
- Notification Redis.

Это намеренное архитектурное решение: нативные протоколы с состоянием-компонентов не помещаются под универсальное значение `ISTIO_MUTUAL`.

## Базовые ограничения пула соединений приложений

```text
TCP connect timeout: 3s
max TCP connections: 100

HTTP/2 max requests: 1000
max requests per connection: 100
max retries: 3
```

## Текущее состояние авторизации в mesh

текущий Istio AuthorizationPolicy работает в:

```text
AUDIT
```

для выявление неаутентифицированного межсервисного трафика.

Принудительное применение отложен, потому что нагрузки пока не имеют уникальные для каждого сервиса Kubernetes ServiceAccounts.

Для корректного SPIFFE-based Принудительное применение нужны отдельные идентификаторы сервисов.

## Принцип повторных попыток

Операции записи бизнес-данных нельзя безусловно повторная попытка-ить на mesh уровне.

В сценарий canary-развёртывания повторные попытки ограничены Эндпоинты проверки состояния, потому что idempotency бизнес-операции нельзя предполагать автоматически.

---

## Сетевая безопасность

продакшен-манифесты сетевых политик включают:
- по default-deny входящий трафик;
- по default-deny исходящий трафик;
- сегментированные правила внутреннего взаимодействия;
- API Gateway входящий трафик;
- разрешения на сбор метрик.

базовый также имеет:
- по default-deny-входящий трафик;
- allow-internal-ingress трафик;
- allow-api-gateway-ingress трафик.

Граница безопасности состоит из двух слоёв:

```text
Kubernetes NetworkPolicy
+
Istio mTLS / policies
```

---

## Безопасность нагрузки в Kubernetes

базовый манифесты используют настройки усиления безопасности для продакшен:
- явный ресурс запросы/лимиты;
- RuntimeDefault seccomp;
- отключённые Linux capabilities;
- запрет повышения привилегий;
- отключение ServiceAccount токен там, где он не нужен;
- готовность/работоспособность/запуск проверки;
- пошаговое обновление поды;
- политика сохранения PVC;
- ограничения времени выполнения Job и TTL.

Patroni намеренно имеет Kubernetes ServiceAccount токен, потому что использует Kubernetes как механизм DCS и обнаружения участников.

---

## Высокая доступность

## API Gateway

продакшен:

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

Распределение поды по топологии:

```text
topologyKey: kubernetes.io/hostname
maxSkew: 1
```

## Остальные прикладные сервисы

продакшен overlay не задаёт аналогичный HPA/PDB базовый набор для всех серверная часть сервисы.

Они наследуют базовое количество реплики.

То есть текущая HA-конфигурация без состояния-сервисов наиболее полно реализован для API Gateway.

## Kafka

```text
3 KRaft brokers
RF=3
min ISR=2
```

продакшен добавляет Kafka PDB.

## Redis

Location Redis использует репликация + Sentinel.

продакшен добавляет PDB для кворум Sentinel.

## PostgreSQL

платформа:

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
- [PostgreSQL платформа](../data-platform/postgresql-platform.md)

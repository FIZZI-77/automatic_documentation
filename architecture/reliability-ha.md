# Отказоустойчивость и высокая доступность

> **Источник истины:** ветка `test`, фиксация `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и манифестами Kubernetes.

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

- [PostgreSQL платформа](../data-platform/postgresql-platform.md)
- [Ticket Citus кластер](../data-platform/ticket-citus.md)
- [Резервное копирование и восстановление](../data-platform/backup-recovery.md)
- [Suggested SLOs](../operations/slos.md)

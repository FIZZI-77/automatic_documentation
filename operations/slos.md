# Рекомендуемые области SLO

> **Источник истины:** ветка `test`, фиксация `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и манифестами Kubernetes.

## Рекомендуемые области SLO

## API Gateway
- доступность;
- p95/p99 задержка;
- 5xx rate;
- gRPC upstream error rate.

## Dispatch
- Preview задержка;
- reservation успешность;
- AutoDispatch успешность;
- Компенсация количество.

## Location
- телеметрия ingestion успешность;
- актуальность доля;
- stale/offline brigade доля;
- потеря сигнала обнаружение задержка.

## Kafka
- потребитель lag;
- недореплицированные партиции;
- ISR;
- outbox накопившаяся очередь;
- DLQ rate.

## PostgreSQL
- лидер доступность;
- репликация lag;
- PgBouncer saturation;
- slow запросы;
- backup возраст.

## Notification
- доставка успешность;
- повторная попытка накопившаяся очередь;
- DEAD доставка количество;
- активный WebSocket сессии.

---


---

## Связанные разделы

- [Стек наблюдаемости](../observability/README.md)
- [Отказоустойчивость и высокая доступность](../architecture/reliability-ha.md)

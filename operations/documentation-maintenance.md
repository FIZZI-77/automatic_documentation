# Сопровождение документации

> **Источник истины:** ветка `test`, фиксация `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и манифестами Kubernetes.

Эта страница задаёт правило обновления архитектурной документации и помогает не допускать повторного
расхождения между диаграммами, README и фактическим фактическое подключение зависимостей при запуске.

## Правило сопровождения документации

При изменении системы documentation обновление порядок:

```text
1. Code/bootstrap dependencies
2. Kafka producer/consumer wiring
3. Kubernetes manifests
4. Architecture diagrams
5. Eraser documentation
```

Если README противоречит выполнение код или текущий манифесты, Источник истины:

```text
current code + current deployment manifests
```

Расхождение фиксируется как архитектура долг / ADR.

---


---

## Связанные разделы

- [Карта исходников репозитория](../reference/source-map.md)
- [Ограничения архитектуры](../architecture/caveats-roadmap.md)

# Dispatch Service

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

## Dispatch Service

Dispatch — orchestration service назначения бригад.

Основные операции:

```text
Preview
Reserve
Confirm
AutoDispatch
Get
List
Cancel
```

## Preview

```text
Dispatch
 -> Ticket.GetTicket
 -> Brigade.GetAvailableBrigades
 -> Location.GetCurrentLocations
 -> Routing.RankCandidates
```

Результат:
- brigade ID;
- distance;
- ETA;
- reachability;
- current position.

## Reserve

```text
Dispatch
 -> Brigade.CheckBrigadeCanHandleTicket
 -> Brigade.SetBrigadeStatus(BUSY)
 -> persist reservation
```

TTL ограничен диапазоном:

```text
15 seconds .. 15 minutes
```

## Confirm

```text
Dispatch
 -> Ticket.GetTicket
 -> Location.GetCurrentLocation
 -> Routing.CreateRoute
 -> Ticket.AssignBrigade
```

При failure выполняется compensation:
- cancel route;
- release brigade;
- mark operation failed.

## AutoDispatch

```text
Preview
 -> iterate reachable candidates
 -> reserve
 -> confirm first successful candidate
```

Current Dispatch bootstrap **не подключает Kafka producer/outbox**.

Topic `dispatch.events.v1` существует в integration configuration и Notification на него подписан, но active Dispatch producer текущим кодом не подтверждён.

---


---

## Related documentation

- [Ticket Service](ticket.md)
- [Brigade Service](brigade.md)
- [Location Service](location.md)
- [Routing Service](routing.md)

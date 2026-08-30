# HTTP API

> **Источник истины:** ветка `test`, фиксация `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и манифестами Kubernetes.

## HTTP API Gateway

Все группы кроме Публичные методы Auth, JWKS и состояние защищены JWT middleware.

## Проверка состояния

```text
GET /health
GET /livez
GET /readyz
```

## Публичные методы Auth

```text
POST /auth/register
POST /auth/login
POST /auth/refresh
POST /auth/verify-email
POST /auth/request-password-reset
POST /auth/reset-password
GET  /.well-known/jwks.json
```

## Защищённые методы Auth

```text
POST /auth/logout
POST /auth/logout-all
GET  /auth/me
POST /auth/change-password
POST /auth/send-verification-email
```

## Заявки

```text
POST /tickets/create
POST /tickets/get
POST /tickets/list
POST /tickets/update
POST /tickets/assign-brigade
POST /tickets/change-status
POST /tickets/cancel
POST /tickets/complete
POST /tickets/status-history
POST /tickets/reports/create
POST /tickets/reports/list
```

## Категории заявок

```text
POST /ticket-categories/create
POST /ticket-categories/get
POST /ticket-categories/list
POST /ticket-categories/update
POST /ticket-categories/delete
```

## Подразделения

```text
POST /departments/create
POST /departments/get
POST /departments/list
POST /departments/update
POST /departments/delete
```

## Бригады

```text
POST /brigades/create
POST /brigades/get
POST /brigades/list
POST /brigades/update
POST /brigades/deactivate
POST /brigades/archive
POST /brigades/set-status
POST /brigades/status-history
POST /brigades/get-by-user
POST /brigades/available
POST /brigades/can-handle-ticket
```

## Участники бригад

```text
POST /brigade-members/add
POST /brigade-members/remove
POST /brigade-members/change-role
POST /brigade-members/set-availability
POST /brigade-members/list
POST /brigade-members/history
POST /brigade-members/status-history
```

## Навыки / навыки бригад

```text
POST /skills/create
POST /skills/update
POST /skills/deactivate
POST /skills/list

POST /brigade-skills/add
POST /brigade-skills/remove
POST /brigade-skills/list
```

## Расписание и зоны бригад

```text
POST /brigade-schedules/set
POST /brigade-schedules/list

POST /brigade-zones/create
POST /brigade-zones/update
POST /brigade-zones/delete
POST /brigade-zones/list
POST /brigade-zones/covers-point
POST /brigade-zones/find-by-point
```

## Пользовательские профили

```text
POST /user-profiles/create
POST /user-profiles/get
POST /user-profiles/get-by-user
GET  /user-profiles/me
POST /user-profiles/list
POST /user-profiles/update
```

## Рабочие профили

```text
POST /work-profiles/create
POST /work-profiles/get
POST /work-profiles/get-by-user
POST /work-profiles/list
POST /work-profiles/update
POST /work-profiles/deactivate
POST /work-profiles/change-department
POST /work-profiles/set-status
POST /work-profiles/status-history
```

## Проверки профилей / сертификаты / навыки

```text
POST /profile-checks/resolve-working-department
POST /profile-checks/can-join-brigade

POST /certification-types/create
POST /certification-types/update
POST /certification-types/list

POST /certification-type-skills/add
POST /certification-type-skills/remove
POST /certification-type-skills/list

POST /work-profile-certifications/upload
POST /work-profile-certifications/verify
POST /work-profile-certifications/reject
POST /work-profile-certifications/revoke
POST /work-profile-certifications/expire
POST /work-profile-certifications/list

POST /work-profile-skills/grant-manual
POST /work-profile-skills/revoke
POST /work-profile-skills/list-effective
POST /work-profile-skills/batch-list-effective
POST /work-profile-skills/has-skills
```

## Location / геозоны

```text
POST /locations/record
POST /locations/current
POST /locations/current-batch
POST /locations/history
POST /locations/nearby

POST /geo-zones/create
POST /geo-zones/update
POST /geo-zones/delete
POST /geo-zones/list
POST /geo-zones/check-point
```

## Routing

```text
POST /routing/build
POST /routing/matrix
POST /routing/rank-candidates
POST /routing/create
POST /routing/get
POST /routing/recalculate
POST /routing/set-status
POST /routing/list
```

## Dispatch

```text
POST /dispatch/preview
POST /dispatch/reserve
POST /dispatch/confirm
POST /dispatch/auto
POST /dispatch/get
POST /dispatch/list
POST /dispatch/cancel
```

## Файлы

```text
POST /files/uploads/create
POST /files/uploads/confirm
POST /files/link
POST /files/download-url
POST /files/list
POST /files/delete
```

## SLA

```text
POST /sla/rules/create
POST /sla/rules/update
POST /sla/rules/delete
POST /sla/rules/get
POST /sla/rules/list
POST /sla/tickets/get
POST /sla/tickets/list
POST /sla/history/list
```

## Уведомления

```text
GET  /notifications/ws
POST /notifications/list
POST /notifications/read
POST /notifications/read-all
POST /notifications/preferences/get
POST /notifications/preferences/update
POST /notifications/devices/register
POST /notifications/devices/delete
POST /notifications/templates/upsert
POST /notifications/templates/list
POST /notifications/deliveries/list
```

## аудит

```text
POST /audit/get
POST /audit/list
```

## аналитика

```text
POST /analytics/tickets/overview
POST /analytics/sla/summary
POST /analytics/tickets/breakdown
POST /analytics/tickets/daily
POST /analytics/assets/summary
```

## Отчёты

```text
POST /reports/create
POST /reports/completion/create
POST /reports/get
POST /reports/list
POST /reports/cancel
POST /reports/retry
POST /reports/download-url
```

## Объекты инфраструктуры

```text
POST /assets/create
POST /assets/get
POST /assets/update
POST /assets/list
POST /assets/status
POST /assets/nearby
POST /assets/incidents
POST /assets/repairs
POST /assets/inspections
POST /assets/prediction
POST /assets/maintenance/create
POST /assets/maintenance/due
POST /assets/risks/recalculate
```

---


---

## Связанные разделы

- [API Gateway](../architecture/ingress-api-gateway.md)
- [Индекс сервисов](../services/README.md)

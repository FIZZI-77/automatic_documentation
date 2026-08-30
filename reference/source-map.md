# Карта исходников репозитория

> **Источник истины:** ветка `test`, фиксация `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и манифестами Kubernetes.

## Карта исходников репозитория

Основные источники:

```text
API_Gateway/src/cmd/server/main.go
API_Gateway/src/core/handlers/handler.go
API_Gateway/README.md
API_Gateway/DEVELOPER.md

Auth_Service/README.md
Auth_Service/DEVELOPER.md
Auth_Service/src/cmd/server/outbox.go

Profile_Service/DEVELOPER.md
Profile_Service/src/cmd/server/main.go

Department_Service/DEVELOPER.md

Brigade_Service/DEVELOPER.md
Brigade_Service/src/cmd/server/main.go
Brigade_Service/src/cmd/server/*consumer.go

Ticket_Service/DEVELOPER.md
Ticket_Service/src/cmd/server/main.go
Ticket_Service/src/cmd/server/*consumer.go

Dispatch_Service/src/cmd/server/main.go
Dispatch_Service/src/core/service/workflow.go

Location_Service/README.md
Location_Service/DEVELOPER.md
Location_Service/src/cmd/server/main.go

Routing_Service/README.md
Routing_Service/DEVELOPER.md

File_Service/README.md
SLA_Service/README.md
Notification_Service/README.md
Audit_Service/README.md
Analytics_Service/README.md
Report_Service/README.md
Asset_Service/README.md

docker-compose.yml
runtime.env.example

k8s/README.md
k8s/base/*
k8s/mesh/*
k8s/overlays/prod/*

.github/CICD_SETUP.md
.github/workflows/ci.yml
```

---


---

## Связанные разделы

- [Documentation Обслуживание](../operations/documentation-maintenance.md)

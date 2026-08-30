# CI/CD

> **Источник истины:** ветка `test`, фиксация `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и манифестами Kubernetes.

## CI/CD

процесс:

```text
.github/workflows/ci.yml
```

CI проверки качества для Go:
- `gofmt`;
- `go vet`;
- `go test -race`.

Проверяется:
- Go workspace;
- Docker Compose;
- Kustomize overlays;
- продакшен образ tags;
- сборка всех приложение образы;
- migrator образы;
- ClickHouse init образ.

Реестр объектов:

```text
ghcr.io/fizzi-77/
```

Immutable tag:

```text
sha-<commit-sha>
```

функциональная ветки среда развёртывания:

```text
development
```

основной/master:

```text
production
```

Deployment выполняется фазами:

```text
1. namespace
2. secrets
3. infrastructure
4. wait infrastructure ready
5. delete/recreate migration Jobs
6. wait migrations Complete
7. deploy applications
8. wait rollout
9. production NetworkPolicy
```

Secrets создаются отдельно:
- секреты среды выполнения;
- приватный ключ JWT;
- публичный ключ JWT.

GitHub Environments предоставляют:
- `KUBECONFIG_B64`;
- `RUNTIME_ENV_B64`;
- `JWT_PRIVATE_KEY_B64`;
- `JWT_PUBLIC_KEY_B64`.

Текущая модель продвижения релиза пересобирает образы для продакшен фиксация.

Следующий зрелости шаг:

```text
build once
verify digest
promote exact same digest
```

---


---

## Связанные разделы

- [продакшен-архитектура Kubernetes](../architecture/kubernetes-production.md)
- [усиление продакшен-конфигурации](production-hardening.md)

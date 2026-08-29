# CI/CD

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

## CI/CD

Workflow:

```text
.github/workflows/ci.yml
```

CI quality gates для Go:
- `gofmt`;
- `go vet`;
- `go test -race`.

Проверяется:
- Go workspace;
- Docker Compose;
- Kustomize overlays;
- production image tags;
- build всех application images;
- migrator images;
- ClickHouse init image.

Registry:

```text
ghcr.io/fizzi-77/
```

Immutable tag:

```text
sha-<commit-sha>
```

Feature branches deployment target:

```text
development
```

Main/master:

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
- runtime-secrets;
- jwt-private-key;
- jwt-public-key.

GitHub Environments предоставляют:
- `KUBECONFIG_B64`;
- `RUNTIME_ENV_B64`;
- `JWT_PRIVATE_KEY_B64`;
- `JWT_PUBLIC_KEY_B64`.

Current promotion model rebuilds images для production commit.

Следующий maturity step:

```text
build once
verify digest
promote exact same digest
```

---


---

## Related documentation

- [Kubernetes Production Architecture](../architecture/kubernetes-production.md)
- [Production Hardening](production-hardening.md)

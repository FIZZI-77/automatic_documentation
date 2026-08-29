# Auth Service

> **Источник истины:** ветка `test`, commit `b944502fd1fd72ad91ab7a8f06851d90e7a5c19e`. Документация сверена с текущим кодом и Kubernetes manifests.

## Auth Service

Auth — system of record для identity/security.

Владеет:
- users;
- password hashes;
- roles;
- sessions;
- access token issuance;
- refresh tokens;
- email verification;
- password reset.

Access token:
- JWT;
- RSA signature;
- short-lived;
- не хранится в DB.

Refresh token:
- long-lived;
- в DB хранится только hash;
- связан с session;
- используется rotation.

Login flow:

```text
credentials
 -> bcrypt verification
 -> create session
 -> load roles
 -> issue access JWT
 -> issue refresh token
 -> persist refresh hash
```

Refresh:

```text
refresh token
 -> hash lookup
 -> session validation
 -> rotate refresh token
 -> issue new access JWT
```

Password reset:
- one-time token хранится как hash;
- после успешного reset отзываются все sessions и refresh tokens.

JWT private key хранится только в Auth. Gateway использует public key/JWKS.

Kafka producer:

```text
auth.events.v1
```

через Transactional Outbox.

---


---

## Related documentation

- [Security Architecture](../architecture/security.md)
- [API Gateway](../architecture/ingress-api-gateway.md)

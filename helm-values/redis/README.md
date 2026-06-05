# Redis bounded queue values

Scope: Faz 24 Meeting Intelligence `PR-queue-01` item #23.

These values install a Bitnami Redis release used as the bounded audio chunk
queue between `audio-gateway-service` and `live-stt-service`.

The chart does not store the Redis password in Git. Authentication uses the
`redis-auth` Kubernetes Secret, delivered by ESO from Vault:

```text
test: kv/platform/meeting/redis/test password
prod: kv/platform/meeting/redis/prod password
```

Expected release names:

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami

helm upgrade --install meeting-redis bitnami/redis \
  --namespace platform-test \
  --create-namespace \
  --values helm-values/redis/values-test.yaml

helm upgrade --install meeting-redis bitnami/redis \
  --namespace platform-prod \
  --create-namespace \
  --values helm-values/redis/values-prod.yaml
```

Queue contract exposed by the values:

```text
AUDIO_QUEUE_STREAM=meeting:audio:chunks
AUDIO_QUEUE_CONSUMER_GROUP=live-stt-service
AUDIO_QUEUE_MAXLEN_APPROX=<environment-specific>
```

`AUDIO_QUEUE_MAXLEN_APPROX` is consumed by producer/consumer code in later
`PR-queue-01` items. Redis memory policy is `noeviction`; when the bounded
stream/admission contract is violated, writes should fail instead of silently
evicting unrelated keys.

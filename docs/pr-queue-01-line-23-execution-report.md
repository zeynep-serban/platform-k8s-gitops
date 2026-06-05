# PR-queue-01 Line 23 Execution Report

Date: 2026-06-05

Repo: `C:\Users\zeynep.akkilic\Desktop\platform-k8s-gitops-work`

Branch: `feature/pr-queue-01-redis-bounded-infra`

GitHub Project item: `#23 [PR-queue-01] Redis bounded queue infra (helm-values + ESO)`

## Neden Bu Branch Acildi?

`platform-ai#23` board'da Done gorunuyor, fakat issue yorumlari isin tasindigini
gosteriyor:

```text
Moved to Halildeu/platform-backend#405
Moved to Halildeu/platform-backend#433
```

`platform-backend#433` hala `OPEN`. Ayrica `platform-k8s-gitops/main` icinde
`helm-values/redis/` yoktu. Bu nedenle #23, verification/implementation branch
olarak Zeynep fork'unda hazirlandi. Upstream repo'ya push/PR yoktur.

## #23 Ne Istiyordu?

Issue body:

```text
platform-k8s-gitops/helm-values/redis/ values-test.yaml + values-prod.yaml
(bitnami chart). ESO ExternalSecret redis-auth Vault path
kv/platform/meeting/redis/*. bounded queue (max size config). Monitoring:
redis exporter Prometheus.
```

## Yapilan Is

### 1. Redis Helm values eklendi

Added files:

```text
helm-values/redis/values-test.yaml
helm-values/redis/values-prod.yaml
helm-values/redis/README.md
```

Implemented:

- Bitnami Redis chart values
- `architecture: standalone`
- existing secret auth via `redis-auth`
- `redis-password` key contract
- AOF enabled
- maxmemory + `noeviction`
- persistence
- resource requests/limits
- Redis exporter enabled
- ServiceMonitor enabled
- bounded queue config via `extraDeploy` ConfigMap:

```text
AUDIO_QUEUE_STREAM=meeting:audio:chunks
AUDIO_QUEUE_CONSUMER_GROUP=live-stt-service
AUDIO_QUEUE_MAXLEN_APPROX=<env-specific>
AUDIO_QUEUE_IDEMPOTENCY_TTL_SECONDS=86400
```

### 2. ESO ExternalSecret eklendi

Added files:

```text
kustomize/overlays/test/eso/redis/externalsecret-redis-auth.yaml
kustomize/overlays/prod/eso/redis/externalsecret-redis-auth.yaml
```

Vault path contract:

```text
test: kv/platform/meeting/redis/test password
prod: kv/platform/meeting/redis/prod password
```

Target Kubernetes Secret:

```text
metadata.name: redis-auth
data.redis-password: <Vault password>
```

### 3. ESO overlays'e dahil edildi

Changed files:

```text
kustomize/overlays/test/eso/kustomization.yaml
kustomize/overlays/prod/eso/kustomization.yaml
```

Added resource:

```text
redis/externalsecret-redis-auth.yaml
```

## Plan Uyumu

| #23 requirement | Status | Evidence |
| --- | --- | --- |
| `helm-values/redis/values-test.yaml` | DONE | file added |
| `helm-values/redis/values-prod.yaml` | DONE | file added |
| Bitnami chart values | DONE | README install command uses `bitnami/redis` |
| ESO `redis-auth` | DONE | test/prod ExternalSecret added |
| Vault path `kv/platform/meeting/redis/*` | DONE | env-specific test/prod paths |
| bounded queue max size config | DONE | ConfigMap `meeting-redis-queue-config` |
| Redis exporter Prometheus | DONE | `metrics.enabled=true`, ServiceMonitor enabled |

## Kontrollu Tasarim Kararlari

| Konu | Karar | Neden |
| --- | --- | --- |
| Vault path | `kv/platform/meeting/redis/test|prod` | Issue wildcard'ina uyar ve env ayrimini net tutar |
| ServiceMonitor namespace | release namespace | Cross-namespace ServiceMonitor selector riski azaltildi |
| Chart networkPolicy | disabled | Client pod label'lari #24/#25'te netlesmeden gateway/STT trafigini bloklamamak icin |
| Redis architecture | standalone | Faz 24 PoC/staging queue icin dusuk karmasiklik |

## Test ve Dogrulama

### YAML parse

```bash
python -c "<yaml safe_load check>"
```

Result:

```text
yaml parse PASS
```

### Kustomize render

```bash
kubectl kustomize kustomize/overlays/test/eso
kubectl kustomize kustomize/overlays/prod/eso
```

Result:

```text
test eso kustomize PASS
prod eso kustomize PASS
```

### Helm

`helm` binary is not installed on this PC:

```text
helm : The term 'helm' is not recognized
```

Therefore Helm chart template validation was not executed locally. The values
files are YAML-valid and follow the Bitnami Redis value surface, but an operator
or CI environment with Helm should run:

```bash
helm template meeting-redis bitnami/redis \
  --namespace platform-test \
  --values helm-values/redis/values-test.yaml

helm template meeting-redis bitnami/redis \
  --namespace platform-prod \
  --values helm-values/redis/values-prod.yaml
```

## Riskler

| Risk | Etki | Mitigasyon |
| --- | --- | --- |
| Helm template locally not run | Chart value key typo CI'da yakalanabilir | YAML + kustomize passed; Helm validation pending |
| Redis standalone | HA degil | #23 PoC/staging substrate; prod HA decision later olabilir |
| NetworkPolicy disabled | Redis same namespace icinde daha acik | Producer/consumer labels netlesince dedicated netpol eklenmeli |
| `platform-backend#433` open | Board Done ile target issue state ayrisik | This branch documents and implements missing desired-state |
| Vault seed operator-bound | ESO Ready olmazsa Redis auth secret gelmez | README + ExternalSecret comments include seed path |

## Bizim STT Isleriyle Uyumu

This #23 branch does not touch `platform-ai` worker code. It provides the queue
substrate required by later items:

```text
#24 audio-gateway-service Redis producer
#25 live-stt-service Redis consumer
#26 queue full admission
#27 idempotency
```

The previously completed fork branches for #20-#22 remain compatible because
they harden `live-stt-service` once a chunk reaches the STT worker.

## GPU Durumu

No GPU work was done here. GPU integration remains later in the plan:

```text
#40 hardware decision
#41 Dockerfile.gpu
#42 multi-worker GPU stream parallelism
#43 post-GPU WER/latency/memory/cost
```

This Redis queue infra is a prerequisite for routing audio chunks toward the
future external GPU PC based `live-stt-service`.

## Halil Bey Reposuna Etki

No upstream push, no PR, no live cluster apply.

This branch exists only in Zeynep's fork/local clone until explicitly pushed or
opened as PR.

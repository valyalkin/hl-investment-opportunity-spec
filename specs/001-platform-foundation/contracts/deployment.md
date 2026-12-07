# Contract: homelab deployment and configuration

**Feature**: `001-platform-foundation`. How the three services plug into the homelab
(`homelab:*` skills, `hl-helm`). Values here are what `hl-onboard-service` writes; later changes
go through `hl-service-config`. Shape reused from hl-budget 001.

## Service link files (`homelab.yaml`)

| Repo | `app` | `service` | `image` |
|---|---|---|---|
| `hl-invest-backend` | `hl-invest` | `backend` | `hl-invest-backend` |
| `hl-invest-frontend` | `hl-invest` | `frontend` | `hl-invest-frontend` |
| `hl-invest-worker` | `hl-invest` | `worker` | `hl-invest-worker` |

`platforms`: the node architecture, read by `hl-onboard-service` from `kubectl`.

Each repo carries `.github/workflows/release.yaml` copied **unchanged** from the homelab template:
push to `main` → `ghcr.io/valyalkin/<image>:<run>-<sha7>` + digest → PR `bump/hl-invest/<service>`
in hl-helm → merge deploys (Argo CD, ~3 min). Images are public on ghcr. Each repo also has
`ci.yaml` running its gate and gitleaks.

## Chart `hl-helm/charts/apps/hl-invest` (shape, not final values)

```yaml
frontend:
  workload:
    image: {name: hl-invest-frontend, tag: "<run>-<sha7>", digest: "sha256:<…>"}
    resources: {limits: {memory: 256Mi}}
    tmpDirs: [/tmp, /app/.next/cache]
    env:
      - {name: APP_BASE_URL, value: "https://invest.<domain>"}
      - {name: API_BASE_URL, value: "http://hl-invest-backend"}
      - {name: AUTH0_DOMAIN, value: "<tenant>.<region>.auth0.com"}
      - {name: AUTH0_CLIENT_ID, value: "<client id>"}        # public identifier, not a secret
      - {name: AUTH0_AUDIENCE, value: "<api identifier>"}
      - {name: API_TIMEOUT_MS, value: "5000"}
    probes:
      liveness:  {httpGet: {path: /healthz, port: http}, periodSeconds: 10}
      readiness: {httpGet: {path: /readyz,  port: http}, periodSeconds: 5}
      startup:   {httpGet: {path: /healthz, port: http}, failureThreshold: 30, periodSeconds: 2}
  service: {ports: [{name: http, port: 80, targetPort: 8080}]}
  ingress: {enabled: true, host: "invest.<domain>", path: /, tls: {secretName: hl-invest-frontend-tls}}
  secrets:
    auth0: {vaultPath: apps/hl-invest/frontend, keys: {auth0_client_secret: AUTH0_CLIENT_SECRET, auth0_secret: AUTH0_SECRET}}
    tls:   {vaultPath: apps/hl-invest/tls, type: kubernetes.io/tls, keys: {}, rolloutRestart: false}

backend:
  workload:
    image: {name: hl-invest-backend, tag: "<run>-<sha7>", digest: "sha256:<…>"}
    resources: {limits: {memory: 512Mi}}
    tmpDirs: [/tmp]
    env:
      - {name: SPRING_DATASOURCE_URL, value: "jdbc:postgresql://postgres-rw.postgres.svc.cluster.local:5432/hl_invest"}
      - {name: INVEST_AUTH_ISSUER, value: "https://<tenant>.<region>.auth0.com/"}
      - {name: INVEST_AUTH_AUDIENCE, value: "<api identifier>"}
      - {name: INVEST_AUTH_JWKSETURI, value: "https://<tenant>.<region>.auth0.com/.well-known/jwks.json"}
      - {name: INVEST_AUTH_CLAIMSNAMESPACE, value: "https://hl-invest/"}
      - {name: SPRINGDOC_API_DOCS_ENABLED, value: "false"}
      - {name: SPRINGDOC_SWAGGER_UI_ENABLED, value: "false"}
    probes:
      liveness:  {httpGet: {path: /healthz, port: http}, periodSeconds: 10}
      readiness: {httpGet: {path: /readyz,  port: http}, periodSeconds: 5}
      startup:   {httpGet: {path: /healthz, port: http}, failureThreshold: 60, periodSeconds: 2}
  service: {ports: [{name: http, port: 80, targetPort: 8080}]}
  ingress: {enabled: true, host: "invest.<domain>", path: /api, tls: {secretName: hl-invest-frontend-tls}}
  dependencies:
    postgres:
      host: postgres-rw.postgres.svc.cluster.local
      port: 5432
      credentials: {vaultPath: apps/hl-invest/postgres, keys: {username: SPRING_DATASOURCE_USERNAME, password: SPRING_DATASOURCE_PASSWORD}}

worker:                                   # rendered by templates/worker.yaml as a CronJob (R-015)
  schedule: "0 6 * * *"                   # daily 06:00 UTC; deployment config (FR-024)
  timeZone: Etc/UTC
  job: heartbeat                          # passed as args: ["run", "heartbeat"]
  activeDeadlineSeconds: 3600             # = jobs.max_duration
  workload:
    image: {name: hl-invest-worker, tag: "<run>-<sha7>", digest: "sha256:<…>"}
    resources: {limits: {memory: 256Mi}}
    tmpDirs: [/tmp]
    env:
      - {name: DATABASE_HOST, value: postgres-rw.postgres.svc.cluster.local}
      - {name: DATABASE_PORT, value: "5432"}
      - {name: DATABASE_NAME, value: hl_invest}
      # WORKER_VERSION is set by the template from workload.image.tag
    probes:                               # no HTTP port; chart-recipes §8
      liveness:  {exec: {command: ["true"]}}
      readiness: {exec: {command: ["true"]}}
  dependencies:
    postgres:
      host: postgres-rw.postgres.svc.cluster.local
      port: 5432
      credentials: {vaultPath: apps/hl-invest/postgres, keys: {username: DATABASE_USERNAME, password: DATABASE_PASSWORD}}
```

`templates/worker.yaml` (CronJob via `hl-common.build` + `hl-common.podSpec`):
`concurrencyPolicy: Forbid`, `startingDeadlineSeconds: 600`, `successfulJobsHistoryLimit: 3`,
`failedJobsHistoryLimit: 3`; job `backoffLimit: 0`, `activeDeadlineSeconds` from values;
pod `restartPolicy: Never`, `terminationGracePeriodSeconds: 30`. Render with `helm template` and
check the output, as the recipe requires.

Plus `bootstrap/values/postgres.yaml`: `- {name: hl_invest, namespace: hl-invest}` (database
names cannot contain a hyphen; the credentials land at `kv/apps/hl-invest/postgres`), and
`ci/default-values.yaml` with `hl-invest.ci.example` for both ingresses.

**Startup order**: the backend runs Flyway at startup, so `jobs`/`job_runs` exist once the backend
is ready. Onboard the backend first (Delivery order). A worker run before that fails with exit 1
and the platform shows it; the next scheduled run succeeds.

## Environment variables

### hl-invest-backend (`.env.example`; typed `InvestProperties`, `@Validated`, fails fast)

| Variable | Secret | Required | Example | Purpose |
|---|---|---|---|---|
| `PORT` | no | no (8080) | `8080` | Listening port |
| `SPRING_DATASOURCE_URL` | no | yes in cluster | `jdbc:postgresql://localhost:5432/hl_invest` | Locally provided by docker compose |
| `SPRING_DATASOURCE_USERNAME` | **yes** | yes in cluster | `changeme` | Vault `kv/apps/hl-invest/postgres` |
| `SPRING_DATASOURCE_PASSWORD` | **yes** | yes in cluster | `changeme` | Vault `kv/apps/hl-invest/postgres` |
| `INVEST_AUTH_ISSUER` | no | yes | `https://your-tenant.eu.auth0.com/` | Expected `iss` |
| `INVEST_AUTH_AUDIENCE` | no | yes | `https://api.hl-invest.example` | Expected `aud` |
| `INVEST_AUTH_JWKSETURI` | no | yes | `https://your-tenant.eu.auth0.com/.well-known/jwks.json` | Signing keys |
| `INVEST_AUTH_CLAIMSNAMESPACE` | no | yes | `https://hl-invest/` | Profile claim prefix |

### hl-invest-frontend (`.env.example`; Zod in `app/lib/env.ts`, fails fast)

| Variable | Secret | Required | Example | Purpose |
|---|---|---|---|---|
| `PORT` | no | no | `8080` | Listening port |
| `APP_BASE_URL` | no | yes | `http://localhost:3000` | Public origin |
| `API_BASE_URL` | no | yes | `http://localhost:8080` | Backend origin, server-side only |
| `API_TIMEOUT_MS` | no | no (5000) | `5000` | Abort slow backend calls |
| `AUTH0_DOMAIN` | no | yes | `your-tenant.eu.auth0.com` | Tenant |
| `AUTH0_CLIENT_ID` | no | yes | `your-client-id` | Regular Web Application |
| `AUTH0_CLIENT_SECRET` | **yes** | yes | `changeme` | Vault `kv/apps/hl-invest/frontend` |
| `AUTH0_SECRET` | **yes** | yes | `generate with: openssl rand -hex 32` | Session encryption key |
| `AUTH0_AUDIENCE` | no | yes | `https://api.hl-invest.example` | Must equal the backend's |

No `NEXT_PUBLIC_*` variables.

### hl-invest-worker

See [worker-cli.md](./worker-cli.md#environment-envexample-pydantic-settings-one-class-per-concern-fail-fast).

## Vault paths the operator fills (never in Git)

| Path | Keys | Notes |
|---|---|---|
| `kv/apps/hl-invest/frontend` | `auth0_client_secret`, `auth0_secret` | Rotating `auth0_secret` signs everyone out |
| `kv/apps/hl-invest/tls` | `tls.crt`, `tls.key` | Certificate for `invest.<domain>` |
| `kv/apps/hl-invest/postgres` | `username`, `password` | **Generated** by `bootstrap/install.sh --only postgres`; shared by backend and worker |

## Hardened runtime (all three images, proven by `hl-containerize`)

UID/GID 10001, non-root, read-only root filesystem, writes only to `tmpDirs`, all capabilities
dropped, no privilege escalation, logs to stdout, SIGTERM → exit within 30 s, no secrets in layers
or build args. Frontend and backend listen on 8080; the worker opens no port. Worker proof:
`docker run --read-only --tmpfs /tmp --user 10001:10001 --cap-drop ALL … run heartbeat` against a
local Postgres exits 0 and writes one `SUCCEEDED` row; `docker stop` during a run exits within 30 s
and leaves a `FAILED` row.

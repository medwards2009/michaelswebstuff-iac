# infrastructure/

Shared platform services that apps rely on but that don't belong to any one
app. Reconciled by the `infrastructure` Flux Kustomization
(`../infrastructure.yaml`) with `wait: true`. The `apps` Flux Kustomization
`dependsOn` it, so apps are only applied once everything here is healthy.

| Folder           | What it is                                                     |
|------------------|----------------------------------------------------------------|
| `cloudflared/`   | Cloudflare tunnel: public ingress into the cluster             |
| `observability/` | kube-prometheus-stack (Prometheus, Grafana, Alertmanager)      |
| `cluster-scoped/`| Let's Encrypt ClusterIssuer (disabled; only needed off-tunnel) |

## What belongs here

Anything that more than one app uses, or that installs CRDs/operators apps
depend on. Rule of thumb: if deleting it would break an app you didn't
mean to touch, it's infrastructure.

**NATS** is next. Add it as `infrastructure/nats/` (namespace, Helm chart,
any secrets as `*.sops.yaml`) and list it in `kustomization.yaml`. Because of
`dependsOn`, apps that publish/subscribe to NATS won't roll out until the NATS
server is up.

App-specific backing services (e.g. `apps/bloom-room-db`) stay with their app.
A database shared by multiple apps would move here.

Not here: `flux-system/` lives at the repo root because `flux bootstrap` owns
it.

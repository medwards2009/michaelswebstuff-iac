# clusters/

Empty on purpose: this repo drives a **single** cluster, and its entry point is
the repo root (`./kustomization.yaml`, which the `flux-system` Flux
Kustomization in `flux-system/gotk-sync.yaml` reconciles via `path: ./`).

## When to use this folder

If a second cluster is ever added (staging, a VPS, etc.), each cluster gets its
own entry point here:

```
clusters/
  home/                 # current single-node cluster
    flux-system/        # created by `flux bootstrap --path=clusters/home`
    infrastructure.yaml # Flux Kustomization → ./infrastructure
    apps.yaml           # Flux Kustomization → ./apps (dependsOn infrastructure)
  vps/
    flux-system/
    infrastructure.yaml
    apps.yaml
```

`infrastructure/` and `apps/` stay shared at the repo root. Per-cluster
differences go in kustomize overlays referenced from each cluster's
`infrastructure.yaml` / `apps.yaml`.

Migrating the current cluster here means re-running `flux bootstrap` with
`--path=clusters/<name>` and moving the root `infrastructure.yaml` and
`apps.yaml` into that folder.

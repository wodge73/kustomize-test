# kustomize-test

A Kustomize practice app: one Deployment and one Service in a base, with `dev` and `prod` overlays that change the namespace, the replica count and the image.

## What is here

| Path | What it holds |
|------|---------------|
| `deploy/base/deploy-kustomize-test.yaml` | The Deployment `kustomize-test`: 3 replicas of an `nginx` container that runs `echo 'spuds' && sleep 3600` and mounts the ConfigMap `my-config` at `/config` |
| `deploy/base/svc-kustomize-test.yaml` | The Service `kustomize-test`, a NodePort on port 80 |
| `deploy/base/kustomization.yaml` | The base: namespace `default`, the label `app: kustomize-test` (on selectors too), the annotation `app: custom-anno`, the name prefix `kustom-` and suffix `v1`, and a generated ConfigMap `my-config` from `properties.txt` |
| `deploy/overlays/dev/` | Namespace `dev`, 7 replicas, and a patch that swaps the image for busybox from a registry at a private LAN address and pins the pods to the node `c1-node1` |
| `deploy/overlays/prod/` | Namespace `prod` and 5 replicas |

To see what an overlay renders: `kubectl kustomize deploy/overlays/dev` (or `prod`).

## State

Dormant, as checked on 4th December 2026. Nothing in the GitOps repository `cd-wodgenet` points at this repository. The archived c1 Application that carries the name `kustomize-test` deployed the `ci-temp` repository, not this one.

---
tags: [homelab, project, kubernetes, minecraft, web-panel, fastapi, react, cloudflare-tunnel, gitops, ci-cd]
---

# MC Butter: Minecraft Web Panel, Tunnel, and GitOps

> Status: 🟢 **Working.** A web panel for the Minecraft server ([SRV-29](./SRV-29-Minecraft-Server.md)) runs in the cluster, is reachable at `https://panel.<DOMAIN>` through a Cloudflare Tunnel behind Cloudflare Access, and is deployed by GitOps: a push to the `mc-butter` repository ends as a rolled-out pod with no manual command. 🟡 Open: see [Open items](#open-items).

Builds on [CI/CD with GHCR](./SRV-14-CI-CD-GHCR.md) (the build and tag-update pattern) and [ArgoCD and GitOps](./SRV-13-ArgoCD-GitOps.md). Each step says which machine it runs on.

> 🟡 **Multiple servers and the public guest page are written but not yet deployed.** See [Servers and guest page](#servers-and-guest-page); the sections before it describe the running single-server panel.

Problems hit during this work are recorded in [SRV-30-TRBL](../troubleshooting/SRV-30-TRBL-MC-Butter-Panel.md).

## Contents

1. [Components](#components)
2. [What the panel does](#what-the-panel-does)
3. [Design decisions](#design-decisions)
4. [Step 1 — Deploy the panel](#step-1--deploy-the-panel)
5. [Step 2 — Expose it with Cloudflare Tunnel](#step-2--expose-it-with-cloudflare-tunnel)
6. [Step 3 — Cloudflare Access](#step-3--cloudflare-access)
7. [Step 4 — RCON password handling](#step-4--rcon-password-handling)
8. [Step 5 — Wire it to GitOps](#step-5--wire-it-to-gitops)
9. [Servers and guest page](#servers-and-guest-page)
10. [Verification](#verification)
11. [Open items](#open-items)
12. [Files](#files)
13. [Related](#related)

## Components

| Component | Where | Role |
|---|---|---|
| `mc-butter` repository | `github.com/MrSandwick/mc-butter` | Source: FastAPI backend, React frontend, `Dockerfile`, `deploy/panel.yaml`, workflow |
| Image | `ghcr.io/mrsandwick/mc-butter:<COMMIT_SHA>` | Built by GitHub Actions on every push to `main` |
| Panel Deployment | Namespace `minecraft`, name `mc-butter` | One replica, mounts the server's data volume |
| `cloudflared` | Namespace `cloudflared` | Outbound tunnel to Cloudflare; no inbound port on the router |
| Cloudflare Access | Cloudflare Zero Trust | Login gate (one-time PIN to an allow-listed email) in front of the panel |
| ArgoCD Application `mc-butter` | Namespace `argocd` | Applies `apps/mc-butter` from `homelab-gitops` to `minecraft` |
| `GITOPS_DEPLOY_KEY` | Actions secret in `mc-butter` | Write key for `homelab-gitops`, used by the `deploy` job |

## What the panel does

| Page | Function | How |
|---|---|---|
| Status | Server state, restart | Kubernetes API: read the Deployment, patch it to restart |
| Console and logs | Run server commands, read logs | RCON on port 25575; pod logs via the Kubernetes API |
| Players | Online players | RCON |
| Files | Browse, edit, upload, delete | Direct access to the server's data volume mounted at `/data` |

Stack: Python FastAPI JSON API under `/api`, React + TypeScript + Vite + Tailwind frontend, served by FastAPI from `frontend/dist`. Multi-stage `Dockerfile`.

## Design decisions

| Decision | Reason |
|---|---|
| Panel in the **same namespace** as the server | It mounts the server's PVC `minecraft-datadir` (local-path, so the pod must share the node) and reaches RCON over the cluster network |
| Least-privilege RBAC | Role allows only `get`/`patch` on Deployment `minecraft`, `get`/`list` on pods, `get` on `pods/log` |
| Session cookie `HttpOnly`, `SameSite=Strict`, `Secure` in production; CSRF header `X-CSRF-Token` | The panel can edit server files and run console commands, so the login is treated as high value |
| File manager confined to `/data`; deletes go to `.panel-trash` | A path-traversal bug or a mistaken delete cannot leave the data volume or lose data at once |
| Login rate limit | Brute force protection on top of Access |
| **Cloudflare Tunnel**, not a port forward | Outbound-only: the panel needs no open port, and the existing Minecraft and website port forwards stay as they are |
| Cloudflare Access in front | The tunnel makes the panel public by name; Access adds a second login before the panel's own |
| `cloudflared` stays outside GitOps | Its token lives in a secret and the tunnel rarely changes; see [Open items](#open-items) |

Free-plan limit to remember: Cloudflare caps request bodies at about 100 MB, so very large uploads through the tunnel fail.

## Step 1 — Deploy the panel

Manifests are in `deploy/panel.yaml` (all names `mc-butter`): ServiceAccount, Role, RoleBinding, Deployment, Service (ClusterIP 8000), and NetworkPolicy `allow-panel-rcon`.

The `minecraft` namespace has default-deny ingress ([SRV-28](./SRV-28-Cilium-CNI-Migration-and-NetworkPolicy.md)), so two policies are needed: `allow-panel-rcon` lets the panel reach the server's RCON port 25575, and `allow-cloudflared-panel` lets `cloudflared` reach the panel on port 8000.

Secrets, created by hand and never committed (the gitops repository is public). Run on `<HOSTNAME>`:

```
kubectl -n minecraft create secret generic mc-butter \
  --from-literal=password="<PANEL_PASSWORD_12_PLUS_CHARS>" \
  --from-literal=secret-key="$(openssl rand -hex 32)"
```

| Secret | Keys | Used for |
|---|---|---|
| `mc-butter` | `password`, `secret-key` | Panel login password (at least 12 characters); cookie signing key (at least 32) |
| `minecraft-rcon` | `rcon-password` | Existing secret from the Minecraft chart; fallback RCON password |

Test before exposing it: on `<HOSTNAME>`, `kubectl -n minecraft port-forward deploy/mc-butter 8000:8000`, then open `http://localhost:8000` through an SSH tunnel to the node that runs the port-forward (the control plane, not a worker).

## Step 2 — Expose it with Cloudflare Tunnel

1. Cloudflare Zero Trust → Networks → Tunnels → create a **remotely managed** tunnel; copy the token (the string starting `eyJ`, not the whole `docker run` line).
2. On `<HOSTNAME>`:
   ```
   kubectl create namespace cloudflared
   kubectl -n cloudflared create secret generic tunnel-token --from-literal=token='<TUNNEL_TOKEN>'
   ```
3. Apply the `cloudflared` Deployment (image `cloudflare/cloudflared`, `TUNNEL_TOKEN` from the secret, `/ready` probe on metrics port 2000) and the NetworkPolicy `allow-cloudflared-panel`.
4. In the tunnel's **Published application routes**: hostname `panel.<DOMAIN>`, service URL `http://mc-butter.minecraft.svc.cluster.local:8000`.

The pod logs four registered connections when it works. Concepts and pros and cons: tunnel versus port forward.

| | Port forward | Tunnel |
|---|---|---|
| Router change | Open port per service | None |
| Home IP exposed | Yes | No |
| Works behind double NAT | No | Yes |
| Third party in path | No | Cloudflare |
| Raw TCP (Minecraft game port) | Yes | Not on the free plan |

Hence the Minecraft game port keeps its router port forward ([NET-09](../network/NET-09-Public-Port-Forwarding.md)); only the web panel uses the tunnel.

## Step 3 — Cloudflare Access

Zero Trust → Access → Applications → **Self-hosted**: domain `panel.<DOMAIN>`, identity provider **One-time PIN**, policy **Allow** with the owner's email. A visitor must enter a PIN emailed to an allowed address before the panel's own login appears.

## Step 4 — RCON password handling

The `itzg/minecraft` image writes a **new random RCON password into `server.properties` at every server start**, so a fixed password in a secret goes stale after any restart and the console fails with `RCON password rejected`.

The panel therefore reads the live password from `/data/server.properties` (`rcon.password=`, with Java properties escapes such as `\:` and `\=` decoded) on every console call, and falls back to the `RCON_PASSWORD` environment variable only if the file or key is missing. The panel is immune to server restarts and to the chart regenerating the secret.

## Step 5 — Wire it to GitOps

Same pattern as [SRV-14 Step 8](./SRV-14-CI-CD-GHCR.md#step-8--automatic-tag-update). Result:

```
git push ──→ mc-butter ──→ Actions: test, frontend, image ──→ GHCR  ghcr.io/mrsandwick/mc-butter:<COMMIT_SHA>
                                    └─ deploy job: edits the image line ──→ homelab-gitops/apps/mc-butter/panel.yaml
                                                                              │ ArgoCD polls ~3 min
                                                          Deployment mc-butter (minecraft) ←─┘
```

**Workflow.** `.github/workflows/build.yaml` has jobs `test` (pytest), `frontend` (lint, test, build), `image` (needs both; pushes to GHCR on push to `main`), and `deploy` (needs `image`). `deploy` checks out `homelab-gitops` over SSH with `GITOPS_DEPLOY_KEY`, replaces the line `image: ghcr.io/mrsandwick/mc-butter:…` in `apps/mc-butter/panel.yaml` with the new commit hash, checks the replacement with `grep -q`, and pushes as `github-actions[bot]`. If nothing changed, `git diff --cached --quiet` skips the commit.

**Deploy key.** On `<HOSTNAME>`:

```
ssh-keygen -t ed25519 -N "" -C mc-butter-ci -f ~/mc-butter-gitops-key
```

The `.pub` line (starts `ssh-ed25519`) goes to `homelab-gitops` → Settings → Deploy keys, **Allow write access** on. The private file's whole content (`-----BEGIN` to `-----END OPENSSH PRIVATE KEY-----`) goes to `mc-butter` → Settings → Secrets and variables → Actions as `GITOPS_DEPLOY_KEY`. Afterwards both key files are removed from the node: `shred -u ~/mc-butter-gitops-key ~/mc-butter-gitops-key.pub`.

**Manifest in gitops.** On `<HOSTNAME>`:

```
cd ~/mc-butter && git pull
git clone git@github-gitops:MrSandwick/homelab-gitops.git /tmp/gitops
mkdir -p /tmp/gitops/apps/mc-butter && cp deploy/panel.yaml /tmp/gitops/apps/mc-butter/panel.yaml
cd /tmp/gitops && git add apps/mc-butter && git commit -m "Add mc-butter panel" && git push
```

**ArgoCD Application** `~/k8s-manifests/mc-butter-app.yaml`, applied with `kubectl apply -f`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: mc-butter
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/MrSandwick/homelab-gitops.git
    targetRevision: main
    path: apps/mc-butter
  destination:
    server: https://kubernetes.default.svc
    namespace: minecraft
  syncPolicy:
    automated: {prune: true, selfHeal: true}
```

The panel was already running from a manual `kubectl apply`, so ArgoCD **adopted** the existing resources instead of recreating them.

| Setting | Effect |
|---|---|
| `selfHeal: true` | Manual edits (`kubectl edit`, `kubectl set env`) are reverted; change `deploy/panel.yaml` and the gitops copy instead |
| `prune: true` | A file deleted from `apps/mc-butter` deletes its resource from the cluster |
| Secrets | Not in git; `mc-butter` and `tunnel-token` stay hand-made |

## Servers and guest page

The panel now manages any number of servers, and a second Deployment shows a public, read-only status page. Planned servers: Paper (release `minecraft`, [SRV-29](./SRV-29-Minecraft-Server.md)) and Fabric (release `minecraft-fabric`).

### Servers

The list is `servers.json` in ConfigMap `mc-butter-servers`: name, label, type, public address, data folder, RCON Service, Deployment, pod selector and game Service for each. It is checked at start and holds no secrets. The panel chooses a server with `?server=<name>`; each request can reach only that server's volume, RCON and Deployment.

| Change | Detail |
|---|---|
| Pod selector | `app=<release>`. `app.kubernetes.io/name=minecraft` is on both servers, so it no longer identifies one |
| Volumes | `minecraft-datadir` at `/data`, `minecraft-fabric-datadir` at `/data-fabric` |
| RBAC | `resourceNames: [minecraft, minecraft-fabric]` |
| RCON password | Read from each server's `server.properties`; the shared `RCON_PASSWORD` variable is gone |

Both volumes are `local-path` and `ReadWriteOnce`, so the panel and guest pods must run on the node of each server pod. There is one worker, so this holds; a second worker would break it.

### Guest page

| Item | Value |
|---|---|
| Deployment and Service | `mc-butter-guest`, same image with `GUEST_ONLY=true` |
| Hostname | `status.<DOMAIN>`, tunnel route to `http://mc-butter-guest.minecraft.svc.cluster.local:8000`, **no Access application** |
| Serves | `/guest`, `/assets`, `/healthz`, `/api/public/servers`; `/` redirects to `/guest`; all else 404 |
| Data | Server List Ping of the game Service; `fabric.mod.json` from the Fabric server's mod jars |
| Caching | Ping 12 s, mod list 5 minutes |
| Mounts | Only the Fabric volume's `mods` folder, read-only. No world, no `server.properties`, no secrets, no service account token |

A separate Deployment was chosen over an Access bypass for some paths of the panel: a mistake in a bypass rule would expose the admin API, while this pod has no admin route at all.

### New policies

| Policy | Allows |
|---|---|
| `allow-butter-status-ping` | Pods `mc-butter` and `mc-butter-guest` to TCP 25565 on the server pods. `allow-game-port` uses `ipBlock`, which in Cilium does not match pods |
| `allow-cloudflared-guest` | `cloudflared` to the guest pod on TCP 8000 |

### Rollout order

1. Install the Fabric server, then check `kubectl -n minecraft get deploy,svc,pvc` and `get pods --show-labels` against the names above. The panel pod cannot start before `minecraft-fabric-datadir` exists, and ArgoCD applies the manifest on its own.
2. Merge the `mc-butter` change and wait for the `deploy` job.
3. Merge the `homelab-gitops` change, then re-run the `deploy` job so that both Deployments get the new image.
4. Add the `status.<DOMAIN>` route to the tunnel, without Access. Optionally add a Cloudflare rate-limiting rule.

### Checks after rollout

- ⬜ Switch servers in the panel and send `list` on each.
- ⬜ The guest page shows both servers with correct players, mods and version.
- ⬜ `https://status.<DOMAIN>/api/login`, `/api/status` and `/console` return 404.
- ⬜ `https://panel.<DOMAIN>` still asks for the Access PIN.

## Verification

| Check | Result |
|---|---|
| Panel login over the tunnel, Access PIN first | Works |
| Console command `hi` | Server answers `Unknown or incomplete command`, so RCON authenticates |
| Console `say <message>` | Broadcast in game as `[Server]` |
| Test suite | 87 passed in CI |
| `kubectl -n argocd get application mc-butter` | `Synced` / `Healthy` |
| Re-run of the `deploy` job | Green; image tag in `homelab-gitops` updated |

Check what runs, on `<HOSTNAME>`:

```
kubectl -n minecraft get deploy mc-butter -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
kubectl -n argocd get application mc-butter -o jsonpath='{.status.sync.status} {.status.health.status} {.status.sync.revision}{"\n"}'
```

## Open items

- ⬜ **End-to-end change not yet exercised.** Push a trivial change to `mc-butter` and confirm the new tag reaches the pod with no manual command.
- ⬜ **`cloudflared` and `allow-cloudflared-panel` are not in GitOps.** Export the live manifests (`kubectl get … -o yaml`, strip status and generated fields) into `apps/cloudflared` before adding an Application.
- ⬜ **Cloudflare gate from outside the home network** (phone on mobile data) not yet checked.
- ⬜ **Confirm `COOKIE_SECURE=true` on the running Deployment.**
- ⬜ **AuthMe `maxRegPerIp`** is 1 by default, so two players behind one IP cannot both register; raise it in `/data/plugins/AuthMe/config.yml`.
- ⬜ **World backup** declined for now; the Fabric world will need one too.
- ⬜ **Fabric server not installed yet**; no probe or alert for it.
- ⬜ **Router port forward** for TCP 25566 to the Fabric server.
- ⬜ **Paper version floats on `LATEST`**; pin it in the chart values.

## Files

| File | Location | Contents |
|---|---|---|
| `deploy/panel.yaml` | `mc-butter` repository | Panel manifests |
| `.github/workflows/build.yaml` | `mc-butter` repository | Test, build, push, deploy |
| `apps/mc-butter/panel.yaml` | `homelab-gitops` repository | Copy of the manifest; image line maintained by the `deploy` job |
| `mc-butter-app.yaml` | `~/k8s-manifests/` on `<HOSTNAME>` | ArgoCD Application |
| `app/config.py` | `mc-butter` repository | Settings and live RCON password lookup |
| Secrets `mc-butter`, `minecraft-rcon` | Namespace `minecraft` | Panel login, cookie key, RCON fallback |
| Secret `tunnel-token` | Namespace `cloudflared` | Tunnel token |
| `GITOPS_DEPLOY_KEY` | Actions secret in `mc-butter` | Write key for `homelab-gitops` |

## Related

- [SRV-30-TRBL](../troubleshooting/SRV-30-TRBL-MC-Butter-Panel.md) — troubleshooting for this doc
- [Minecraft Server](./SRV-29-Minecraft-Server.md) — the server the panel manages
- [CI/CD with GitHub Actions and GHCR](./SRV-14-CI-CD-GHCR.md) — the pattern reused for the `deploy` job
- [ArgoCD and GitOps](./SRV-13-ArgoCD-GitOps.md) — the GitOps loop
- [Cilium and NetworkPolicy](./SRV-28-Cilium-CNI-Migration-and-NetworkPolicy.md) — why two allow-policies are needed
- [Public Port Forwarding](../network/NET-09-Public-Port-Forwarding.md) — the Minecraft port forward that stays

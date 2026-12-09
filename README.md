# Homelab — Documentation

Welcome. This is how I built a small Kubernetes cluster and a segmented network at home, and what broke along the way.

**New here?** Start with the [architecture](#architecture-at-a-glance), then the [server](server/SRV-README.md) or [network](network/NET-README.md) guide. The manifests that run the cluster are in [homelab-gitops](https://github.com/MrSandwick/homelab-gitops).

A home lab built end to end and documented as it was built: a **Kubernetes server** (`kubeadm` cluster on two mini-PCs) behind a **segmented, RADIUS-authenticated network** (VLANs, WPA2-Enterprise Wi-Fi, per-VLAN isolation).

The docs record *what was done and why* — decisions and rejected alternatives, the exact commands run, and the real problems hit along the way (not just the happy path). The problems are kept apart from the procedure: each numbered doc records what works, and its `TRBL` companion records what went wrong on the way there.

## How this repository is organised

The project has two layers, each documented in its own folder, plus one folder for troubleshooting. Every file name carries its layer prefix, so no two documents in the repository share a name or a number:

| Folder | Prefix | Layer | Start here |
|---|---|---|---|
| [`server/`](server/) | `SRV-` | Hardware, OS, Docker, Kubernetes cluster | [SRV-README](server/SRV-README.md) |
| [`network/`](network/) | `NET-` | ISP uplink, VLANs, router/switch/AP, FreeRADIUS, monitoring | [NET-README](network/NET-README.md) |
| [`troubleshooting/`](troubleshooting/) | `SRV-nn-TRBL-`, `NET-nn-TRBL-` | Incidents hit in either layer: symptom, root cause, fix | Linked from each doc |

Numbers are only meaningful *within* a layer (`SRV-03` is the third server doc, `NET-03` the third network doc) — the prefix is what identifies the document.

A `TRBL` tag after the number marks a troubleshooting file, kept in `troubleshooting/`: `troubleshooting/SRV-08-TRBL-Helm-Observability-Ingress.md` holds the incidents (symptom, root cause, fix) hit while doing the work in `server/SRV-08-Helm-Observability-Ingress.md`. Docs with no incidents have no `TRBL` file.

## Architecture at a glance

```
Internet
   |
ISP gateway (5G Home Internet, own NAT)          network/
   |
TP-Link ER605 router  (VLANs, DHCP, firewall)    network/
   |
TP-Link TL-SG108E switch  (802.1Q trunk)         network/
   |
   +-- EAP610 access point -- Users SSID  (VLAN 10, WPA-Personal)     network/
   |                      \-- Admin SSID  (VLAN 20, WPA2-Enterprise)  network/
   |
   +-- Admin VLAN 20 -- GMKtec M8 (Kubernetes control plane + FreeRADIUS)   server/ + network/
                     +-- Dell OptiPlex 7050 (Kubernetes worker)             server/
                     \-- Acer Nitro laptop (Kubernetes worker, NVIDIA GPU)   server/
```

```
LAN traffic into the cluster:
<INGRESS_IP> (MetalLB) -> Envoy Gateway -> Grafana (path: /)
                                        -> my-site (path: /site)
                                        -> ArgoCD (path: /argocd)
                                        -> [future services]
```

The FreeRADIUS server that authenticates Wi-Fi clients in `network/` runs on the same physical machine as the Kubernetes control plane in `server/`.

## Documentation

### Server — Kubernetes cluster

| Doc | Covers | Troubleshooting |
|---|---|---|
| [SRV-00 Project Overview](server/SRV-00-Project-Overview.md) | Goals, target workloads, key decisions, status | — |
| [SRV-01 Hardware Selection](server/SRV-01-Hardware-Selection.md) | Options compared, GMKtec M8 + OptiPlex 7050 | — |
| [SRV-02 OS Installation](server/SRV-02-OS-Installation.md) | Ubuntu Server 26.04 LTS, LVM layout | — |
| [SRV-03 Network Configuration](server/SRV-03-Network-Configuration.md) | Static IP with netplan, subnet-mismatch troubleshooting | [SRV-03-TRBL](troubleshooting/SRV-03-TRBL-Network-Configuration.md) |
| [SRV-04 Docker Installation](server/SRV-04-Docker-Installation.md) | Docker for local image builds | — |
| [SRV-05 Kubernetes Installation](server/SRV-05-Kubernetes-Installation.md) | containerd, `kubeadm init`, Flannel, first workload | [SRV-05-TRBL](troubleshooting/SRV-05-TRBL-Kubernetes-Installation.md) |
| [SRV-06 Second Node Setup](server/SRV-06-Second-Node-Setup.md) | OptiPlex worker node preparation | [SRV-06-TRBL](troubleshooting/SRV-06-TRBL-Second-Node-Setup.md) |
| [SRV-07 Cluster Verification](server/SRV-07-Cluster-Verification.md) | Live-state check against the docs; LVM fixed on the control plane; DNS fix corrected | — |
| [SRV-08 Helm, Observability, and Ingress](server/SRV-08-Helm-Observability-Ingress.md) | Helm, kube-prometheus-stack, ingress-nginx + MetalLB | [SRV-08-TRBL](troubleshooting/SRV-08-TRBL-Helm-Observability-Ingress.md) |
| [SRV-09 Ansible Node Provisioning](server/SRV-09-Ansible-Node-Provisioning.md) | Ansible control node, idempotency demo, sudo-rs incompatibility fix, trimmed production-safe playbook | [SRV-09-TRBL](troubleshooting/SRV-09-TRBL-Ansible-Node-Provisioning.md) |
| [SRV-10 First Real Workload](server/SRV-10-First-Real-Workload.md) | First application workload (static site) deployed via Ingress, scheduled onto the worker node | [SRV-10-TRBL](troubleshooting/SRV-10-TRBL-First-Real-Workload.md) |
| [SRV-11 Node Profile — GPU Laptop Worker](server/SRV-11-GPU-Laptop-Node-Profile.md) | The repurposed laptop node and its daily-driver trade-offs | — |
| [SRV-12 GPU Node Setup](server/SRV-12-GPU-Node-Setup.md) | NVIDIA Container Toolkit, containerd runtime, Device Plugin | [SRV-12-TRBL](troubleshooting/SRV-12-TRBL-GPU-Node-Setup.md) |
| [SRV-13 ArgoCD and GitOps](server/SRV-13-ArgoCD-GitOps.md) | ArgoCD under `/argocd`, `homelab-gitops` repository, automated sync for `my-site` | [SRV-13-TRBL](troubleshooting/SRV-13-TRBL-ArgoCD-GitOps.md) |
| [SRV-14 CI/CD with GitHub Actions and GHCR](server/SRV-14-CI-CD-GHCR.md) | `my-site` repository, build workflow, image published to GHCR, cluster switched to the registry image, SSH deploy keys, automatic tag update in `homelab-gitops` | [SRV-14-TRBL](troubleshooting/SRV-14-TRBL-CI-CD-GHCR.md) |
| [SRV-15 Persistent Storage](server/SRV-15-Persistent-Storage.md) | `local-path-provisioner` and a default StorageClass; Grafana and Prometheus on persistent volumes | — |
| [SRV-16 Logging and Alerting](server/SRV-16-Logging-and-Alerting.md) | Loki and Grafana Alloy for pod logs, Loki in Grafana, Alertmanager routing to Slack | [SRV-16-TRBL](troubleshooting/SRV-16-TRBL-Logging-and-Alerting.md) |
| [SRV-17 Dedicated GPU Node](server/SRV-17-Dedicated-GPU-Node.md) | The laptop reserved for GPU/AI workloads with a node label, a taint and a namespace quota; no workload yet | [SRV-17-TRBL](troubleshooting/SRV-17-TRBL-Dedicated-GPU-Node.md) |
| [SRV-18 Backups and Platform Config](server/SRV-18-Backups-and-Platform-Config.md) | Nightly backup of etcd, certificates, Helm values and Grafana data, mirrored to the worker; Helm values in Git; Alertmanager volume; control-plane metrics settings in `kubeadm-config` | — |
| [SRV-19 Cluster Upgrade 1.31 → 1.33](server/SRV-19-Cluster-Upgrade.md) | Restore test of the etcd snapshot, then `kubeadm` upgrade of the control plane and the worker through 1.32 to 1.33; the laptop later with an Ansible playbook (`upgrade-k8s.yml`) | [SRV-19-TRBL](troubleshooting/SRV-19-TRBL-Cluster-Upgrade.md) |
| [SRV-20 Gateway API with Envoy Gateway](server/SRV-20-Gateway-API-Envoy-Gateway.md) | The retired ingress-nginx replaced by Envoy Gateway: parallel install, `Gateway` and `HTTPRoute` objects in Git, switch of the entry address | — |
| [SRV-21 Kafka with Strimzi and a Log Pipeline](server/SRV-21-Kafka-Strimzi-Log-Pipeline.md) | Single-broker Kafka (KRaft) under the Strimzi operator with metrics and dashboards; pod logs routed Alloy → Kafka → Alloy → Loki with unchanged labels; Loki outage test without loss | [SRV-21-TRBL](troubleshooting/SRV-21-TRBL-Kafka-Log-Pipeline.md) |
| [SRV-22 Alerting Reliability](server/SRV-22-Alerting-Reliability.md) | Dead man's switch on the control plane (API, nodes, `Watchdog`), Slack messages with the cluster name and location, backup script that degrades instead of aborting and reports problems | — |
| [SRV-23 Public Gateway and HTTPS](server/SRV-23-Public-Gateway-and-HTTPS.md) | A second, internet-facing Gateway on its own MetalLB address (never the LAN one), cert-manager with Let's Encrypt (HTTP-01), HTTPS listeners, DNS-only records at Cloudflare | [SRV-23-TRBL](troubleshooting/SRV-23-TRBL-Public-Gateway-and-HTTPS.md) |
| [SRV-24 Portfolio Hosting](server/SRV-24-Portfolio-Hosting.md) | The portfolio (React site, Express API, MongoDB) moved from Firebase and Atlas into the cluster: images built by GitHub Actions, rolled out by ArgoCD, data imported, contact messages stored | [SRV-24-TRBL](troubleshooting/SRV-24-TRBL-Portfolio-Hosting.md) |
| [SRV-25 Public Site Operations](server/SRV-25-Public-Site-Operations.md) | DNS updater for the changing public address, probe and alerts for the public site, per-visitor rate limit, database in the nightly backup | [SRV-25-TRBL](troubleshooting/SRV-25-TRBL-Public-Site-Operations.md) |
| [SRV-26 Suricata IDS](server/SRV-26-Suricata-IDS.md) | Intrusion detection on the mirror port; some checks still open | [SRV-26-TRBL](troubleshooting/SRV-26-TRBL-Suricata-IDS.md) |
| [SRV-27 AI Alert Triage](server/SRV-27-AI-Alert-Triage.md) | Daily report on Suricata alerts from a local LLM on the GPU laptop | [SRV-27-TRBL](troubleshooting/SRV-27-TRBL-AI-Alert-Triage.md) |
| [SRV-28 Cilium CNI Migration and NetworkPolicy](server/SRV-28-Cilium-CNI-Migration-and-NetworkPolicy.md) | The pod network moved from Flannel to Cilium node by node on the live cluster; NetworkPolicy now enforced (tested), Hubble for live traffic flows, default-deny plus three allow rules for the public portfolio namespace | [SRV-28-TRBL](troubleshooting/SRV-28-TRBL-Cilium-and-NetworkPolicy.md) |
| [SRV-29 Minecraft Server](server/SRV-29-Minecraft-Server.md) | Paper server for friends at `mc.<DOMAIN>`: offline mode with AuthMe (register once, 30-day sessions), whitelist, own MetalLB address, default-deny namespace with only the game port, port forwards on both routers, TCP probe and Slack alert; no world backup yet | [SRV-29-TRBL](troubleshooting/SRV-29-TRBL-Minecraft-Server.md) |
| [SRV-30 MC Butter: Minecraft Web Panel, Tunnel, and GitOps](server/SRV-30-MC-Butter-Panel.md) | FastAPI + React panel (status, console, players, files) in the cluster; Cloudflare Tunnel with Access instead of a port forward; live RCON password read from `server.properties`; deployed by ArgoCD with the image tag updated by CI | [SRV-30-TRBL](troubleshooting/SRV-30-TRBL-MC-Butter-Panel.md) |

### Network — VLANs and RADIUS

| Doc | Covers | Troubleshooting |
|---|---|---|
| [NET-00 Project Overview](network/NET-00-Project-Overview.md) | Goals, requirements, key decisions, status | — |
| [NET-01 Hardware Selection](network/NET-01-Hardware-Selection.md) | ER605, TL-SG108E, EAP610 | — |
| [NET-02 Internet Uplink](network/NET-02-Internet-Uplink.md) | Double NAT behind the ISP gateway | — |
| [NET-03 VLAN Design and Switch Configuration](network/NET-03-VLAN-Design-and-Switch-Configuration.md) | VLAN plan, trunking, PVID troubleshooting | [NET-03-TRBL](troubleshooting/NET-03-TRBL-VLAN-Design-and-Switch-Configuration.md) |
| [NET-04 Router Configuration](network/NET-04-Router-Configuration.md) | ER605, Omada controller adoption | [NET-04-TRBL](troubleshooting/NET-04-TRBL-Router-Configuration.md) |
| [NET-05 FreeRADIUS Installation](network/NET-05-FreeRADIUS-Installation.md) | MAC-based RADIUS users, EAP troubleshooting | [NET-05-TRBL](troubleshooting/NET-05-TRBL-FreeRADIUS-Installation.md) |
| [NET-06 Wireless / RADIUS Integration](network/NET-06-Wireless-RADIUS-Integration.md) | Admin and Users SSIDs | — |
| [NET-07 Access Control and Isolation](network/NET-07-Access-Control-and-Isolation.md) | Network isolation, planned ACLs | [NET-07-TRBL](troubleshooting/NET-07-TRBL-Access-Control-and-Isolation.md) |
| [NET-08 Traffic Monitoring](network/NET-08-Monitoring.md) | Port mirroring, ntopng | [NET-08-TRBL](troubleshooting/NET-08-TRBL-Monitoring.md) |
| [NET-09 Public Port Forwarding](network/NET-09-Public-Port-Forwarding.md) | TCP 80 and 443 forwarded through the ISP gateway and the ER605 to the public Gateway; remote administration, DMZ and UPnP off; tested from cellular data | [NET-09-TRBL](troubleshooting/NET-09-TRBL-Public-Port-Forwarding.md) |
| [NET-10 DMZ VLAN Plan](network/NET-10-DMZ-VLAN-Plan.md) | A DMZ for the public site; planned, not applied | — |

## Stack

- **Server:** GMKtec M8 (Ryzen 7 PRO 6650H, 16 GB) control plane; Dell OptiPlex 7050 Micro (i7-6700T, 16 GB) and an Acer Nitro laptop (i5-11400H, RTX 3050 Ti Mobile) as workers; Ubuntu Server 26.04 LTS; containerd; Kubernetes via `kubeadm` with Cilium (migrated from Flannel; Hubble for traffic flows); Helm; `kube-prometheus-stack` (Prometheus, Grafana, Alertmanager, node-exporter); Envoy Gateway (Gateway API) + MetalLB; Ansible for node provisioning; ArgoCD (GitOps); GitHub Actions + GHCR (image build and registry); `local-path-provisioner` (persistent volumes); Loki + Grafana Alloy (logs); Apache Kafka with Strimzi (event streaming, log buffer); Alertmanager → Slack (notifications); cert-manager + Let's Encrypt (public HTTPS); MongoDB and the portfolio site (nginx, Express); a blackbox exporter for the public site; a CronJob that keeps the DNS record on the current public address
- **Network:** 5G Home Internet gateway (double NAT); TP-Link Omada ER605 router, TL-SG108E switch, EAP610 Wi-Fi 6 access point; FreeRADIUS on the server

## Status

| Layer | Working | In progress / planned |
|---|---|---|
| Server | Three-node cluster, all `Ready` (control plane + two workers, one with an NVIDIA GPU usable by pods), Cilium CNI healthy (migrated from Flannel, `NetworkPolicy` enforced), workload scheduling verified on the worker, Helm, `kube-prometheus-stack` monitoring both nodes, Grafana reachable on the LAN via Envoy Gateway (Gateway API) + MetalLB, Ansible-based node provisioning verified idempotent on both nodes, first application workload (static site at `/site`) running on the worker, ArgoCD at `/argocd` syncing `my-site` from the `homelab-gitops` repository (automated sync, prune, self-heal verified), `my-site` built in GitHub Actions, published to GHCR, and rolled out by ArgoCD through an automatic tag commit to `homelab-gitops`, SSH deploy keys for git access, Grafana and Prometheus on persistent volumes, ArgoCD admin password changed, pod logs collected by Grafana Alloy into Loki and queryable in Grafana, Alertmanager sending `warning`/`critical` alerts to Slack, alert rules for `my-site` kept in `homelab-gitops`, nightly backups of the cluster state mirrored to the worker, Helm values stored in `homelab-gitops`, Alertmanager on a persistent volume, the cluster upgraded from Kubernetes 1.31 to 1.33 on all three nodes (the laptop through an Ansible upgrade playbook), traffic entry moved from ingress-nginx to Envoy Gateway, Kafka (Strimzi, KRaft) with metrics and dashboards, pod logs carried to Loki through a Kafka topic, a dead man's switch for the alerting pipeline, readable Slack alerts with the cluster name, a backup script that reports partial and failed runs and includes the portfolio database, a public Gateway with Let's Encrypt certificates serving the portfolio site (React, Express, MongoDB) from the cluster, an automatic DNS updater, public-site alerts and a per-visitor rate limit, ingress policies for the public portfolio namespace (default deny plus gateway → web → api → mongo), Slack alert repeats limited by severity, a Minecraft server (Paper, AuthMe) reachable from the internet with a reachability alert; the laptop node is reserved for GPU/AI workloads through a taint and a quota (no workload yet) and stays out of the Ansible inventory by decision | restore test of the Mongo dump; no off-site copy of the backups, by decision (everything stays in the house); Minecraft world backup; additional workloads (Nextcloud, etc.) last |
| Network | Double-NAT uplink with TCP 80/443 forwarded to the public Gateway, VLANs 10/20, Users/Admin isolation, management ACLs, ntopng traffic monitoring — all verified | WPA2-Enterprise SSID to be recreated after an AP factory reset; login-free MAC-based auth; IDS/IPS |

Each layer's overview ([SRV-00](server/SRV-00-Project-Overview.md), [NET-00](network/NET-00-Project-Overview.md)) has the full status list.

## A note on placeholders

IP addresses, MAC addresses, hostnames, secrets, and Wi-Fi passwords are replaced with placeholder tokens like `<SERVER_IP>` throughout these docs. See [`.env.example`](.env.example) for the full list. Real values are kept locally in a gitignored `.env` file and are never committed.

## License

[MIT](LICENSE)

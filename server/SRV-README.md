# Server & Kubernetes Build Log

A chronological, technical log of building a home Kubernetes lab from scratch: hardware selection, OS install, networking, container runtime, and cluster bootstrap via `kubeadm`.

This section documents *what was done and why* — decisions made, exact commands run, and problems encountered along the way.

Each numbered doc records the working procedure. The problems hit along the way — symptom, root cause, fix — are kept in a companion file with the same number and a `TRBL` tag in the [`troubleshooting/`](../troubleshooting/) folder (`troubleshooting/SRV-13-TRBL-ArgoCD-GitOps.md` for `SRV-13-ArgoCD-GitOps.md`), linked from the doc it belongs to.

## Contents

1. See [Project Overview](./SRV-00-Project-Overview.md)
2. See [Hardware Selection](./SRV-01-Hardware-Selection.md)
3. See [OS Installation](./SRV-02-OS-Installation.md)
4. See [Network Configuration](./SRV-03-Network-Configuration.md)
5. See [Docker Installation](./SRV-04-Docker-Installation.md)
6. See [Kubernetes Installation](./SRV-05-Kubernetes-Installation.md)
7. See [Second Node Setup](./SRV-06-Second-Node-Setup.md)
8. See [Cluster Verification](./SRV-07-Cluster-Verification.md)
9. See [Helm, Observability, and Ingress](./SRV-08-Helm-Observability-Ingress.md)
10. See [Ansible Node Provisioning](./SRV-09-Ansible-Node-Provisioning.md)
11. See [First Real Workload](./SRV-10-First-Real-Workload.md)
12. See [Node Profile — GPU Laptop Worker](./SRV-11-GPU-Laptop-Node-Profile.md)
13. See [GPU Node Setup](./SRV-12-GPU-Node-Setup.md)
14. See [ArgoCD and GitOps](./SRV-13-ArgoCD-GitOps.md)
15. See [CI/CD with GitHub Actions and GHCR](./SRV-14-CI-CD-GHCR.md)
16. See [Persistent Storage](./SRV-15-Persistent-Storage.md)
17. See [Logging and Alerting](./SRV-16-Logging-and-Alerting.md)
18. See [Dedicated GPU Node](./SRV-17-Dedicated-GPU-Node.md)
19. See [Backups and Platform Config](./SRV-18-Backups-and-Platform-Config.md)
20. See [Cluster Upgrade 1.31 → 1.33](./SRV-19-Cluster-Upgrade.md)
21. See [Gateway API with Envoy Gateway](./SRV-20-Gateway-API-Envoy-Gateway.md)
22. See [Kafka with Strimzi and a Log Pipeline](./SRV-21-Kafka-Strimzi-Log-Pipeline.md)
23. See [Alerting Reliability](./SRV-22-Alerting-Reliability.md)
24. See [Public Gateway and HTTPS](./SRV-23-Public-Gateway-and-HTTPS.md)
25. See [Portfolio Hosting](./SRV-24-Portfolio-Hosting.md)
26. See [Public Site Operations](./SRV-25-Public-Site-Operations.md)
27. See [Suricata IDS](./SRV-26-Suricata-IDS.md)
28. See [AI Alert Triage](./SRV-27-AI-Alert-Triage.md)
29. See [Cilium CNI Migration and NetworkPolicy](./SRV-28-Cilium-CNI-Migration-and-NetworkPolicy.md)
30. See [Minecraft Server](./SRV-29-Minecraft-Server.md)
31. See [MC Butter: Minecraft Web Panel, Tunnel, and GitOps](./SRV-30-MC-Butter-Panel.md)

Troubleshooting files:

- [SRV-03-TRBL](../troubleshooting/SRV-03-TRBL-Network-Configuration.md) — IP lost on reboot, subnet mismatch, ISP blocking public DNS resolvers
- [SRV-05-TRBL](../troubleshooting/SRV-05-TRBL-Kubernetes-Installation.md) — `conntrack` preflight, Flannel crash loop, pod `Pending` on the taint, `port-forward`
- [SRV-06-TRBL](../troubleshooting/SRV-06-TRBL-Second-Node-Setup.md) — no IPv4 address, `kubeadm init` run instead of `join`
- [SRV-08-TRBL](../troubleshooting/SRV-08-TRBL-Helm-Observability-Ingress.md) — Helm script DNS failure, interrupted `helm install`
- [SRV-09-TRBL](../troubleshooting/SRV-09-TRBL-Ansible-Node-Provisioning.md) — SSH host-key and auth failures, `sudo-rs`
- [SRV-10-TRBL](../troubleshooting/SRV-10-TRBL-First-Real-Workload.md) — first deployment pinned to the control plane
- [SRV-12-TRBL](../troubleshooting/SRV-12-TRBL-GPU-Node-Setup.md) — empty `nvidia-ctk` config, Device Plugin crash loops
- [SRV-13-TRBL](../troubleshooting/SRV-13-TRBL-ArgoCD-GitOps.md) — pods on an unexpected node, GitHub push failures
- [SRV-14-TRBL](../troubleshooting/SRV-14-TRBL-CI-CD-GHCR.md) — same directory on two nodes, token scope, missing git identity, empty image tag breaking the manifest
- [SRV-16-TRBL](../troubleshooting/SRV-16-TRBL-Logging-and-Alerting.md) — log collector warnings for the offline laptop node, renamed Slack dialog, false `etcdMembersDown` from unreachable control-plane metrics
- [SRV-17-TRBL](../troubleshooting/SRV-17-TRBL-Dedicated-GPU-Node.md) — DaemonSet alerts after tainting the laptop node
- [SRV-19-TRBL](../troubleshooting/SRV-19-TRBL-Cluster-Upgrade.md) — `upgrade apply` on the wrong node, API server pause after the kubelet restart, temporary `down` targets
- [SRV-21-TRBL](../troubleshooting/SRV-21-TRBL-Kafka-Log-Pipeline.md) — Alloy config field renamed, logs without labels through Loki's OTLP endpoint, Kafka not holding the backlog, a misleading per-minute count, `timestamp too old` from Loki
- [SRV-23-TRBL](../troubleshooting/SRV-23-TRBL-Public-Gateway-and-HTTPS.md) — MetalLB pool name assumed, a Gateway change that never arrived, Cloudflare error 525, personal data in a public repository
- [SRV-24-TRBL](../troubleshooting/SRV-24-TRBL-Portfolio-Hosting.md) — garbled paste, image tag overwritten by a stale copy, ArgoCD `OutOfSync` from defaulted fields, an Atlas cluster that no longer existed
- [SRV-25-TRBL](../troubleshooting/SRV-25-TRBL-Public-Site-Operations.md) — CronJob not yet synced, no `wget` in the Prometheus image, rules not loaded yet
- [SRV-26-TRBL](../troubleshooting/SRV-26-TRBL-Suricata-IDS.md) — BPF filter rejecting every packet, decoder alerts from link-layer frames, logrotate permissions
- [SRV-27-TRBL](../troubleshooting/SRV-27-TRBL-AI-Alert-Triage.md) — models corrupting numbers, missing rows, an empty report reported as success
- [SRV-28-TRBL](../troubleshooting/SRV-28-TRBL-Cilium-and-NetworkPolicy.md) — backup script run without root, broker missing after the worker drain, no output from a test pod on a fresh node, reboot blocked by a desktop session, CoreDNS on the drained node, a MetalLB pod restarting after the API reboot
- [SRV-29-TRBL](../troubleshooting/SRV-29-TRBL-Minecraft-Server.md) — comma in a `--set` list, schema wanting a boolean, the image stopping on whitelist names without a paid account, `rcon-cli` before the server is ready
- [SRV-30-TRBL](../troubleshooting/SRV-30-TRBL-MC-Butter-Panel.md) — GHCR push denied, port-forward on the wrong node, tunnel token pasted wrongly, RCON password rejected after restarts, placeholder left in the image line, mistyped Application name

## Stack

- **Hardware:** GMKtec M8 (Ryzen 7 PRO 6650H, 16GB LPDDR5) as control-plane node; Dell OptiPlex 7050 Micro (i7-6700T, 16GB DDR4) and an Acer Nitro AN515-57 laptop (i5-11400H, RTX 3050 Ti Mobile) as worker nodes
- **OS:** Ubuntu Server 26.04 LTS on the two purchased nodes; Ubuntu 26.04 Desktop on the laptop worker
- **GPU:** NVIDIA Container Toolkit + Device Plugin on the laptop worker, exposing `nvidia.com/gpu` to pods
- **Container runtime:** containerd (CRI-compliant, used directly by Kubernetes)
- **Orchestration:** Kubernetes 1.33 via `kubeadm` (not a lightweight distribution — chosen deliberately for closer-to-production setup experience)
- **Pod network:** Cilium (migrated from Flannel, [SRV-28](./SRV-28-Cilium-CNI-Migration-and-NetworkPolicy.md)): VXLAN, `NetworkPolicy` enforced in eBPF, Hubble for live traffic flows
- **Package management:** Helm
- **Observability:** `kube-prometheus-stack` (Prometheus, Grafana, Alertmanager, node-exporter, kube-state-metrics)
- **Ingress / bare-metal LoadBalancer:** Envoy Gateway (Gateway API) + MetalLB; replaced the retired ingress-nginx
- **Configuration management:** Ansible (control node on the primary node; provisions base packages, kernel modules/sysctl, and Kubernetes package installation — deliberately scoped to exclude DNS and containerd-config management to avoid conflicting with the live, manually-verified configuration in those areas)
- **GitOps:** ArgoCD, syncing from a public `homelab-gitops` repository
- **CI / registry:** GitHub Actions builds the `my-site` image on every push, publishes it to GHCR, and commits the new commit-hash tag to `homelab-gitops`; ArgoCD rolls it out. Git access from the nodes and the workflow uses per-repository SSH deploy keys
- **Storage:** `local-path-provisioner` (default StorageClass); Grafana and Prometheus on persistent volumes
- **Event streaming:** Apache Kafka 4.3 (KRaft, single broker) run by the Strimzi operator, with metrics and dashboards in Prometheus/Grafana
- **Logging and alerting:** Loki (monolithic, filesystem storage) and Grafana Alloy for pod logs, carried through a Kafka topic (Alloy producer → Kafka → Alloy consumer → Loki); Alertmanager routing `warning`/`critical` alerts to Slack (messages name the cluster), on its own persistent volume; a dead man's switch on the control plane reports when the alerting pipeline, the API server or a node is down
- **IDS:** Suricata 8 in Docker (AF_PACKET) on the switch mirror port, Emerging Threats Open ruleset, logs rotated daily
- **Local LLM:** Ollama on the GPU laptop node (RTX 3050 Ti, 4 GB VRAM), model `gemma3:4b`, used only to narrate pre-computed IDS findings
- **Backups:** nightly cron job on the control plane (etcd snapshot, certificates, Helm values, Grafana data), mirrored to the worker; partial or failed runs are reported to Slack; Helm values also stored in `homelab-gitops/platform/`

Layer-by-layer overview of the stack: [Guide: The Stack](https://github.com/MrSandwick/OVault/blob/main/homelab-docs/homelab-guides/server/Guide-Stack.md) (companion Guides repository).

## A note on placeholders

Network details (IP addresses, MAC addresses, hostname) are replaced with placeholder tokens like `<SERVER_IP>` throughout these docs. See `.env.example` for the full list of placeholders used. Real values are kept locally in a gitignored `.env` file and are never committed.

## Companion repository

Conceptual explanations of the technologies used here (Kubernetes vs k3s, Docker vs containerd, Linux fundamentals, network security, etc.) live in a separate, access-controlled repository: [OVault → homelab-docs/homelab-guides](https://github.com/MrSandwick/OVault/tree/main/homelab-docs/homelab-guides), under `server/`. Individual entries above link out to the relevant guide where useful. That repo is shared with trusted collaborators rather than being fully public.

## Status

🟢 The cluster is now three nodes, all `Ready` (`kubeadm`, containerd, pod network healthy on each, Flannel at first and [Cilium](./SRV-28-Cilium-CNI-Migration-and-NetworkPolicy.md) since the migration): the GMKtec M8 control plane, the Dell OptiPlex 7050 Micro worker, and a repurposed Acer Nitro laptop worker. A test workload was deployed on a worker node and verified reachable. See [Second Node Setup](./SRV-06-Second-Node-Setup.md) for the full join process ([SRV-06-TRBL](../troubleshooting/SRV-06-TRBL-Second-Node-Setup.md) for the `kubeadm init`-vs-`join` mistake and recovery). The laptop's GPU (NVIDIA RTX 3050 Ti Mobile) is fully usable by pods — see [GPU Node Setup](./SRV-12-GPU-Node-Setup.md). A Suricata sensor runs continuously on the control plane's mirror NIC, and a daily triage report is generated automatically by a local LLM on the laptop — see [Suricata IDS](./SRV-26-Suricata-IDS.md) and [AI Alert Triage](./SRV-27-AI-Alert-Triage.md).

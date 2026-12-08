---
tags: [homelab, troubleshooting, kubernetes, minecraft, web-panel, cloudflare-tunnel, gitops, ghcr]
---

# Troubleshooting: MC Butter Panel, Tunnel, and GitOps

Problems met while building [SRV-30](../server/SRV-30-MC-Butter-Panel.md). Each entry: symptom, cause, fix.

## Contents

1. [GHCR push: `error from registry: denied`](#ghcr-push-error-from-registry-denied)
2. [Browser: "This site can't be reached" on localhost:8000](#browser-this-site-cant-be-reached-on-localhost8000)
3. [Tunnel token pasted wrongly](#tunnel-token-pasted-wrongly)
4. [Console: `RCON password rejected` (HTTP 502)](#console-rcon-password-rejected-http-502)
5. [Placeholder left in the image line](#placeholder-left-in-the-image-line)
6. [`pytest` not found](#pytest-not-found)
7. [`Application … not found`](#application--not-found)
8. [AuthMe: second player cannot register](#authme-second-player-cannot-register)

## GHCR push: `error from registry: denied`

**Symptom:** the `image` job fails at `docker push` with `denied`.

**Cause:** the repository's Actions token was read-only, so `packages: write` in the workflow had no effect.

**Fix:** repository Settings → Actions → General → Workflow permissions → **Read and write**. If the package already exists, also check the package's **Manage Actions access** lists the repository. Re-run the job.

## Browser: "This site can't be reached" on localhost:8000

**Symptom:** the SSH tunnel is up but `http://localhost:8000` does not load.

**Cause:** `kubectl port-forward` was running on the control plane, but the SSH tunnel pointed at a worker node, where nothing listens on 8000.

**Fix:** tunnel to the node that runs the port-forward. A port-forward lives only on the machine where the command runs.

## Tunnel token pasted wrongly

**Symptom:** `cloudflared` does not connect, or `secrets "tunnel-token" not found` when checking.

**Cause:** the whole `docker run …` line was pasted instead of only the token, or the token was pasted twice.

**Fix:** the token is only the string starting `eyJ`. Recreate the secret on the control plane:

```
kubectl -n cloudflared delete secret tunnel-token
kubectl -n cloudflared create secret generic tunnel-token --from-literal=token='<TUNNEL_TOKEN>'
kubectl -n cloudflared rollout restart deploy cloudflared
```

Check the length and prefix of the stored value rather than printing it. The pod log shows four registered connections when it is right. The route's service URL must be `http://mc-butter.minecraft.svc.cluster.local:8000`.

## Console: `RCON password rejected` (HTTP 502)

**Symptom:** Console and Players pages fail; the panel log shows an RCON authentication error. A restart of the server does not fix it, and the password changes again after every restart.

**Cause:** the `itzg/minecraft` image generates a new random RCON password in `server.properties` at each start, so the value in the `minecraft-rcon` secret (passed to the panel as `RCON_PASSWORD`) no longer matches. Comparing short fingerprints of the secret and of the live value showed three different passwords over three restarts.

**Fix:** the panel reads `rcon.password` from `/data/server.properties` on every call (decoding properties escapes) and uses `RCON_PASSWORD` only as a fallback. Three tests cover this: password from the file including escapes, fallback when the file is missing, and a changed password picked up on the next call.

## Placeholder left in the image line

**Symptom:** a commit contained `image: ghcr.io/mrsandwick/mc-butter:PASTE_NEW_ID`; the pod would fail with `InvalidImageName` or `ImagePullBackOff`.

**Cause:** a placeholder in an instruction was committed as written.

**Fix:** put the real 40-character commit hash in the line, amend the unpushed commit, and push. With GitOps this edit is now done by the `deploy` job, so the image line should not be edited by hand.

## `pytest` not found

**Symptom:** `pytest` is not recognised on the development PC.

**Fix:** use a virtual environment: `python -m venv .venv`, `.\.venv\Scripts\python -m pip install -r requirements-dev.txt`, then `.\.venv\Scripts\python -m pytest -q`.

## `Application … not found`

**Symptom:** `kubectl -n argocd get application mc-butte` answers `NotFound`.

**Cause:** a typo in the name (`mc-butte`, missing the last letter).

**Fix:** `kubectl -n argocd get application mc-butter`. If the right name is also missing, the Application was never applied: `kubectl apply -f ~/k8s-manifests/mc-butter-app.yaml`.

## AuthMe: second player cannot register

**Symptom:** a second player on the same home network is refused registration.

**Cause:** AuthMe's `maxRegPerIp` defaults to 1 and both players share a public IP.

**Fix:** raise `maxRegPerIp` in `/data/plugins/AuthMe/config.yml`, then reload the plugin or restart the server.

## Related

- [SRV-30](../server/SRV-30-MC-Butter-Panel.md) — the setup this covers
- [SRV-14-TRBL](./SRV-14-TRBL-CI-CD-GHCR.md) — related CI/CD problems
- [SRV-29-TRBL](./SRV-29-TRBL-Minecraft-Server.md) — Minecraft server problems

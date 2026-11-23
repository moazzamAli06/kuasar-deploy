# Run Kuasar AI on a laptop with Argo CD (kind)

What you get: a local Kubernetes cluster (kind) where **Argo CD watches this GitHub repository** (branch `local`, folder `overlays/local`) and deploys the app the same way it runs in the cloud (DigitalOcean today; other clouds need only a storage class and database port, see section 3). You do **not** clone this repository: the cluster and Argo CD read it from GitHub, and a small download provides the helper scripts.

Follow the guide for your computer. This page is the map. The install steps are in the OS guide.

- Windows (WSL2): [LOCAL-WINDOWS.md](LOCAL-WINDOWS.md)
- macOS (Intel and Apple Silicon): [LOCAL-MACOS.md](LOCAL-MACOS.md)
- Linux: [LOCAL-LINUX.md](LOCAL-LINUX.md)

```
GitHub kuasar-deploy, branch "local"  (= main + the staging image digests, kept by .github/workflows/sync-local.yml)
        ^
        | Argo CD (inside kind) pulls, using a read-only token stored only in your local cluster
        v
kind cluster "kuasar":  Postgres, RabbitMQ, 8 services, gateways, web   <- images: public multi-arch Docker Hub images
You:  http://localhost:8080 (app + API)   http://localhost:3000 (marketing)   https://localhost:8443 (Argo CD UI, via port-forward)
```

## 1. Quick path

You need Docker, `kind`, `kubectl`, `curl`, `tar`, `python3`, `openssl` and a **read-only GitHub token** (fine-grained, only repository `kuasar-deploy`, permission *Contents: Read-only*). On Windows, install `kind` and `kubectl` in the middle of the steps in [LOCAL-WINDOWS.md](LOCAL-WINDOWS.md). The first check is expected to stop and say they are missing.

`--check` only tests the machine. It does not install the app. Run the same command without `--check` to install.

```bash
read -rs -p "GitHub read-only token: " T; echo
curl -fsSL -H "Authorization: Bearer $T" https://raw.githubusercontent.com/moazzamAli06/kuasar-deploy/main/local/get.sh | GITHUB_TOKEN=$T bash -s -- --check   # only checks this machine
curl -fsSL -H "Authorization: Bearer $T" https://raw.githubusercontent.com/moazzamAli06/kuasar-deploy/main/local/get.sh | GITHUB_TOKEN=$T bash                # installs
```
`get.sh` downloads the `local/` and `argocd/` folders into `~/.kuasar-local` (no git, no checkout) and runs `bootstrap.sh`, which:

1. checks the machine (OS and CPU, tools, Docker memory at least 8 GB and 12 advised, free ports) and changes nothing if something is wrong;
2. creates the kind cluster (`local/kind-config.yaml.tmpl`, node image pinned in `local/versions.env`) and the RabbitMQ operator;
3. installs Argo CD (pinned);
4. generates this machine's own secrets into `~/.kuasar-local/local/.env.local` and creates the Kubernetes Secrets from them (values are never printed);
5. registers the repository in Argo CD with your token and applies the `kuasar-local` Application;
6. waits until Argo CD reports `Synced` and `Healthy` (first run 5 to 15 minutes) and prints the addresses and the Argo CD admin login.

Afterwards:

| Task | Command |
|---|---|
| What is running, what waits and why | `~/.kuasar-local/local/status.sh` |
| Remove everything (data is lost) | `~/.kuasar-local/local/cluster-down.sh` |
| Open the Argo CD UI | leave `kubectl -n argocd port-forward svc/argocd-server 8443:443` running, then https://localhost:8443. Accept the certificate warning. User `admin`. Password: `kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' \| base64 -d; echo` |
| Update the scripts | run the install command again; it replaces the scripts in `~/.kuasar-local`, keeps the cluster and keeps `local/.env.local` (the database passwords) |

If you already have a checkout of this repository, `local/bootstrap.sh --check` and `local/bootstrap.sh` do the same.

## 2. Configuration files

The cluster-specific parts of the local setup (storage class) come from `components/cloud-kind`; see [ARCHITECTURE.md](ARCHITECTURE.md).

| File | What |
|---|---|
| `local/versions.env` | kind and kubectl versions, Kubernetes node image, Argo CD and RabbitMQ operator versions, cluster and namespace names, repo URL, branch (`local`), minimum Docker memory/CPUs |
| `local/ports.env` | host ports (app 8080, marketing 3000, Argo 8443, Postgres 30432, sandbox bridges 30101 to 30103 and 30672). 8080 and 3000 are also written into `overlays/local` (public URLs, CORS): change both together |
| `local/.env.local` | this machine's generated secrets, git-ignored. Delete it only together with the cluster (the database passwords inside Postgres must match) |

## 3. What is different from the cloud (everything in `overlays/local`)

- Postgres runs as a pod (`overlays/local/postgres`), initialised by the same `init-databases.sh` as docker compose; in the cloud it is a managed PostgreSQL (DigitalOcean today; the overlay sets the port, 25060 there and 5432 elsewhere).
- Plain Kubernetes Secrets created by `local/secrets.sh`; in the cloud Sealed Secrets.
- Images: public Docker Hub images by digest, no pull secret. On branch `main`, `overlays/local` lists every image as `sha256:000…0`. Those are placeholders and cannot be pulled. Branch `local` copies the real digests from staging, and that is the branch the laptop follows.
- Traffic enters through kind port mappings and NodePorts instead of Cloudflare Tunnel (`cloudflared` is removed).
- Storage uses kind's `standard` class; `base/` sets no storage class, each overlay does (staging and production: `do-block-storage`; change it for AWS `gp3`, GCP `premium-rwo`, Azure `managed-csi`).
- Small resource requests (limits unchanged), 1 replica each, small volumes, test settings: emails are logged, billing is the test provider with test checkout allowed, invitation tokens are returned, AI answer verification is off.
- The sandbox is not in the cluster (section 6).

## 4. The branch `local`

`.github/workflows/sync-local.yml` rebuilds branch `local` after every push to `main`: `main` plus one commit that copies the digests of `overlays/staging` into `overlays/local`. It force-pushes that branch. That is normal. Never commit to it by hand. If the workflow fails, create or refresh the branch manually:
```bash
git checkout -B local origin/main && python3 tools/promote.py overlays/staging overlays/local
git commit -am "local: staging digests" && git push --force origin local
```
If the workflow cannot push, check the Actions log. A common cause is the default `GITHUB_TOKEN` not being allowed to push a branch that contains workflow files.

## 5. GitOps drills (what Argo CD is for)

1. **Deploy by Git:** merge a digest change into `main`; `sync-local` updates `local`; Argo CD rolls only that service.
2. **Rollback:** revert the digest commit; Argo CD returns to the previous image.
3. **A failing migration stops the release:** a wrong owner password in a `*-migrate` secret makes the Job fail and the services are not touched (sync waves).
4. **Drift healing:** `kubectl -n kuasar-local scale deploy/identity --replicas=0`; Argo CD scales it back.

Quick test without Git: `kubectl apply -k` needs a checkout; pause Argo CD first or it reverts the change: `kubectl -n argocd patch app kuasar-local --type merge -p '{"spec":{"syncPolicy":null}}'`.

Useful: `kubectl -n kuasar-local logs deploy/identity`, `kubectl -n kuasar-local describe pod <name>`, database from the host: `psql -h localhost -p 30432 -U postgres` (password: `POSTGRES_PASSWORD` in `.env.local`).

## 6. The sandbox (building and previewing projects)

The real sandbox needs Docker and, in the cloud, gVisor, so it runs **outside** the cluster. The gateway asks it on `sandbox:8080` for `/health/ready`, so something must answer there or the gateway never becomes Ready.

- **Default (nothing to do):** the local overlay deploys `overlays/local/sandbox-stub`, a tiny stand-in that answers 200 on `:8080` and `:8090`. Everything works except building and previewing customer projects, which reports that the build machine is unavailable.
- **Real sandbox (own projects only, no gVisor):** start it from `infrastructure/sandbox-host/` in the `kuasarai` repo on Docker Desktop, with its database, RabbitMQ and service URLs set to the NodePorts `localhost:30432`, `30672`, `30101`, `30102`, `30103` (in `sandbox.env`). Then make the `sandbox` Service an ExternalName for `host.docker.internal`: remove `sandbox-stub` from `resources` in `overlays/local/kustomization.yaml` and replace the `sandbox` Service patch there with `- {op: add, path: /spec/type, value: ExternalName}` and `- {op: add, path: /spec/externalName, value: host.docker.internal}`. The hardened setup is described in [SANDBOX-HOST.md](SANDBOX-HOST.md).

## 7. Developer mode: build the images yourself

Only for the machine that builds images (needs the `kuasarai` repo next to a checkout of this repo).
1. `LOCAL_REGISTRY=1 local/cluster-up.sh` starts a registry on `localhost:5055` and tells the cluster about it.
2. `kuasarai/tools/k8s-build.sh [service ...]` builds, pushes, and writes the digests into `overlays/local-registry` (per machine: they are architecture specific).
3. Point the Application at `overlays/local-registry` and the branch you work on. Do not push these digests to a branch other machines follow.

## 8. Known limits

- The first Windows run needed three things the check now names directly: the Ubuntu user in the `docker` group, `kind` and `kubectl` from `install-tools.sh`, and the RabbitMQ password file (`default_user.conf`, written by `secrets.sh`). The app pods start only after `rabbitmq-server-0` is `Running`. Do not force a sync while it is still starting.
- kind's default network layer (kindnet) **does enforce NetworkPolicy** since kind 0.33, so the policies in `base/` are active here too. Only the pods and ports that the laptop must reach are opened by `overlays/local/host-doors-networkpolicy.yaml`: the edge gateway (localhost:8080), the marketing site (localhost:3000), the database (30432) and the sandbox-host bridges (30101-30103, 30672). Without it every localhost port resets the connection. Policy changes take a few seconds to take effect. `NETWORK_POLICY=1 local/bootstrap.sh` (Calico) is still available on a fresh cluster; it is experimental and less tested than the default.
- The **smoke** workflow (`.github/workflows/smoke.yml`, manual and weekly) runs `bootstrap.sh` end to end on a CI runner and checks `/health`.
- Memory: requests are small but limits are the production ones; with less than 12 GB, pods can be evicted.
- Argo CD reports a PVC that is still `Pending` as Progressing. kind's `standard` class binds a volume only when a pod uses it, and that pod comes in a later sync wave, so the sync would wait forever on `PersistentVolumeClaim/repos`. `argocd/argocd-cm-overrides.yaml` therefore tells Argo CD that a Pending PVC is Healthy. If you ever see `waiting for healthy state of /PersistentVolumeClaim/...` with no Deployments, check that this override is applied.
- Slow connection: the first run downloads about 1 GB (Argo CD alone is 230 MB). The scripts wait up to 15 minutes per step (`ROLLOUT_TIMEOUT=30m local/bootstrap.sh` to change it), and Kubernetes gives up on a Deployment after 10 minutes without progress. If a step stops with `exceeded its progress deadline` or `timed out`, run `local/bootstrap.sh` again: it is safe to repeat and continues where it stopped.
- Windows on ARM is untested.

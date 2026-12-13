---
tags: [nextcloud, talos, kubernetes, flux, gitops, cnpg, cloudnativepg, eurooffice, onlyoffice, documentserver, lan, sops]
date: 2026-10-10
source_count: 0
---

# Nextcloud + Euro-Office on Talos (LAN-only)

A **clean-install** Nextcloud with the Euro-Office DocumentServer on the `talos`
cluster. It mirrors [[Nextcloud on k3s (custom image + Helm chart)]] and
[[Euro-Office on k3s]], adapted to the Talos cluster's parts: the database is a
dedicated CloudNativePG `Cluster` (not Bitnami), storage is the dynamic
`local-path` StorageClass (not a static PV), and it is **LAN-only** for now
(the k8s cluster already owns `cloud.otakeessen.com` / `office.otakeessen.com`).

> **Status (2026-10-10): live at `https://cloud.otakeessen.com` /
> `https://office.otakeessen.com`.** Nextcloud **35.0.1**, `byebyemoneylist`
> **1.1.0**, `eurooffice` app **11.0.6**, DocumentServer **9.3.4.37**; CNPG
> `Cluster nextcloud` healthy; NAS mounted at `/nas` and registered as a Local
> external storage. Public via Cloudflare (Phase B); the k8s cluster is
> inactive and its tunnel connector has been moved to talos.
> **Status (2026-10-10): deployed and working on `node-two`.** Nextcloud
> **35.0.1**, `byebyemoneylist` **1.1.0**, `eurooffice` app **11.0.6**,
> DocumentServer **9.3.4.37**; CNPG `Cluster nextcloud` healthy; NAS mounted at
> `/nas` and registered as a Local external storage. Phase A is LAN-only; Phase B
> (public via Cloudflare) is a later change.

## Differences from k8s (and why)

| Thing | k8s | talos |
|-------|-----|-------|
| Namespace | `homelab` | `nextcloud` (self-contained) |
| Database | standalone Bitnami Postgres `HelmRelease` | dedicated CNPG `Cluster nextcloud` |
| DB credentials | out-of-band `nextcloud-db` Secret | same Secret, also used as CNPG `bootstrap.initdb.secret` |
| Storage | static local PV for data + `nextcloud-html` PVC | both dynamic `local-path` PVCs |
| External storage | NAS over NFS (`/nas`) | same: NAS over NFS (`/nas`) |
| Exposure | Cloudflare wildcard tunnel → Traefik | same tunnel, connector moved to talos → Traefik |
| Hosts | `cloud./office.otakeessen.com` | `cloud-talos./office-talos.homelab.local` |
| `TRUSTED_PROXIES` | `10.42.0.0/16` (k3s) | `10.244.0.0/16` (Talos/Cilium pod CIDR) |
| Scheme middleware | force `X-Forwarded-Proto: https` | omitted (plain HTTP on LAN) |

The HelmRelease has **no `dependsOn`**: on k8s it waited on the `postgresql`
`HelmRelease`, but here the DB is a CNPG CR. Instead the Pod retries until
`nextcloud-rw` accepts connections, and the `startupProbe` (60 × 10s) gives the
first-boot `occ maintenance:install` a full window.

## Pieces

| File | Role |
|------|------|
| `infra/clusters/talos/infrastructure/sources/nextcloud.yaml` | `HelmRepository` → `https://nextcloud.github.io/helm/` |
| `infra/clusters/talos/apps/nextcloud/namespace.yaml` | `Namespace: nextcloud` |
| `infra/clusters/talos/apps/nextcloud/storage.yaml` | `nextcloud-html` (20Gi) + `nextcloud-data` (100Gi) `local-path` PVCs |
| `infra/clusters/talos/apps/nextcloud/db-cluster.yaml` | CNPG `Cluster nextcloud` (PG 18.4, 1 instance, MinIO backups) |
| `infra/clusters/talos/apps/nextcloud/scheduled-backup.yaml` | daily `ScheduledBackup nextcloud-daily` |
| `infra/clusters/talos/apps/nextcloud/helmrelease.yaml` | the Nextcloud `HelmRelease` (+ Redis subchart, custom image) |
| `infra/clusters/talos/apps/nextcloud/kustomization.yaml` | bundles the Nextcloud layer |
| `infra/clusters/talos/apps/eurooffice/*` | DocumentServer Deployment/Service/PVC/Middleware/Ingress |
| `infra/clusters/talos/apps/cloudflared/*` | tunnel connector (reused k8s tunnel → talos Traefik) |
| `infra/clusters/talos/apps/secrets/*.sops.yaml` | **local only**, out-of-band Secrets |
| `.github/workflows/update-nextcloud-image-pin.yml` | pins the image digest in the talos HelmRelease |
| `.github/workflows/update-booktailor-pin.yml` | refreshes the pinned BookTailor version + checksum in `versions.env` |

## Image

The custom `ghcr.io/rykhalskyi/homelab-nextcloud` image (BookTailor and
byebyemoneylist baked at `/opt`, copied into `custom_apps` by the
`before-starting` hook).
`update-nextcloud-image-pin.yml` rewrites the pin in
`infra/clusters/talos/apps/nextcloud/helmrelease.yaml`; the k3s HelmRelease was
removed with `infra/clusters/k8s/`.
See [[Releasing a new Nextcloud image (BookTailor + byebyemoneylist apps)]].

## Secrets (out of band, never in Git)

The `nextcloud` namespace needs six Secrets, stored SOPS-encrypted under
`infra/clusters/talos/apps/secrets/` (gitignored — see [[Secrets with SOPS + age
(local, out-of-band)]]):

| Secret | Keys |
|--------|------|
| `nextcloud-db` | `username`, `password` (CNPG `initdb` + chart `externalDatabase`) |
| `nextcloud-admin` | `nextcloud-username`, `nextcloud-password` |
| `nextcloud-redis` | `redis-password` |
| `eurooffice-jwt` | `JWT_SECRET` |
| `byebyemoneylist` | `SILICONFLOW_API_KEY` |
| `cnpg-minio` | `ACCESS_KEY_ID`, `ACCESS_SECRET_KEY` (backups — see below) |

> **`cnpg-minio` is namespace-scoped.** The `databases` cluster already has a
> Secret of that name, but Kubernetes Secrets are per-namespace, so the
> `nextcloud` CNPG Cluster cannot see it. A second copy lives in `nextcloud`
> under `apps/secrets/nextcloud-minio.sops.yaml` (same keys) and is applied out of
> band. The MinIO `cnpg` user's policy is likewise scoped to
> `s3://cnpg-backups/talos/*`, so its policy must also allow
> `s3://cnpg-backups/nextcloud/*` or the backup fails with **403**. See
> [[CloudNativePG on Talos (PostgreSQL + MinIO backups)]].

The `cloudflared` namespace needs two more (copied from the k8s SOPS bundle):

| Secret | Keys |
|--------|------|
| `cloudflared-tunnel` | `TUNNEL_ID` |
| `cloudflared-credentials` | `credentials.json` (base64) |

Create/edit and apply:

```bash
sops infra/clusters/talos/apps/secrets/nextcloud-db.sops.yaml   # and the others
bash infra/clusters/talos/apps/secrets/apply.sh                 # CTX=talos by default
kubectl --context talos -n nextcloud get secret
```

`nextcloud-db` is deliberately shared: `bootstrap.initdb.secret` makes CNPG
create the `nextcloud` owner with that password, and the chart uses the same
Secret — one source of truth, no operator-generated `nextcloud-app` Secret.

## Deploy

Commit the manifests and let Flux reconcile (or force it):

```bash
flux reconcile kustomization infrastructure -n flux-system --with-source
kubectl --context talos -n nextcloud get cluster,pods,pvc -w
# Nextcloud first boot runs maintenance:install; wait for deploy/nextcloud Ready
kubectl --context talos -n nextcloud get pods
```

Add client hosts entries:

```
192.168.2.240 cloud-talos.homelab.local office-talos.homelab.local
```

then open `http://cloud-talos.homelab.local/`.

## Wire the Euro-Office connector

The `eurooffice` Nextcloud app (connector) is installed with `occ` after the
Pod is up — the same steps as [[Euro-Office on k3s]], for the `nextcloud`
namespace and LAN URLs:

```bash
NC="kubectl --context talos -n nextcloud exec deploy/nextcloud -c nextcloud -- php /var/www/html/occ"
$NC app:install eurooffice && $NC app:enable eurooffice
$NC config:app:set eurooffice DocumentServerUrl         --value="http://office-talos.homelab.local/"
$NC config:app:set eurooffice DocumentServerInternalUrl --value="http://eurooffice.nextcloud.svc.cluster.local/"
$NC config:app:set eurooffice StorageUrl                --value="http://nextcloud.nextcloud.svc.cluster.local:8080/"
$NC config:app:set eurooffice jwt_secret  --value="$(kubectl --context talos -n nextcloud get secret eurooffice-jwt -o jsonpath='{.data.JWT_SECRET}' | base64 -d)"
$NC config:app:set eurooffice jwt_header  --value="Authorization"
$NC config:app:set eurooffice sameTab     --value=true
$NC config:system:set overwrite.cli.url --value=http://cloud-talos.homelab.local
$NC config:system:set trusted_domains 2 --value=nextcloud.nextcloud.svc.cluster.local
$NC config:system:set trusted_domains 3 --value=nextcloud
```

These app/system settings live in the database / `config.php`, not Git, so
re-run them after a rebuild from scratch.

## NAS external storage

The HelmRelease mounts the Synology share at `/nas` (the `nas-nextcloud` inline
NFS volume, same as k8s). Register it as a **Local** external storage so it
shows up in the Files app:

```bash
$NC app:enable files_external
$NC files_external:create NAS local null::null -c datadir=/nas
$NC files_external:list                         # note the numeric mount id
$NC files_external:applicable --add-user admin <id>
$NC files:scan --all
```

(Equivalently: **Settings → Administration → External storage → Add storage →
Local**, path `/nas`.) The backend config key is `datadir`; if the mount does
not appear, create it via the admin UI instead. Configure it **before** the
external storage is used by desktop/mobile clients.

## Verify

```bash
kubectl --context talos -n nextcloud get cluster nextcloud   # Cluster in healthy state
kubectl --context talos -n nextcloud get pods                # nextcloud, redis, eurooffice, nextcloud-1
$NC status
$NC eurooffice:documentserver --check
curl -s http://office-talos.homelab.local/healthcheck        # true (from the LAN)
```

Then create/open a `.docx`/`.xlsx`/`.pptx` in the browser and edit it.

## Phase B — public via Cloudflare (done)

The k8s cluster is inactive, so the **existing tunnel is reused**: the same
(locally-managed) tunnel credentials now run as a `cloudflared` Deployment in the
talos `cloudflared` namespace (`apps/cloudflared/`), with ingress routing
`cloud.`/`office.otakeessen.com` and the `*.otakeessen.com` wildcard to the
**talos** Traefik. The `cloudflared-tunnel` (TUNNEL_ID) and
`cloudflared-credentials` (credentials.json) Secrets are copied from the k8s
SOPS bundle and applied out of band. The `*.otakeessen.com` DNS CNAME already
resolves to Cloudflare via the wildcard record.

Because TLS terminates at the edge, `office.otakeessen.com` carries the
`eurooffice-forwarded-proto` Middleware (forces `X-Forwarded-Proto: https`) — the
mixed-content gotcha from [[Euro-Office on k3s]]. The LAN hostnames
(`cloud-talos.`/`office-talos.homelab.local`) stay on plain-HTTP Ingresses with
no force-https middleware, so both schemes work.

Runtime `occ` settings for the public URLs (DB-stored, re-run after a rebuild):

```bash
$NC config:system:set overwrite.cli.url --value=https://cloud.otakeessen.com
$NC config:app:set eurooffice DocumentServerUrl --value="https://office.otakeessen.com/"
```

> **Gotcha — `trusted_domains` is not updated on upgrade.** The chart only writes
> `trusted_domains` on first install, so after changing `nextcloud.host` the readiness
> probe (which sends `Host: <nextcloud.host>`) got HTTP **400** ("untrusted
> domain") and the Pod never became Ready (Helm upgrade timed out). Fix:
> `occ config:system:set trusted_domains 1 --value=cloud.otakeessen.com` (and
> re-add the LAN name). Do the same whenever `nextcloud.host` changes.

## Gotchas

- **No DB `dependsOn`.** The CNPG `Cluster` is not a HelmRelease, so the
  Nextcloud Pod may briefly crash-loop until `nextcloud-rw` is up; the startup
  probe covers it. An optional `wait-for-db` init container would remove the
  noise.
- **Redis subchart images.** The chart's bundled Bitnami Redis may need
  `global.security.allowInsecureImages: true` if Bitnami's registry move breaks
  the pull (the k8s standalone Postgres needed it).
- **`TRUSTED_PROXIES`** must match the live pod CIDR (`10.244.0.0/16` on
  Talos/Cilium).
- **Node capacity.** `node-two` is a single control-plane node; the Euro-Office
  DocumentServer wants ~2–4 GB RAM (`limits.memory: 3Gi`).
- **NAS over NFS.** The `nas-nextcloud` inline `nfs` volume (server
  `192.168.2.112`, path `/volume1/nextcloud`) is mounted by the node's kubelet
  and presented at `/nas`; Talos supports NFS through inline pod volumes. The
  NAS export must allow the node's IP — the Synology export was scoped to
  `192.168.2.233` (node-one/k8s) only, so node-two failed the mount with:

  ```
  MountVolume.SetUp failed for volume "nas-nextcloud" : mount failed: exit status 32
  Output: mount.nfs: access denied by server while mounting 192.168.2.112:/volume1/nextcloud
  ```

  Fix on the NAS (DSM → Control Panel → Shared Folder → `nextcloud` → Edit →
  NFS Permissions): add a client `192.168.2.234` (or widen the existing entry to
  the subnet `192.168.2.0/24`) with the same Read/Write + Squash + sys security
  settings as the node-one entry. Register the share in Nextcloud as a *Local*
  external storage pointing at `/nas`.
- **Backups.** The `nextcloud` CNPG `Cluster` uses the Barman Cloud Plugin
  (`ObjectStore`) + `ScheduledBackup nextcloud-daily` (03:00, 30d retention)
  writing to `s3://cnpg-backups/nextcloud-v2` on the LAN MinIO — a physical base+WAL backup of
  the whole instance, covering every Nextcloud table. Same pattern as
  [[CloudNativePG on Talos (PostgreSQL + MinIO backups)]]; remember the extra
  namespaced `cnpg-minio` Secret and the widened MinIO policy.
- **Image pin sync** is automated for both clusters by
  `update-nextcloud-image-pin.yml`; a manual pin must update both files.

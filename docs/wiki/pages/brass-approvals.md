---
tags: [brass, approvals, talos, flux, gitops, postgresql, openwebui, lan, deploy]
date: 2026-12-16
source_count: 0
---

# Brass approvals on Talos (Open WebUI buttons + fallback page)

Brass now supports durable human approvals for `approval_required` tools and
workflow approval nodes. A pending approval is stored in PostgreSQL, shown as
inline **Approve**/**Deny** buttons in Open WebUI (primary), with a hosted
fallback page on the existing LAN Brass ingress.

Related: `apps/brass/` manifests, `apps/openwebui/`, `apps/secrets/`.

## What lives where

- **PostgreSQL:** reuses the existing CNPG `brass` cluster and `DATABASE_URL`
  from `brass-secrets`. Brass runs one idempotent `ensure_schema()` at startup
  (table `brass_approvals` + `brass_schema_meta`); no new database/secret is
  required.
- **Brass config:** `apps/brass/configmap.yaml` sets `APPROVAL_BACKEND=durable`,
  `APPROVAL_TTL_SECONDS=600`, inline buttons and fallback link on, and
  `APPROVAL_PUBLIC_URL=https://brass.lan.otakeessen.com`.
- **Fallback page:** `https://brass.lan.otakeessen.com/approvals/<id>#token=...&csrf=...`
  is served by Brass on the existing LAN-only ingress. Tokens live in the URL
  fragment (not sent to the server, logs, or referrers); the page loads no token
  values by id (the id is not a capability) and JS copies the fragment tokens
  into the POST form. Responses set `Cache-Control: no-store` /
  `Referrer-Policy: no-referrer`. The browser must be on the LAN.
- **Open WebUI plugin (primary):** paste
  `brass/integrations/openwebui/brass_approval_buttons.py` into Open WebUI
  Admin -> Functions -> Create, save, and enable it globally or on the `brass`
  model (same workflow as `brass_conversation_id.py`; functions persist in the
  `openwebui-data` PVC). It parses the `<!-- brass:approval:... -->` marker and
  renders inline forms that POST directly to the Brass decision endpoint with
  the approval/CSRF tokens — no Brass API token is stored in Open WebUI.
- **Continuation encryption (recommended):** set `APPROVAL_ENCRYPTION_KEY` in the
  `brass-secrets` Secret (a stable Fernet key) so pending approval continuations
  survive database URL/password changes. Without it, Brass derives a key from
  `DATABASE_URL`; if that changes, old pending approvals fail closed with
  `resume_status: failed`.
  ```bash
  python -c 'from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())'
  # add `APPROVAL_ENCRYPTION_KEY: "<printed key>"` to apps/secrets/brass-secrets.sops.yaml
  # (and secret.example.yaml for local reminders), re-encrypt with sops, apply, roll out Brass.
  ```
- **Legacy webhook (optional):** `brass-approval` Secret with `APPROVAL_URL`/
  `APPROVAL_TOKEN` is only used when `APPROVAL_BACKEND=webhook`.

## ServiceAccount note

Brass runs as ServiceAccount `brass-app` (not `brass`): CloudNativePG owns the
`brass` ServiceAccount for its PostgreSQL Cluster pods and sets
`automountServiceAccountToken: false` on it. The `brass-sandbox-manager`
RoleBinding in `brass-sandboxes` binds `system:serviceaccount:brass:brass-app`.

## Rollout

1. In the Brass repo, merge the durable-approvals PR and let the **Build image**
   workflow publish `ghcr.io/rykhalskyi/brass:sha-<commit>@sha256:<digest>`.
2. In the homelab repo, pin that digest in
   `infra/clusters/talos/apps/brass/deployment.yaml` and commit to the homelab
   branch/PR.
3. Flux reconciles `brass-config` and `brass` Deployment; the Brass pod creates
   the approvals schema on startup.
4. Install/update the Open WebUI approval plugin from the Brass repo.
5. Verify (below), then merge the homelab PR after review.

## Verify

```bash
# Brass rollout + schema log
kubectl -n brass rollout status deploy/brass
kubectl -n brass logs deploy/brass | grep -i "Brass Section\|approval"

# Table exists in the brass CNPG database (via psql in the cluster or port-forward)
kubectl -n brass get pods -l cnpg.io/cluster=brass
# From a pod with psql/DATABASE_URL, or port-forward brass-rw:5432 and query:
#   \dt brass_approvals
#   SELECT name, version FROM brass_schema_meta;

# Fallback endpoints are reachable on the LAN
curl -sS -o /dev/null -w '%{http_code}\n' https://brass.lan.otakeessen.com/health
```

End-to-end smoke: trigger an approval-required action (for example a sandbox
`exec`/`write_file` via a workflow or the `github_smoke` agent). The chat must
show the approval card/buttons **and** the fallback link; the tool must not run
until Approve is clicked; clicking Approve runs the tool once and returns the
continued result; clicking Deny returns a clean denial. Check audit logs for
`approval_requested` / `approval_decided` without raw secrets.

```bash
kubectl -n brass logs deploy/brass | grep -E "approval_requested|approval_decided|approval"
```

## Rollback / disable

- To disable inline forms only: set `APPROVAL_INLINE_BUTTONS: "false"` in
  `apps/brass/configmap.yaml` and reconcile; the fallback link remains.
- To force the legacy webhook fail-closed mode: set
  `APPROVAL_BACKEND: "webhook"` and provide the `brass-approval` Secret.
- Rolling back the Brass image leaves the additive `brass_approvals` table in
  place; it is safe to drop manually only after confirming no pending/decided
  records are needed.

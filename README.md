# Keycloak (Red Hat build) via Argo CD + Kustomize

GitOps manifests for a **Keycloak** custom resource in namespace `keycloak`, managed by **OpenShift GitOps (Argo CD)**. The **Red Hat build of Keycloak Operator** is expected to be installed already in that namespace.

## Layout

| Path | Purpose |
|------|---------|
| [base/](base/) | Kustomize base: `Keycloak` CR (`k8s.keycloak.org/v2alpha1`) |
| [overlays/prod/](overlays/prod/) | Example production patches (replicas, hostname, DB host) |
| [examples/](examples/) | Non-secret examples and `oc` commands for Secrets |
| [docs/VAULT.md](docs/VAULT.md) | HashiCorp Vault ↔ Kubernetes Secrets (ESO / Vault Secrets Operator) |
| [argocd/](argocd/) | `AppProject`, `Application`, optional namespace `Role`/`RoleBinding` |

## Before Argo CD sync

1. **Database** — Provision PostgreSQL (or supported DB) reachable from `keycloak`. The operator does not create the database.

2. **DB Secret** — The Keycloak CR expects `keycloak-db-secret` with keys `username` and `password`. Either:

   - **Manual:** create the Secret with `oc` (see below), or  
   - **Vault:** keep credentials in HashiCorp Vault and sync into that Kubernetes Secret using External Secrets Operator or Vault Secrets Operator — see [docs/VAULT.md](docs/VAULT.md) and [examples/](examples/).

   ```bash
   oc create secret generic keycloak-db-secret -n keycloak \
     --from-literal=username='YOUR_DB_USER' \
     --from-literal=password='YOUR_DB_PASSWORD'
   ```

3. **TLS Secret** — Create `keycloak-server-tls` (referenced by `spec.http.tlsSecret` in [base/keycloak-instance.yaml](base/keycloak-instance.yaml)), or sync TLS material from Vault into that Secret name if your tooling supports it ([docs/VAULT.md](docs/VAULT.md)):

   ```bash
   oc create secret tls keycloak-server-tls -n keycloak \
     --cert=tls.crt --key=tls.key
   ```

   Adjust the Keycloak CR if your TLS strategy differs (see [RHBK Operator Guide](https://docs.redhat.com/en/documentation/red_hat_build_of_keycloak/)).

4. **Edit placeholders** in [base/keycloak-instance.yaml](base/keycloak-instance.yaml) or use [overlays/prod/](overlays/prod/) for real `spec.db.host`, `spec.hostname.hostname`, etc.

## Bootstrap Argo CD

See [argocd/README.md](argocd/README.md). Set your Git `repoURL` in `argocd/application-keycloak.yaml`, then apply `AppProject` and `Application` in `openshift-gitops`.

For a first-sync checklist on the cluster, see [docs/VERIFY.md](docs/VERIFY.md).

## Validate Kustomize locally

```bash
kubectl kustomize base/
kubectl kustomize overlays/prod/
```

## After sync

```bash
oc get keycloak keycloak -n keycloak -o yaml
oc get secret keycloak-initial-admin -n keycloak   # operator-generated admin bootstrap (name may vary; see product docs)
```

Admin bootstrap Secret name is typically `<keycloak-cr-name>-initial-admin` per Red Hat documentation.

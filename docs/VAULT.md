# HashiCorp Vault and Keycloak GitOps

Your cluster already runs **HashiCorp Vault** (via operator). The **Keycloak CR** still references **Kubernetes Secrets** by name (`keycloak-db-secret`, `keycloak-server-tls`). Vault does not replace those references; it is the **source of truth** that populates those Secrets.

## Recommended pattern

```mermaid
flowchart LR
  Vault[Vault KV or secrets engine]
  Sync[Sync controller]
  K8sSecret[Secret in keycloak ns]
  KC[Keycloak CR]

  Vault --> Sync
  Sync --> K8sSecret
  KC --> K8sSecret
```

1. Store DB credentials (and optionally TLS material) in Vault.
2. Use one of the mechanisms below to **reconcile** a `Secret` in namespace `keycloak` with the keys the Keycloak CR expects (`username` / `password`, or TLS keys).
3. Keep the **Keycloak YAML in Git unchanged** except for Secret **names** if you rename them.

## Option A — External Secrets Operator (ESO)

Common when Vault is exposed through ESO’s Vault provider. GitOps owns an `ExternalSecret` that targets `keycloak-db-secret`.

- Add the example [examples/external-secret-keycloak-db.example.yaml](../examples/external-secret-keycloak-db.example.yaml) to your Kustomize `resources` (after editing placeholders).
- Ensure [argocd/appproject-keycloak.yaml](../argocd/appproject-keycloak.yaml) allows `ExternalSecret` (already extended for `external-secrets.io`).
- Use **Argo CD sync waves** so the Secret exists before the Keycloak CR applies (example uses `sync-wave: "-1"` on the ExternalSecret).

Verify ESO APIs on your cluster:

```bash
oc api-resources --api-group=external-secrets.io
```

## Option B — HashiCorp Vault Secrets Operator

If you use the **Vault Secrets Operator** (VSO) CRs such as `VaultStaticSecret` / `VaultAuth`, the reconciled Kubernetes `Secret` should still match what [base/keycloak-instance.yaml](../base/keycloak-instance.yaml) references.

- See [examples/vaultstaticsecret-keycloak-db.example.yaml](../examples/vaultstaticsecret-keycloak-db.example.yaml) (adjust `VaultConnection`, mount path, and CRD version to match your install).
- Confirm API group/version:

```bash
oc api-resources --api-group=secrets.hashicorp.com
```

## Option C — Vault Agent / CSI (no Secret in Git)

Some teams inject secrets only at runtime (CSI volume or Agent sidecar). The RHBK Keycloak operator expects **Kubernetes Secret references** on the CR for DB credentials and TLS in the usual flow. If you use CSI/Agent **without** materializing a `Secret`, you may need a different integration pattern; prefer Option A or B so a normal `Secret` object exists for the operator.

## Argo CD ordering

If Keycloak sync fails because the Secret is missing for a few seconds:

- Put **ExternalSecret** (or VSO object) on an **earlier sync wave** than the Keycloak resource (e.g. `-1` vs `0`).
- Or use sync hooks / retry — ExternalSecrets usually become Ready quickly once the store is valid.

## RBAC

If Argo CD reports **Forbidden** when applying `ExternalSecret` or Vault operator CRs, apply the updated [argocd/argocd-keycloak-role.yaml](../argocd/argocd-keycloak-role.yaml) (includes rules for common Vault/ESO resources in `keycloak`).

## Cluster-scoped stores

`ClusterSecretStore` / cluster-scoped Vault auth objects live outside the `keycloak` namespace. Managing them may require a **separate Argo CD Application** (different destination) or cluster-admin project. This repo only targets namespace `keycloak` for the Keycloak instance.

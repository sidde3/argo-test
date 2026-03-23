# First sync and verification (cluster)

Run these on a logged-in OpenShift cluster where the Keycloak operator is installed in `keycloak`.

## 1. Align CR with your cluster (recommended)

```bash
oc api-resources --api-group=k8s.keycloak.org
oc explain keycloak.spec --api-version=k8s.keycloak.org/v2alpha1
```

If your operator exposes a different `apiVersion`, patch [base/keycloak-instance.yaml](../base/keycloak-instance.yaml) to match.

## 2. Prerequisites

- `keycloak-db-secret` exists in `keycloak` with `username` / `password` (created manually, or synced from **HashiCorp Vault** via External Secrets / Vault Secrets Operator — see [VAULT.md](VAULT.md)).
- `keycloak-server-tls` exists (or edit the Keycloak CR to match your TLS approach).

## 3. Apply Argo CD objects

```bash
oc apply -f argocd/appproject-keycloak.yaml -n openshift-gitops
oc apply -f argocd/application-keycloak.yaml -n openshift-gitops
```

Edit `application-keycloak.yaml` first: set `spec.source.repoURL` and push this repo.

## 4. Watch sync and Keycloak status

```bash
oc get application keycloak-instance -n openshift-gitops -w
oc get keycloak keycloak -n keycloak -o yaml
oc describe keycloak keycloak -n keycloak
```

## 5. If sync is Forbidden

```bash
oc apply -f argocd/argocd-keycloak-role.yaml
```

## 6. Route / ingress

```bash
oc get route -n keycloak
oc get ingress -n keycloak
```

## 7. Initial admin credentials

Per Red Hat documentation, the operator creates a bootstrap Secret named `<keycloak-cr-name>-initial-admin`:

```bash
oc get secret keycloak-initial-admin -n keycloak -o jsonpath='{.data.username}' | base64 -d; echo
oc get secret keycloak-initial-admin -n keycloak -o jsonpath='{.data.password}' | base64 -d; echo
```

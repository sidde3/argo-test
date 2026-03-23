# Argo CD bootstrap (OpenShift GitOps)

1. Edit [application-keycloak.yaml](application-keycloak.yaml): set `spec.source.repoURL` and `targetRevision` to your Git remote and branch/tag.
2. If you use a restricted `sourceRepos` list, edit [appproject-keycloak.yaml](appproject-keycloak.yaml) accordingly (replace `*` with your repo URL).
3. Apply the AppProject and Application:

   ```bash
   oc apply -f argocd/appproject-keycloak.yaml -n openshift-gitops
   oc apply -f argocd/application-keycloak.yaml -n openshift-gitops
   ```

4. If sync fails with permission errors, apply [argocd-keycloak-role.yaml](argocd-keycloak-role.yaml).

The Application uses `path: overlays/prod`. To track `base` only, change `path` to `base`.

If you add [ExternalSecret](https://external-secrets.io/) or [VaultStaticSecret](https://developer.hashicorp.com/vault/docs/platform/k8s/vso) manifests from [../examples/](../examples/) into Kustomize, [appproject-keycloak.yaml](appproject-keycloak.yaml) already allows those kinds in the `keycloak` namespace; re-apply the AppProject after upgrades.

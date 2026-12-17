# CloudNativePG operator

This directory contains a dedicated Argo CD `AppProject` and `Application` for
installing the CloudNativePG operator from its official Helm chart repository.
Commit these manifests to the GitOps repository and include this directory from
the repository's existing Argo CD entry point; do not install them directly on
the cluster.

## Design

- The project permits only the official CloudNativePG chart repository and the
  in-cluster destination `https://kubernetes.default.svc`.
- Destination writes are restricted to `cnpg-system`.
- Cluster-scoped writes are allowlisted to CRDs, ClusterRoles, and
  ClusterRoleBindings. These permissions are required for an operator that
  manages custom resources across namespaces. Argo CD creates the destination
  namespace through `CreateNamespace=true`; the chart cannot create arbitrary
  namespaces.
- The operator namespace is created by the Application. The project allows only
  the namespaced resource kinds needed by the operator chart.
- Sync is manual. Automated pruning and self-healing are not enabled.
- `targetRevision: "*"` selects the newest stable Helm chart version when Argo
  CD renders the chart. This is not an immutable version pin: resolve and commit
  an explicit chart version for reproducible production rollouts.

The manifests assume the Argo CD control plane uses the `argocd` namespace.

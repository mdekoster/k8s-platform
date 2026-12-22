# GitOps and repository architecture

Version: 1.1
Status: Single-cluster environment baseline

- Git is the source of truth for platform configuration.
- Use ArgoCD for declarative reconciliation and deployment.
- Keep platform configuration separate from consumer workload configuration.
- Use the ArgoCD installation that is already present in the single Kubernetes cluster.
- Target the in-cluster destination only; do not add external cluster destinations.
- Use directory-based configuration for DEVELOPMENT, TEST, ACCEPTANCE and PRODUCTION environments.
- Isolate environments primarily through namespaces, RBAC and network policies in the same cluster.
- Promote immutable versions in the order DEVELOPMENT -> TEST -> ACCEPTANCE -> PRODUCTION.
- Use Helm and Kustomize where appropriate.

## Git provider independence

- Select a Git provider based on organizational standards, security requirements, operational capabilities and integration options.
- Support standard Git protocols and authentication mechanisms.
- Avoid unnecessary dependencies on provider-specific functionality.
- Document provider-specific integrations and their architectural impact.

## Platform repository contents

The platform repository contains:

- ArgoCD configuration
- AppProjects, Applications and, only where justified, ApplicationSets
- Platform component and Operator configuration
- Environment overlays for DEVELOPMENT, TEST, ACCEPTANCE and PRODUCTION
- CRD and Operator lifecycle configuration
- Platform environment overlays
- Security and policy configuration
- Architecture documentation

Consumer workload source code and workload GitOps configuration must remain separate from the platform repository.
# GitOps and repository architecture

Version: 1.1
Status: Single-cluster environment baseline

- Git is the source of truth for platform configuration.
- Use ArgoCD for declarative reconciliation and deployment.
- Keep platform configuration separate from consumer workload configuration.
- Use the ArgoCD installation that is already present in the single Kubernetes cluster.
- Target the in-cluster destination only; do not add external cluster destinations.
- Do not require separate directories for DEVELOPMENT, TEST, ACCEPTANCE and PRODUCTION.
- Isolate environments primarily through namespaces, RBAC and network policies in the same cluster.
- A later branch-based deployment model may target development or test clusters only after an explicit architecture decision expands the current single-cluster scope.
- Document promotion order and promote immutable versions wherever a multi-stage flow is adopted.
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
- Platform configuration organized according to component and lifecycle needs; environment directories are optional
- CRD and Operator lifecycle configuration
- Security and policy configuration
- Architecture documentation

Consumer workload source code and workload GitOps configuration must remain separate from the platform repository.
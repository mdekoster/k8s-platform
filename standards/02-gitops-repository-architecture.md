# GitOps and repository architecture

- Git is the source of truth for platform configuration.
- Use ArgoCD for declarative reconciliation and deployment.
- Keep platform configuration separate from consumer workload configuration.
- Use one independent ArgoCD installation per security zone.
- Use directory-based configuration for development, test, acceptance and production environments.
- Use Helm and Kustomize where appropriate.

## Git provider independence

- Select a Git provider based on organizational standards, security requirements, operational capabilities and integration options.
- Support standard Git protocols and authentication mechanisms.
- Avoid unnecessary dependencies on provider-specific functionality.
- Document provider-specific integrations and their architectural impact.

## Platform repository contents

The platform repository contains:

- ArgoCD configuration
- AppProjects, Applications and ApplicationSets
- Platform component and Operator configuration
- CRD and Operator lifecycle configuration
- Platform environment overlays
- Security and policy configuration
- Architecture documentation

Consumer workload source code and workload GitOps configuration must remain separate from the platform repository.
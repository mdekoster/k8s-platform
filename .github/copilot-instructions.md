
# Workspace instructions

This workspace is used for designing and maintaining
ArgoCD GitOps configurations for Kubernetes.

## General standards

- Use YAML for Kubernetes and ArgoCD manifests.
- Follow Kubernetes API conventions.
- Follow ArgoCD best practices.
- Prefer declarative configuration.
- Use consistent naming conventions.
- Keep manifests readable and maintainable.
- Avoid unnecessary duplication.
- Document architectural decisions.

## GitOps

- Git is the source of truth.
- ArgoCD is responsible for reconciliation.
- All deployments must be traceable to Git changes.
- Never bypass the GitOps deployment process.

## Output

- Store ArgoCD manifests under output/applications.
- Use separate directories for logically independent applications.
- Include README documentation when useful.
- Use Mermaid for architecture diagrams.

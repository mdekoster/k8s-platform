# Workspace context

This workspace is used to design and maintain
an on-premise Kubernetes-based DevOps platform.

The platform provides services to consumer teams
for building, deploying and hosting workloads.

## Architecture

- One ArgoCD installation in the single Kubernetes cluster.
- One platform repository for the initial single-cluster version.
- Separate repositories for consumer workload configuration.
- Do not require directory-based environment configuration.
- Treat branch-based deployment to development or test clusters as a later phase requiring an explicit architecture decision.
- Kubernetes-native platform.
- CNCF-first technology selection.
- Standard Kubernetes APIs for consumer workloads.

## Platform domains

- CI/CD
- GitOps
- Container image building
- OCI registry
- Secrets management
- Certificate management
- Networking
- Storage
- Observability
- Security and policy enforcement

## Architecture standards

- All standards are located in `/standards`.
- Read relevant standards before generating or modifying configuration.
- MUST requirements are mandatory.
- SHOULD requirements may only be deviated from when the reason is documented.

## Scope boundaries

Focus on platform services and platform capabilities.

Do not implement individual consumer applications.

## Kubernetes and Operators

- Prefer stable upstream Kubernetes APIs for consumer interfaces.
- Platform Engineering may introduce Kubernetes Operators and CRDs.
- Assess Operator maturity, security, supportability and lifecycle before adoption.
- Manage platform Operators and CRDs centrally.
- Expose platform-specific APIs to consumer teams only when justified.
- Avoid exposing unnecessary platform-specific dependencies to consumer teams.

## Cluster architecture

- The initial platform version targets one Kubernetes cluster.
- ArgoCD manages platform configuration within this cluster.
- Multi-cluster management is out of scope.
- Do not introduce multi-cluster abstractions or deployment mechanisms.
- Keep the architecture extensible for possible future multi-cluster support.

## Security

Apply least privilege and security zone isolation.

Never store plaintext credentials in Git.

## GitOps and repositories

- Git is the source of truth.
- ArgoCD performs reconciliation.
- Never deploy directly to Kubernetes.
- Platform and consumer workload repositories are separate.
- Platform configuration is initially maintained in one repository; separate DEVELOPMENT, TEST, ACCEPTANCE and PRODUCTION directories are not required.
- Branch-based deployment to development or test clusters is a possible later phase and requires an explicit architecture decision that updates the current single-cluster scope.
- The Git provider is not predetermined; GitLab, Forgejo or another suitable provider may be used.
- Prefer standard Git interfaces and avoid unnecessary provider lock-in.

## Output

Generate maintainable YAML and Markdown.

Use Mermaid for architecture diagrams.

Document important architectural decisions.



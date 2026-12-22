
# ArgoCD GitOps Architecture Standards

Version: 1.0
Status: Initial baseline

## 1. Architecture scope

The architecture describes the management of on-premise Kubernetes platforms using ArgoCD and Git.

The architecture supports:
- Multiple security zones
- Multiple tenants
- OTAP environments
- Helm and Kustomize
- Centralized GitOps governance

## 2. ArgoCD topology

### ARGO-001 - ArgoCD per security zone [MUST]

Each security zone MUST have its own ArgoCD installation.

### ARGO-002 - Zone isolation [MUST]

An ArgoCD installation MUST only manage clusters within its assigned security zone.

### ARGO-003 - Independent configuration [MUST]

Each zone MUST have independently managed:
- ArgoCD configuration
- Repository credentials
- AppProjects
- RBAC configuration
- Secrets
- Network policies

### ARGO-004 - Namespace [MUST]

ArgoCD MUST run in a dedicated namespace, normally named `argocd`.

Application, ApplicationSet and AppProject resources MUST be centrally managed in this namespace unless multi-namespace management has been explicitly approved.

### ARGO-005 - Bootstrap [MUST]

Each zone MUST have an independently manageablenbootstrap configuration.

## 3. Repository architecture

### REPO-001 - Separate repositories [MUST]

Platform GitOps and workload GitOps configuration MUST be stored in separate Git repositories.

### REPO-002 - Platform repository [MUST]

Each security zone MUST have its own platform GitOps repository.

### REPO-003 - Workload repositories [SHOULD]

Each independently managed application SHOULD have its own workload GitOps repository.

### REPO-004 - Source code separation [SHOULD]

Application source code and deployment configuration SHOULD be maintained separately.

### REPO-005 - Repository access [MUST]

ArgoCD MUST use read-only Git credentials.

### REPO-006 - Branch protection [MUST]

Production configuration MUST be protected through Git branch protection and Merge Request approval policies.

### REPO-007 - Versioning [MUST]

Production deployments MUST reference immutable application artifact versions.

## 4. Application standards

### APP-001 - API version [MUST]

Use `argoproj.io/v1alpha1`.

### APP-002 - Explicit project [MUST]

Every Application MUST reference an AppProject.

### APP-003 - Explicit destination [MUST]

Every Application MUST define its destination namespace.

### APP-004 - Explicit source [MUST]

Every Application MUST define its repository, revision and path or chart.

### APP-005 - Sync policy [MUST]

Sync policies MUST be explicitly considered and documented.

### APP-006 - Pruning [MUST]

Automated pruning MUST be assessed for potential data loss and unintended deletion.

### APP-007 - Self healing [SHOULD]

Self-healing SHOULD be enabled where Git is the authoritative source of configuration.

### APP-008 - Namespace ownership [MUST]

Namespace creation and ownership MUST be explicitly defined.

## 5. AppProject standards

### PROJ-001 - Tenant isolation [MUST]

AppProjects MUST enforce tenant and platform boundaries.

### PROJ-002 - Source restrictions [MUST]

Source repositories MUST be explicitly restricted.

### PROJ-003 - Destination restrictions [MUST]

Destination clusters and namespaces MUST be explicitly restricted.

### PROJ-004 - Cluster resources [MUST]

Cluster-scoped resources MUST be restricted to approved platform projects.

### PROJ-005 - Default project [MUST]

The default AppProject MUST NOT be used for production workloads.

## 6. OTAP standards

### ENV-001 - Directory structure [MUST]

Use directories to separate environments.

### ENV-002 - Base configuration [SHOULD]

Use a common base for reusable configuration.

### ENV-003 - Environment overlays [MUST]

Environment-specific configuration MUST be maintained separately.

### ENV-005 - Immutable artifacts [MUST]

The same immutable image MUST be promoted through the OTAP environments.

### ENV-007 - Configuration consistency [MUST]

Environment-specific differences MUST be documented and justified.

## 7. Security standards

### SEC-001 - Least privilege [MUST]

All permissions MUST follow least privilege.

### SEC-002 - Authentication [MUST]

Use centralized identity management where possible.

### SEC-003 - Authorization [MUST]

Use group-based RBAC.

### SEC-004 - Secrets [MUST]

Secrets MUST NOT be stored in plaintext in Git.

### SEC-005 - Network isolation [MUST]

Network access between security zones MUST be restricted.

### SEC-006 - Repository access [MUST]

Each ArgoCD installation MUST use its own repository credentials.

## 8. Helm and Kustomize

### PKG-001 - Helm [SHOULD]

Use Helm for reusable application packaging.

### PKG-002 - Kustomize [SHOULD]

Use Kustomize for environment-specific overlays.

### PKG-003 - Version pinning [MUST]

Pin Helm chart versions and application versions.

### PKG-004 - No mutable tags [MUST]

Avoid `latest` and other mutable image tags in production deployments.

## 9. Validation

### VAL-001 - YAML [MUST]

Validate all YAML syntax.

### VAL-002 - Kubernetes schemas [MUST]

Validate Kubernetes resources against the relevant API schemas.

### VAL-003 - ArgoCD schemas [MUST]

Validate Application, ApplicationSet and AppProject resources.

### VAL-004 - Security [MUST]

Check RBAC, source restrictions, destinations and security policies.

### VAL-005 - CI/CD [SHOULD]

Execute validations in Git CI/CD before merging configuration changes.

## 10. Change management

### CHG-001 - Git workflow [MUST]

All configuration changes MUST be versioned.

### CHG-002 - Merge Requests [MUST]

Changes MUST be reviewed through Merge Requests.

### CHG-003 - Traceability [MUST]

Changes MUST be traceable to an approved commit.

### CHG-004 - Deployment [MUST]

Deployments MUST be performed through ArgoCD.

Direct deployment through kubectl is not permitted as a normal deployment process.

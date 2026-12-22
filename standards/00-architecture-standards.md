
# ArgoCD GitOps Architecture Standards

Version: 1.1
Status: Single-cluster environment baseline

## 1. Architecture scope

The architecture describes the management of one on-premise Kubernetes cluster using ArgoCD and Git.

The architecture supports:
- Environment isolation within the single cluster
- Multiple tenants within the supported environments
- Helm and Kustomize
- Centralized GitOps governance

## 2. ArgoCD topology

### ARGO-001 - Single-cluster operation [MUST]

The initial platform version MUST use one Kubernetes cluster.

ArgoCD is already installed and operational in the cluster. The platform repository MUST NOT contain installation or bootstrap automation for ArgoCD.

### ARGO-002 - In-cluster destination [MUST]

ArgoCD applications MUST target the existing cluster using `https://kubernetes.default.svc` or the corresponding in-cluster destination name.

External cluster destinations MUST NOT be configured in the initial platform version.

### ARGO-003 - Centralized ArgoCD configuration [MUST]

ArgoCD configuration MUST be centrally managed for the cluster:
- Repository credentials
- AppProjects
- RBAC configuration
- Secrets management integration
- Network policies

### ARGO-004 - Namespace [MUST]

ArgoCD MUST run in a dedicated namespace, normally named `argocd`.

Application, ApplicationSet and AppProject resources MUST be centrally managed in the `argocd` namespace unless multi-namespace management has been explicitly approved.

### ARGO-005 - Bootstrap [MUST]

The bootstrap configuration MUST contain only the platform AppProject and Root Application resources required to delegate platform configuration to ArgoCD.

No ArgoCD installation manifests, cluster bootstrap automation or direct deployment commands are permitted.

## 3. Repository architecture

### REPO-001 - Separate repositories [MUST]

Platform GitOps and workload GitOps configuration MUST be stored in separate Git repositories.

### REPO-002 - Platform repository [MUST]

The initial platform version MUST use one platform GitOps repository for the single cluster.

The repository is not required to use separate directories for DEVELOPMENT, TEST, ACCEPTANCE or PRODUCTION. Its configuration structure MUST support the platform lifecycle without imposing a directory-per-environment layout.

Branch-based deployment to development or test clusters is a possible later phase, not part of the initial single-cluster scope. Introducing it requires an explicit architecture decision and corresponding updates to the single-cluster requirements.

### REPO-003 - Workload repositories [SHOULD]

Each independently managed application SHOULD have its own workload GitOps repository.

### REPO-004 - Source code separation [SHOULD]

Application source code and deployment configuration SHOULD be maintained separately.

### REPO-005 - Repository access [MUST]

ArgoCD MUST use read-only Git credentials.

### REPO-006 - Branch protection [MUST]

PRODUCTION configuration MUST be protected through Git branch protection and Merge Request approval policies.

### REPO-007 - Versioning [MUST]

PRODUCTION deployments MUST reference immutable application artifact versions.

## 4. Application standards

### APP-001 - API version [MUST]

Use `argoproj.io/v1alpha1`.

### APP-002 - Explicit project [MUST]

Every Application MUST reference an AppProject.

### APP-003 - Explicit destination [MUST]

Every Application MUST define the in-cluster destination and an explicit destination namespace.

The destination namespace MUST correspond to the application's approved namespace and isolation requirements.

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

The in-cluster destination and environment namespaces MUST be explicitly restricted.

### PROJ-004 - Cluster resources [MUST]

Cluster-scoped resources MUST be restricted to approved platform projects.

### PROJ-005 - Default project [MUST]

The default AppProject MUST NOT be used for platform workloads in any environment.

## 6. Environment and promotion standards

### ENV-001 - Environment isolation [MUST]

The repository MUST NOT be required to separate DEVELOPMENT, TEST, ACCEPTANCE and PRODUCTION configuration into dedicated directories.

The initial single-cluster design MUST isolate workloads through namespace and RBAC boundaries. Separate Kubernetes clusters are not permitted in the initial platform version.

Branch-based deployment to development or test clusters MAY be introduced in a later phase only after an explicit architecture decision updates the single-cluster scope. The branch-to-cluster mapping and access controls MUST be documented before that deployment model is enabled.

### ENV-002 - Base configuration [SHOULD]

Use a common base for reusable configuration.

### ENV-003 - Environment-specific configuration [MUST]

Where configuration differs between environments, those differences MUST be explicit and maintainable. No particular directory or branch layout is mandated.

Differences in resources, replicas, retention, credentials and policy settings MUST be explicitly documented.

### ENV-004 - Promotion order [MUST]

Where a multi-stage promotion process is used, its order MUST be documented and approved.

Changes MUST use Merge Requests and MUST NOT bypass a required preceding stage.

### ENV-005 - Immutable artifacts [MUST]

The same immutable application or platform artifact version MUST be used throughout each defined promotion process.

Mutable tags such as `latest` are prohibited for promotion between stages.

### ENV-006 - PRODUCTION approval [MUST]

If PRODUCTION deployments are introduced, changes MUST require explicit approval before promotion.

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

Network access between environment namespaces MUST be restricted according to the platform trust model.

Default-deny network policies SHOULD be used where supported, with explicit policy allowing only required traffic.

### SEC-006 - Repository access [MUST]

ArgoCD MUST use read-only repository credentials for the platform Git repository.

## 8. Helm and Kustomize

### PKG-001 - Helm [SHOULD]

Use Helm for reusable application packaging.

### PKG-002 - Kustomize [SHOULD]

Use Kustomize where overlays are appropriate.

### PKG-003 - Version pinning [MUST]

Pin Helm chart versions and application versions.

### PKG-004 - No mutable tags [MUST]

Avoid `latest` and other mutable image tags in PRODUCTION deployments.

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

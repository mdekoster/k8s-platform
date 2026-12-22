# Bootstrap Installation

Version: 1.0
Status: Initial single-cluster bootstrap

## Purpose

This document describes how to install the platform bootstrap in a Kubernetes cluster where Argo CD is already installed and operational.

The bootstrap creates:

- the `platform-bootstrap` AppProject in the `argocd` namespace
- the `platform-root` Application in the `argocd` namespace

The Root Application manages platform Applications from `argocd/applications`.

The bootstrap does not install Argo CD, create Kubernetes clusters or install platform components directly.

## Prerequisites

Before installing the bootstrap, verify that:

- one Kubernetes cluster is available
- Argo CD runs in the `argocd` namespace
- the Argo CD service account has permission to manage the `argocd` namespace
- the platform Git repository is reachable using the URL configured in the bootstrap resources
- the `main` branch contains the reviewed bootstrap resources
- Argo CD has read-only credentials for the platform Git repository, configured using an authentication method supported by the Git provider
- the change has passed YAML and architecture validation

The Git repository must not contain plaintext credentials or private keys.

## Bootstrap flow

```mermaid
flowchart TD
    A[Review and merge bootstrap] --> B[Configure read-only Git repository]
    B --> C[Import platform-bootstrap AppProject]
    C --> D[Import platform-root Application]
    D --> E[Verify Root Application health]
    E --> F[Argo CD manages platform Applications]
```

## Installation procedure

### 1. Merge the bootstrap configuration

Merge the following files through the approved Git review workflow:

- `bootstrap/platform-project.yaml`
- `bootstrap/root-application.yaml`

Do not use direct cluster deployment commands for the normal deployment process.

### 2. Configure the Git repository in Argo CD

In the existing Argo CD installation:

1. Open the repository settings.
2. Add the platform Git repository using the same URL configured in the bootstrap resources.
3. Use an authenticated read-only credential through a method supported by the Git provider.
4. Configure the credential only in Argo CD or the approved secret management system.
5. Verify the repository connection.

Do not add credentials to the Git repository.

### 3. Install the AppProject

Apply the committed `bootstrap/platform-project.yaml` resource once through the cluster administration workflow approved for initial Argo CD bootstrap.

Required AppProject settings:

- namespace: `argocd`
- name: `platform-bootstrap`
- source repository: the platform Git repository URL configured in the bootstrap resources
- destination: `https://kubernetes.default.svc`
- destination namespace: `argocd`
- cluster resources: none

The AppProject may manage only Argo CD `AppProject`, `Application` and `ApplicationSet` resources in the `argocd` namespace.

### 4. Install the Root Application

Apply the committed `bootstrap/root-application.yaml` resource once through the same approved bootstrap workflow.

Required Root Application settings:

- namespace: `argocd`
- project: `platform-bootstrap`
- source: the platform Git repository URL configured in the bootstrap resources
- revision: `main`
- path: `argocd/applications`
- destination cluster: `https://kubernetes.default.svc`
- destination namespace: `argocd`
- automated pruning: disabled
- automated self-healing: enabled

Manual one-time installation is required because the Root Application cannot reconcile itself before it exists.

### 5. Verify the bootstrap

Verify the following in Argo CD:

1. the `platform-bootstrap` AppProject is present and healthy
2. the `platform-root` Application is Synced and Healthy
3. the source revision is `main`
4. the source path is `argocd/applications`
5. the destination is `https://kubernetes.default.svc`
6. no external cluster destination is configured
7. pruning remains disabled

If `argocd/applications` contains no Application resources, the Root Application may remain Synced and Healthy with no child Applications deployed.

## Post-bootstrap operation

After successful verification:

- create platform Applications under `argocd/applications`
- keep platform configuration in Git
- use the approved Git review workflow for environment and platform changes
- restrict production changes to approved approvers
- reconcile and promote configuration only through Argo CD
- use separate repositories for consumer workload configuration

Do not use direct Kubernetes deployment commands as the normal deployment process.

## Rollback

If the bootstrap is incorrect:

1. stop the Root Application reconciliation in Argo CD
2. review and revert the invalid Git commit through the approved Git review workflow
3. restore the previous known-good bootstrap revision
4. verify AppProject restrictions and destination namespaces
5. resume reconciliation and confirm application health

Delete the bootstrap only through the approved Argo CD administration workflow. Automated pruning must not be enabled for the bootstrap phase.

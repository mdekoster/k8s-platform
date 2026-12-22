# Kubernetes APIs, Operators and CRDs

- Prefer stable upstream Kubernetes APIs for interfaces exposed to consumer teams.
- Platform Engineering may introduce and manage Kubernetes Operators and their associated CRDs.
- Operators may be used to deliver platform capabilities, such as database services, certificate management, storage and observability.
- Platform Operators and their CRDs are managed as part of the platform lifecycle.
- Consumer teams may consume operator-provided services through standardized interfaces and approved custom resources.
- Do not expose platform-specific CRDs to consumer teams unless there is a clear architectural reason.
- Document the supported APIs, CRDs and lifecycle policies.
- Assess API compatibility, upgrade paths and deprecation risks.
- Ensure that operators do not create unnecessary dependencies on a specific Kubernetes distribution.

## Operator maturity assessment

Before selecting or introducing an Operator, assess at least:

- CNCF project status and maturity level, where applicable.
- Project governance and community activity.
- Release frequency and maintenance history.
- Production adoption and reference implementations.
- Availability of enterprise support.
- Security track record and vulnerability handling.
- Kubernetes version compatibility.
- CRD stability and API version lifecycle.
- Upgrade, rollback and disaster recovery procedures.
- Backup and restore capabilities where applicable.
- Resource consumption and operational complexity.
- Dependencies on other operators or platform components.

Do not assume that CNCF membership or sandbox status automatically indicates production readiness.

Document the assessment, risks, alternatives and decision before introducing an Operator.
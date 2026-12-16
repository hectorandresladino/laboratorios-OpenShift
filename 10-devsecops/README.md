
# Red Hat OpenShift Enterprise DevSecOps

## Professional Overview

This section focuses on enterprise cloud infrastructure
security, DevSecOps, Kubernetes security, container
security, infrastructure security automation, secure
CI/CD pipelines, software supply chain security,
continuous compliance, and hybrid multi-cloud
security operations using Red Hat OpenShift.

The primary objective is to integrate security controls
throughout the infrastructure lifecycle, from design
and provisioning to monitoring, maintenance,
incident response, and continuous improvement.

## Technical Scope

- Enterprise DevSecOps
- Cloud Infrastructure Security
- Kubernetes Security
- Red Hat OpenShift Security
- Red Hat Advanced Cluster Security
- Red Hat Advanced Cluster Management
- Red Hat Trusted Artifact Signer
- Red Hat Trusted Profile Analyzer
- Red Hat Quay
- Container Security
- Container Image Security
- Container Registry Security
- Kubernetes Runtime Security
- Infrastructure as Code Security
- Infrastructure Security Automation
- Software Supply Chain Security
- Software Bill of Materials (SBOM)
- Software Composition Analysis (SCA)
- Static Application Security Testing (SAST)
- Dynamic Application Security Testing (DAST)
- Vulnerability Management
- Security Misconfiguration Detection
- Secret Detection
- Secret Management
- Identity and Access Management
- Role-Based Access Control
- Security Context Constraints
- Network Security
- Zero Trust Architecture
- Policy as Code
- Compliance as Code
- Security Gates
- Secure CI/CD Pipelines
- OpenShift Pipelines
- Tekton Chains
- OpenShift GitOps
- Argo CD
- Infrastructure Threat Detection
- Security Incident Response
- Security Information and Event Management
- Hybrid Cloud Security
- Multi-Cloud Security Operations

Feature availability depends on the OpenShift release,
installed operators, infrastructure platform,
subscriptions, and administrative permissions.

## Laboratory Roadmap

| Laboratory | Status |
|---|---|
| Enterprise DevSecOps Fundamentals | Planned |
| OpenShift Security Architecture | Planned |
| Kubernetes Security Assessment | Planned |
| Container Image Security Scanning | Planned |
| Container Registry Security | Planned |
| Red Hat Advanced Cluster Security | Planned |
| Infrastructure as Code Security | Planned |
| Terraform Security Scanning | Planned |
| Ansible Security Validation | Planned |
| Kubernetes Manifest Security | Planned |
| GitHub Secret Detection | Planned |
| Secure GitHub Actions Pipelines | Planned |
| OpenShift Pipelines Security | Planned |
| Tekton Chains and Artifact Provenance | Planned |
| Software Bill of Materials Generation | Planned |
| Container Image Signing | Planned |
| Container Signature Verification | Planned |
| Software Supply Chain Security | Planned |
| Kubernetes Runtime Security | Planned |
| OpenShift Security Context Constraints | Planned |
| Kubernetes Network Security Policies | Planned |
| Kubernetes RBAC Security Assessment | Planned |
| Policy as Code Implementation | Planned |
| Compliance Operator Assessment | Planned |
| Automated Vulnerability Management | Planned |
| Security Monitoring and Alerting | Planned |
| Automated Security Incident Response | Planned |
| Multi-Cluster Security Governance | Planned |
| Hybrid Cloud Security Architecture | Planned |
| Enterprise Multi-Cloud DevSecOps Platform | Planned |

## Advanced Practice Scenarios

- Secure Infrastructure Provisioning
- Infrastructure Security Assessment
- Secure Kubernetes Administration
- Automated Container Image Scanning
- Secure Container Registry Management
- Infrastructure Misconfiguration Detection
- Automated Secret Detection
- Automated Dependency Security Assessment
- Software Supply Chain Protection
- Software Artifact Verification
- Secure Infrastructure Pipelines
- Automated Security Gates
- Kubernetes Admission Control
- Runtime Threat Detection
- Infrastructure Vulnerability Prioritization
- Automated Security Compliance Reporting
- Continuous Infrastructure Security Monitoring
- Zero Trust Infrastructure Design
- Automated Security Incident Classification
- Controlled Security Remediation
- Multi-Cluster Security Governance
- Hybrid Cloud Security Management
- Multi-Cloud Security Operations Center

## Enterprise Security Tools

| Technology | Purpose |
|---|---|
| Advanced Cluster Security | Kubernetes security management |
| Advanced Cluster Management | Multi-cluster governance |
| Compliance Operator | OpenShift compliance assessment |
| Red Hat Quay | Enterprise container registry |
| Clair | Container vulnerability analysis |
| Trivy | Vulnerability and configuration scanning |
| Checkov | Infrastructure as Code security |
| Gitleaks | Secret detection |
| Semgrep | Static security analysis |
| SonarQube | Code quality and security analysis |
| OWASP ZAP | Authorized web security testing |
| OWASP Dependency-Check | Dependency vulnerability analysis |
| Syft | Software Bill of Materials generation |
| Grype | Software vulnerability scanning |
| Cosign | Artifact signing and verification |
| Sigstore | Software supply chain trust |
| Trusted Artifact Signer | Enterprise artifact signing |
| Trusted Profile Analyzer | Software supply chain analysis |
| Tekton Chains | Pipeline provenance and signing |
| Open Policy Agent | Policy as Code |
| Gatekeeper | Kubernetes admission policies |
| Kyverno | Kubernetes policy management |
| Falco | Runtime threat detection |
| Vault | Centralized secret management |
| External Secrets Operator | External secret integration |
| Prometheus | Infrastructure security metrics |
| Alertmanager | Security alert notifications |
| GitHub Actions | Automated security validation |
| OpenShift Pipelines | Secure pipeline orchestration |
| OpenShift GitOps | Declarative configuration management |
| Ansible | Security operations automation |

Tools are proposed alternatives and integrations.
Not every tool must be installed in the same cluster.

## Enterprise DevSecOps Architecture

- Infrastructure Security Design Layer
- Source Control Security Layer
- Identity and Access Security Layer
- Infrastructure as Code Security Layer
- Automated Security Testing Layer
- Software Supply Chain Security Layer
- Container Registry Security Layer
- Artifact Signing and Verification Layer
- Infrastructure Deployment Security Layer
- Kubernetes Admission Control Layer
- Runtime Security Layer
- Continuous Compliance Layer
- Security Monitoring Layer
- Security Incident Response Layer
- Multi-Cloud Security Governance Layer

## DevSecOps Principles

- Security by Design
- Shift-Left Security
- Continuous Security
- Defense in Depth
- Principle of Least Privilege
- Zero Trust Architecture
- Secure Infrastructure Configuration
- Infrastructure Security Automation
- Continuous Vulnerability Management
- Secure Software Supply Chain
- Infrastructure Change Traceability
- Continuous Compliance
- Security Observability
- Risk-Based Security Management
- Continuous Security Improvement

## Red Hat Advanced Cluster Security

- Central Services
- Secured Cluster Services
- Sensor
- Collector
- Admission Control
- Vulnerability Management
- Container Image Risk Assessment
- Deployment Risk Assessment
- Kubernetes Configuration Assessment
- Runtime Security Monitoring
- Network Graph Analysis
- Network Policy Assessment
- Security Policy Management
- Security Violation Detection
- Security Compliance Assessment
- Security Risk Prioritization
- Security Reporting
- Multi-Cluster Security Management

Advanced Cluster Security requires compatible
infrastructure, permissions, and applicable
subscription entitlements.

## Container Security

- Secure Container Base Images
- Red Hat Universal Base Images
- Minimal Container Images
- Container Image Hardening
- Non-Root Container Execution
- Restricted Linux Capabilities
- Read-Only Root Filesystems
- Container Resource Limits
- Container Vulnerability Scanning
- Container Image Provenance
- Container Image Signing
- Container Image Verification
- Container Registry Access Control
- Container Runtime Security
- Container Security Monitoring

## Container Image Security Scanning

- Operating System Package Vulnerabilities
- Application Dependency Vulnerabilities
- Common Vulnerabilities and Exposures (CVE)
- Common Vulnerability Scoring System (CVSS)
- Exploitability Assessment
- Vulnerability Severity Classification
- Vulnerability Remediation Planning
- Container Image Security Reporting
- Vulnerability Exception Management
- Continuous Container Image Assessment

Example local validation commands:

    trivy image registry.access.redhat.com/ubi9/ubi-minimal:latest

    grype registry.access.redhat.com/ubi9/ubi-minimal:latest

These commands may download container images
and vulnerability databases.

Production implementations should use approved
container images pinned by digest.

## Container Registry Security

- Red Hat Quay
- OpenShift Integrated Image Registry
- Registry Authentication
- Registry Authorization
- Registry Access Policies
- Registry TLS Configuration
- Private Container Repositories
- Robot Accounts
- Container Image Vulnerability Scanning
- Container Image Retention Policies
- Container Image Replication
- Container Image Provenance
- Container Registry Audit Logs
- Registry Backup and Recovery

## Infrastructure as Code Security

- Terraform Security Assessment
- OpenTofu Security Assessment
- Ansible Playbook Security
- Kubernetes Manifest Security
- Helm Chart Security
- Kustomize Configuration Security
- Infrastructure Misconfiguration Detection
- Infrastructure Secret Detection
- Infrastructure Policy Validation
- Infrastructure Access Control Assessment
- Infrastructure Encryption Assessment
- Infrastructure Network Security Assessment
- Infrastructure Security Reporting

## Infrastructure Security Validation

Example local validation commands:

    checkov -d .
    trivy config .
    gitleaks git
    terraform fmt -check -recursive
    terraform validate
    ansible-lint

These commands require compatible tools and
the corresponding infrastructure files.

Security scanning does not guarantee that
infrastructure is free from vulnerabilities.

## Kubernetes Security Architecture

- Kubernetes API Server Security
- Kubernetes Authentication
- Kubernetes Authorization
- Kubernetes RBAC
- Service Account Security
- Admission Control
- Pod Security Admission
- OpenShift Security Context Constraints
- Namespace Isolation
- Network Policies
- Container Runtime Security
- Node Security
- Kubernetes Secret Management
- Kubernetes Audit Logging
- Kubernetes Certificate Management
- Kubernetes Control Plane Security

## OpenShift Security Context Constraints

- Restricted Security Profiles
- Non-Root Container Execution
- Privileged Container Restrictions
- Linux Capability Restrictions
- SELinux Security Contexts
- User ID Restrictions
- Filesystem Group Restrictions
- Host Network Restrictions
- Host Path Restrictions
- Host Process Namespace Restrictions
- Seccomp Profiles
- Service Account Permissions

OpenShift Security Context Constraints and
Kubernetes Pod Security Admission are distinct
security mechanisms.

Custom SCC permissions require administrative
review and explicit authorization.

## Example Secure Container Configuration

    apiVersion: v1
    kind: Pod
    metadata:
      name: secure-infrastructure-lab
      namespace: infrastructure-lab
    spec:
      automountServiceAccountToken: false
      restartPolicy: Never
      securityContext:
        runAsNonRoot: true
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: secure-container
          image: registry.access.redhat.com/ubi9/ubi-minimal:latest
          command:
            - /bin/sh
            - -c
            - echo "Secure container example"
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop:
                - ALL
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 100m
              memory: 128Mi

This manifest is illustrative and has not been
deployed or validated against an OpenShift cluster.

Image compatibility, namespace availability,
SCC requirements, and runtime behavior must
be validated before deployment.

## Identity and Access Security

- OpenShift OAuth
- Enterprise Identity Providers
- OpenID Connect
- LDAP Integration
- Kubernetes Service Accounts
- Role-Based Access Control
- Role and ClusterRole Resources
- RoleBinding and ClusterRoleBinding Resources
- Least Privilege Access
- Short-Lived Authentication Tokens
- Workload Identity
- Privileged Access Management
- Infrastructure Access Reviews
- Excessive Permission Detection
- Identity Lifecycle Management
- Infrastructure Access Auditing

## Network Security

- Kubernetes Network Policies
- Namespace Network Isolation
- Ingress Traffic Restrictions
- Egress Traffic Restrictions
- OVN-Kubernetes Security
- EgressFirewall
- TLS Communication
- Mutual TLS
- Service Mesh Security
- Ingress Controller Security
- OpenShift Route Security
- DNS Security
- Network Traffic Monitoring
- Network Segmentation
- Zero Trust Network Architecture

## Example Network Security Policy

    apiVersion: networking.k8s.io/v1
    kind: NetworkPolicy
    metadata:
      name: default-deny-ingress
      namespace: infrastructure-lab
    spec:
      podSelector: {}
      policyTypes:
        - Ingress

This policy denies ingress traffic to selected
pods unless other applicable policies allow it.

It may interrupt legitimate connectivity.

Deployment requires an authorized isolated
namespace and a reviewed connectivity plan.

## Secret Management

- Kubernetes Secret Resources
- Secret Encryption at Rest
- External Secret Management
- HashiCorp Vault
- External Secrets Operator
- Secrets Store CSI Driver
- Ansible Vault
- GitHub Actions Secrets
- Short-Lived Credentials
- Credential Rotation
- Secret Access Control
- Secret Access Auditing
- Secret Exposure Detection
- Secret Lifecycle Management

Base64 encoding is not encryption.

Real credentials, kubeconfig files, pull secrets,
private keys, and authentication tokens must
never be committed to public repositories.

## Software Supply Chain Security

- Source Code Integrity
- Dependency Integrity
- Trusted Build Environments
- Software Component Inventory
- Software Bill of Materials
- Software Artifact Provenance
- Software Artifact Signing
- Software Signature Verification
- Container Image Integrity
- Trusted Container Registries
- Dependency Vulnerability Management
- Build Pipeline Integrity
- Supply Chain Risk Assessment
- Software Artifact Traceability
- Secure Artifact Distribution

## Software Bill of Materials (SBOM)

- Software Component Identification
- Package Dependency Inventory
- Container Image Component Inventory
- SPDX Format
- CycloneDX Format
- SBOM Generation
- SBOM Validation
- SBOM Storage
- SBOM Vulnerability Correlation
- Software License Assessment
- Software Component Traceability
- Continuous SBOM Assessment

Example local SBOM generation:

    syft dir:. -o cyclonedx-json > sbom.json

    grype sbom:sbom.json

Generated SBOM files must be reviewed before
publication to avoid disclosing confidential
software components or internal paths.

## Artifact Signing and Verification

- Sigstore
- Cosign
- Key-Based Artifact Signing
- Keyless Artifact Signing
- OpenID Connect Identity Verification
- Artifact Signature Verification
- Trusted Certificate Authorities
- Transparency Logs
- Container Image Digest Verification
- Artifact Attestations
- Build Provenance
- Signature Verification Policies
- Trusted Artifact Signer
- Secure Artifact Promotion

Signing and verification procedures must
validate the expected artifact identity,
issuer, trust policy, and image digest.

## Tekton Chains

- Pipeline Artifact Provenance
- TaskRun Provenance
- PipelineRun Provenance
- Artifact Attestations
- Artifact Signature Generation
- Provenance Storage
- Trusted Build Workflows
- Software Supply Chain Verification
- Pipeline Security Auditing

Tekton Chains requires compatible OpenShift
Pipelines components and security configuration.

## Secure CI/CD Pipeline

1. Infrastructure Code Development
2. Source Control Validation
3. Pull Request Security Review
4. Secret Detection
5. Static Security Analysis
6. Dependency Vulnerability Assessment
7. Infrastructure as Code Security Scanning
8. Container Image Build
9. Container Image Vulnerability Scanning
10. Software Bill of Materials Generation
11. Software Artifact Signing
12. Build Provenance Generation
13. Security Policy Validation
14. Security Gate Evaluation
15. Manual Infrastructure Deployment Approval
16. Artifact Signature Verification
17. Authorized Infrastructure Deployment
18. Runtime Security Monitoring
19. Continuous Compliance Assessment
20. Security Evidence Collection

## GitHub Actions Security

- Restricted Workflow Permissions
- Pull Request Security Validation
- Dependency Review
- Dependabot
- Secret Scanning
- Push Protection
- Code Scanning
- CodeQL for Supported Languages
- Third-Party Action Version Pinning
- Protected Deployment Environments
- OpenID Connect Federation
- Short-Lived Cloud Credentials
- Secure Workflow Artifacts
- Workflow Execution Auditing
- Infrastructure Security Gates

Security feature availability depends on the
GitHub plan, repository visibility, and settings.

## OpenShift Pipelines Security

- Tekton Task Security
- Tekton Pipeline Security
- Pipeline Service Accounts
- Pipeline Role-Based Access Control
- Pipeline Credential Management
- Trusted Build Images
- Pipeline Workspace Security
- Pipeline Network Isolation
- Pipeline Artifact Security
- Pipeline Vulnerability Scanning
- Pipeline Provenance
- Pipeline Security Auditing

## OpenShift GitOps Security

- Argo CD Authentication
- Argo CD Authorization
- Git Repository Access Control
- Restricted AppProjects
- Approved Source Repositories
- Approved Destination Clusters
- Namespace Deployment Restrictions
- GitOps Secret Management
- GitOps Configuration Security
- GitOps Change Approval
- Configuration Drift Detection
- GitOps Security Auditing

Automatic synchronization and resource pruning
must be reviewed before being enabled.

## Policy as Code

- Open Policy Agent
- Gatekeeper
- Kyverno
- Kubernetes Admission Policies
- Infrastructure Configuration Policies
- Approved Container Registries
- Required Container Image Signatures
- Privileged Container Restrictions
- Required Resource Limits
- Required Resource Labels
- Network Security Requirements
- Infrastructure Encryption Requirements
- Infrastructure Access Restrictions
- Policy Violation Reporting
- Policy Exception Management

Policies should initially be evaluated in
audit mode where supported.

Enforcement requires compatibility testing
and an approved rollout plan.

## Runtime Security

- Kubernetes Runtime Monitoring
- Container Process Monitoring
- Unexpected Process Detection
- Unauthorized Network Connection Detection
- Container Filesystem Monitoring
- Privileged Container Detection
- Suspicious Container Behavior Detection
- Runtime Security Policy Violations
- Runtime Security Alerting
- Runtime Incident Classification
- Runtime Security Evidence Collection
- Controlled Runtime Incident Response

Runtime security tools may require privileged
components and cluster-level permissions.

## Vulnerability Management

- Infrastructure Asset Discovery
- Vulnerability Identification
- Vulnerability Severity Assessment
- Exploitability Assessment
- Business Impact Assessment
- Vulnerability Prioritization
- Vulnerability Remediation Planning
- Security Patch Management
- Vulnerability Exception Management
- Remediation Validation
- Vulnerability Lifecycle Tracking
- Security Risk Reporting
- Continuous Vulnerability Assessment

Vulnerability prioritization should consider
exposure, exploitability, asset criticality,
and business impact, not only CVSS scores.

## Compliance as Code

- OpenShift Compliance Operator
- Security Content Automation Protocol
- Compliance Profiles
- Compliance Scans
- Compliance Scan Results
- Compliance Findings
- Infrastructure Configuration Assessment
- Compliance Remediation Planning
- Compliance Evidence Collection
- Compliance Exception Management
- Continuous Compliance Reporting
- Multi-Cluster Compliance Governance

Automated compliance remediation must remain
disabled until explicitly reviewed and approved.

## Security and Compliance Frameworks

- CIS Kubernetes Benchmark
- CIS Red Hat OpenShift Benchmark
- NIST Cybersecurity Framework
- NIST SP 800-53
- NIST SP 800-190
- NIST Secure Software Development Framework
- ISO/IEC 27001
- ISO/IEC 27002
- OWASP Top 10
- OWASP Kubernetes Top 10
- SLSA Supply Chain Security Framework
- MITRE ATT&CK for Containers
- Zero Trust Architecture

Framework alignment does not constitute
formal compliance or certification.

## Security Monitoring and Observability

- Security Event Collection
- Kubernetes Audit Logs
- OpenShift Infrastructure Logs
- Container Security Events
- Container Runtime Events
- Security Policy Violations
- Vulnerability Management Metrics
- Infrastructure Compliance Metrics
- Security Pipeline Metrics
- Authentication Failure Monitoring
- Authorization Failure Monitoring
- Certificate Expiration Monitoring
- Network Security Monitoring
- Security Alert Correlation
- Security Dashboard Development

## Security Incident Response

1. Security Event Detection
2. Security Alert Collection
3. Security Event Classification
4. Infrastructure Impact Assessment
5. Security Incident Prioritization
6. Authorized Evidence Collection
7. Security Incident Investigation
8. Containment Planning
9. Remediation Approval
10. Controlled Security Remediation
11. Infrastructure Recovery Validation
12. Post-Incident Analysis
13. Security Incident Documentation
14. Continuous Security Improvement

Incident response must preserve evidence
and follow approved organizational procedures.

## Security Operations Automation

- Ansible Security Automation
- Python Security Reporting
- Automated Infrastructure Assessment
- Automated Vulnerability Reporting
- Automated Compliance Reporting
- Automated Certificate Monitoring
- Automated Access Reviews
- Automated Security Event Processing
- Event-Driven Ansible
- Security Incident Notification
- Security Remediation Recommendations
- Controlled Security Remediation
- Security Evidence Automation

High-impact security remediation requires
explicit authorization and rollback planning.

## Hybrid and Multi-Cloud Security

- Microsoft Azure Security
- Amazon AWS Security
- Red Hat OpenShift Security
- Microsoft Defender for Cloud
- Microsoft Entra ID
- Microsoft Sentinel
- AWS Security Hub
- Amazon GuardDuty
- AWS Identity and Access Management
- AWS Inspector
- Red Hat Advanced Cluster Security
- Red Hat Advanced Cluster Management
- Azure Red Hat OpenShift
- Red Hat OpenShift Service on AWS
- Hybrid Cloud Identity Integration
- Multi-Cloud Security Monitoring
- Multi-Cloud Security Governance
- Multi-Cloud Vulnerability Management
- Multi-Cloud Compliance Reporting

## Security Testing Strategy

### Static Security Testing

- Infrastructure as Code Scanning
- Kubernetes Manifest Scanning
- Secret Detection
- Static Code Security Analysis
- Dependency Security Analysis
- Container Configuration Assessment

### Supply Chain Security Testing

- SBOM Generation
- Dependency Vulnerability Assessment
- Artifact Signature Verification
- Artifact Provenance Validation
- Container Image Integrity Validation

### Runtime Security Testing

- Authorized Container Security Assessment
- Network Policy Validation
- RBAC Permission Validation
- Runtime Security Policy Validation
- Security Alert Validation

### Compliance Testing

- Configuration Compliance Assessment
- Security Policy Validation
- Infrastructure Control Assessment
- Compliance Evidence Validation

Security testing must be performed only
against owned or explicitly authorized
laboratory environments.

## Enterprise Security Diagnostic Tools

| Command or Tool | Purpose |
|---|---|
| oc whoami | Inspect authenticated identity |
| oc auth can-i | Assess resource permissions |
| oc get scc | Inspect security context constraints |
| oc get networkpolicy -A | Inspect network security policies |
| oc get clusterroles | Inspect cluster-level roles |
| oc get rolebindings -A | Inspect namespace role assignments |
| oc get clusterrolebindings | Inspect cluster role assignments |
| oc get events -A | Inspect cluster events |
| oc get compliancechecks -A | Inspect available compliance results |
| trivy config . | Scan infrastructure configuration |
| trivy image | Scan container images |
| checkov -d . | Scan Infrastructure as Code |
| gitleaks git | Detect secrets in Git history |
| syft | Generate software component inventory |
| grype | Scan software vulnerabilities |
| cosign verify | Verify artifact signatures |
| conftest test | Validate configuration policies |
| semgrep scan | Perform static security analysis |

Compliance-related API resources depend on
the installed Compliance Operator version.

Commands accessing infrastructure require
appropriate permissions and authorization.

## Recommended Directory Structure

    10-devsecops/
        README.md
        architecture/
        diagrams/
        advanced-cluster-security/
            policies/
            vulnerability-management/
            runtime-security/
        container-security/
            image-hardening/
            image-scanning/
            registry-security/
        infrastructure-security/
            terraform/
            ansible/
            kubernetes/
            helm/
        identity-security/
            rbac/
            service-accounts/
            access-reviews/
        network-security/
            network-policies/
            zero-trust/
        scc/
        secrets-management/
            vault/
            external-secrets/
        security-scanning/
            trivy/
            checkov/
            gitleaks/
            semgrep/
            sonarqube/
        supply-chain-security/
            sbom/
            cosign/
            sigstore/
            provenance/
            attestations/
        trusted-artifact-signer/
        trusted-profile-analyzer/
        pipelines/
            tekton/
            tekton-chains/
            security-gates/
        gitops-security/
            argocd/
            appprojects/
        policy-as-code/
            opa/
            gatekeeper/
            kyverno/
        compliance/
            compliance-operator/
            cis/
            nist/
            iso27001/
        runtime-security/
            falco/
        monitoring/
        vulnerability-management/
        incident-response/
        security-automation/
            ansible/
            python/
        hybrid-cloud/
            azure/
            aws/
        multi-cluster-security/
        multi-cloud-security/
        runbooks/
        tests/
            static/
            security/
            integration/
        troubleshooting/
        evidence/
        documentation/

GitHub Actions workflows should be stored in
the repository-level .github/workflows/ directory.

## Certification and Training Alignment

- Red Hat Certified System Administrator (RHCSA)
- Red Hat Certified Engineer (RHCE)
- Red Hat Certified OpenShift Administrator (EX280)
- Red Hat OpenShift Administration Training
- Red Hat OpenShift Security Training
- Red Hat Advanced Cluster Security Training
- Red Hat Ansible Automation Platform Training
- Certified Kubernetes Administrator (CKA)
- Certified Kubernetes Security Specialist (CKS)
- Kubernetes and Cloud Native Security Associate (KCSA)
- Microsoft Azure Administrator Associate (AZ-104)
- Microsoft Cloud Security Training
- Microsoft Security Operations Analyst (SC-200)
- Microsoft Identity and Access Administrator (SC-300)
- AWS Certified Security - Specialty
- AWS Certified DevOps Engineer - Professional
- HashiCorp Terraform Associate
- Certified Ethical Hacker (CEH)
- ISO/IEC 27001 Security Management

These references represent learning objectives
and do not imply certification achievement.

## Key Performance Indicators (KPIs)

- Infrastructure Security Scan Coverage
- Container Image Security Scan Coverage
- Critical Vulnerability Count
- High Severity Vulnerability Count
- Vulnerability Remediation Time
- Infrastructure Misconfiguration Count
- Secret Exposure Count
- Security Policy Compliance Rate
- Signed Artifact Coverage
- SBOM Coverage
- Security Pipeline Success Rate
- Security Gate Failure Rate
- Runtime Security Alert Count
- Mean Time to Detect (MTTD)
- Mean Time to Respond
- Mean Time to Remediate
- Infrastructure Compliance Rate
- Security Automation Coverage
- Multi-Cloud Security Coverage

## Cost and Resource Management

- Security Infrastructure Cost Assessment
- Security Scanner Resource Consumption
- Container Registry Storage Optimization
- Security Log Retention Management
- Security Monitoring Resource Optimization
- Security Subscription Assessment
- Security Pipeline Execution Optimization
- Vulnerability Scanning Schedule Optimization
- Multi-Cloud Security Cost Assessment
- Laboratory Resource Cleanup

Enterprise security products may require
commercial subscriptions or additional
infrastructure resources.

## Laboratory Execution Policy

- Design security architecture before deployment
- Develop security configurations locally
- Use synthetic infrastructure and test data
- Use isolated and authorized environments
- Use OpenShift Local where supported
- Use Developer Sandbox within available permissions
- Validate infrastructure security locally
- Never publish real infrastructure credentials
- Never publish sensitive kubeconfig files
- Never publish private signing keys
- Never publish OpenShift pull secrets
- Never publish confidential security findings
- Never hardcode cloud credentials
- Never bypass security controls
- Never scan unauthorized infrastructure
- Disable automatic cloud deployment
- Disable automatic destructive remediation
- Require approval for infrastructure changes
- Review security findings before remediation
- Review infrastructure costs before deployment
- Avoid unnecessary paid cloud infrastructure
- Remove authorized temporary laboratory resources
- Verify resource cleanup after testing

## Validation and Evidence

Each laboratory should document:

- Enterprise security architecture diagrams
- Infrastructure security requirements
- Infrastructure threat models
- Infrastructure security configurations
- Kubernetes security manifests
- Security Context Constraints assessments
- Network security policies
- RBAC permission assessments
- Container security configurations
- Container vulnerability scanning results
- Infrastructure as Code scanning results
- Secret detection results
- Static security analysis results
- Dependency vulnerability reports
- Software Bill of Materials
- Artifact signing evidence
- Artifact verification evidence
- Software provenance evidence
- Security pipeline configurations
- Security gate validation results
- Policy as Code validation results
- Compliance assessment results
- Runtime security monitoring evidence
- Vulnerability remediation procedures
- Security incident response runbooks
- Security automation scripts
- Sanitized security dashboards
- Infrastructure cost assessments
- Resource cleanup procedures
- Lessons learned

## Official Learning Resources

- Red Hat OpenShift Documentation:
  https://docs.redhat.com/en/documentation/openshift_container_platform/

- Red Hat Advanced Cluster Security:
  https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/

- Red Hat Advanced Cluster Management:
  https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/

- Red Hat Quay:
  https://docs.redhat.com/en/documentation/red_hat_quay/

- Red Hat OpenShift Pipelines:
  https://docs.redhat.com/en/documentation/red_hat_openshift_pipelines/

- Kubernetes Security:
  https://kubernetes.io/docs/concepts/security/

- Trivy:
  https://trivy.dev/

- Checkov:
  https://www.checkov.io/

- Gitleaks:
  https://github.com/gitleaks/gitleaks

- Syft:
  https://github.com/anchore/syft

- Grype:
  https://github.com/anchore/grype

- Sigstore:
  https://docs.sigstore.dev/

- Tekton:
  https://tekton.dev/docs/

- Open Policy Agent:
  https://www.openpolicyagent.org/

- Kyverno:
  https://kyverno.io/

- Falco:
  https://falco.org/

- OWASP:
  https://owasp.org/

- SLSA:
  https://slsa.dev/

- NIST Cybersecurity Framework:
  https://www.nist.gov/cyberframework

- GitHub Security:
  https://docs.github.com/en/code-security

## Status

Under development.

---

Cloud Security | DevSecOps | Red Hat OpenShift |
Kubernetes Security | Infrastructure Security |
Advanced Cluster Security | Container Security |
Software Supply Chain Security | Zero Trust |
Security Automation | Compliance as Code |
Policy as Code | Hybrid Cloud | Multi-Cloud

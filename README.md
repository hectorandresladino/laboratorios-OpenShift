[![Infrastructure Security](https://github.com/hectorandresladino/laboratorios-OpenShift/actions/workflows/infrastructure-security.yml/badge.svg?branch=main)](https://github.com/hectorandresladino/laboratorios-OpenShift/actions/workflows/infrastructure-security.yml)
# Red Hat OpenShift | Cloud Engineering Laboratories

![OpenShift](https://img.shields.io/badge/Red_Hat_OpenShift-EE0000?style=for-the-badge&logo=redhatopenshift&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Red Hat](https://img.shields.io/badge/Red_Hat-EE0000?style=for-the-badge&logo=redhat&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white)
![Security](https://img.shields.io/badge/Container_Security-008000?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-In_Development-orange?style=for-the-badge)

## Professional Overview

This repository is a professional cloud and platform engineering portfolio focused on Red Hat OpenShift, Kubernetes infrastructure, enterprise container platforms, cluster administration, security, and infrastructure automation.

The objective is to document practical infrastructure and platform engineering scenarios aligned with enterprise requirements, hybrid cloud architectures, and industry best practices.

## Technical Focus

- Red Hat OpenShift Enterprise Infrastructure
- Kubernetes Cluster Administration
- Linux System Administration
- Hybrid and Multi-Cloud Infrastructure
- Container Platform Operations
- Cluster Networking
- Persistent Storage Management
- Identity and Access Management
- Container and Kubernetes Security
- Infrastructure as Code (IaC)
- GitOps and Infrastructure Automation
- Monitoring and Observability
- High Availability and Disaster Recovery
- Platform Engineering and DevSecOps

## Reference Architecture

```mermaid
flowchart TD
    A[Enterprise Hybrid Cloud] --> B[OpenShift Cluster]
    B --> C[Control Plane Nodes]
    B --> D[Worker Nodes]
    C --> E[Kubernetes API Server]
    C --> F[etcd]
    D --> G[Application Workloads]
    D --> H[Infrastructure Workloads]
    B --> I[Ingress Controller]
    I --> G
    B --> J[Cluster Networking]
    B --> K[Persistent Storage]
    B --> L[RBAC and SCC]
    B --> M[Prometheus and Alertmanager]
    B --> N[OpenShift GitOps]
    B --> O[OpenShift Pipelines]
    B --> P[Container Registry]
```

## Laboratory Roadmap

### Level 1 - OpenShift Infrastructure Fundamentals

| ID | Laboratory | Status |
|---|---|---|
| OCP-LAB-001 | Linux and Container Fundamentals | Planned |
| OCP-LAB-002 | OpenShift CLI and Web Console | Planned |
| OCP-LAB-003 | Projects and Namespaces | Planned |
| OCP-LAB-004 | Pods and Deployments | Planned |
| OCP-LAB-005 | Services and Routes | Planned |
| OCP-LAB-006 | Container Image Management | Planned |

### Level 2 - Enterprise Platform Administration

| ID | Laboratory | Status |
|---|---|---|
| OCP-LAB-007 | RBAC and Service Accounts | Planned |
| OCP-LAB-008 | Network Policies | Planned |
| OCP-LAB-009 | Persistent Volumes and Claims | Planned |
| OCP-LAB-010 | ConfigMaps and Secrets | Planned |
| OCP-LAB-011 | Resource Quotas and Limits | Planned |
| OCP-LAB-012 | Cluster Monitoring and Logging | Planned |
| OCP-LAB-013 | Operators and Operator Lifecycle Manager | Planned |
| OCP-LAB-014 | Security Context Constraints | Planned |

### Level 3 - Advanced Platform Engineering

| ID | Laboratory | Status |
|---|---|---|
| OCP-LAB-015 | Enterprise Cluster Architecture | Planned |
| OCP-LAB-016 | Cluster Installation and Configuration | Planned |
| OCP-LAB-017 | Node Administration and MachineConfig | Planned |
| OCP-LAB-018 | Workload Scaling and Scheduling | Planned |
| OCP-LAB-019 | Ansible Infrastructure Automation | Planned |
| OCP-LAB-020 | Terraform Infrastructure Provisioning | Planned |
| OCP-LAB-021 | OpenShift GitOps and Argo CD | Planned |
| OCP-LAB-022 | OpenShift Pipelines and Tekton | Planned |
| OCP-LAB-023 | Cluster Backup and Disaster Recovery | Planned |
| OCP-LAB-024 | Multi-Cluster Management | Planned |
| OCP-LAB-025 | Advanced Cluster Security and Compliance | Planned |

## Infrastructure Automation

Planned automation technologies:

- Ansible
- Terraform
- OpenShift CLI (oc)
- Kubernetes CLI (kubectl)
- Bash
- YAML
- Helm
- Kustomize
- Argo CD
- Tekton
- GitHub Actions

## Laboratory Documentation Standard

Each laboratory is intended to include:

- Business scenario
- Technical objectives
- Architecture diagram
- Infrastructure requirements
- Step-by-step implementation
- Security considerations
- Infrastructure automation manifests
- Validation and testing
- Implementation evidence
- Troubleshooting
- Resource consumption
- Resource cleanup
- Lessons learned

## Security and Governance

This repository promotes:

- Zero Trust principles
- Least Privilege Access
- Role-Based Access Control
- Security Context Constraints
- Network Segmentation
- Container Image Security
- Secrets Management
- Cluster Security and Compliance
- Continuous Monitoring
- Responsible Vulnerability Disclosure

For additional information, review the [Security Policy](SECURITY.md).

## Certification Alignment

The laboratory roadmap supports preparation for:

- Red Hat Certified System Administrator (RHCSA)
- Red Hat Certified Engineer (RHCE)
- Red Hat Certified OpenShift Administrator
- Certified Kubernetes Administrator (CKA)
- Certified Kubernetes Security Specialist (CKS)

## Multi-Cloud Engineering Portfolio

| Platform | Repository |
|---|---|
| Microsoft Azure | [Azure Laboratories](https://github.com/hectorandresladino/laboratorios-Azure) |
| Amazon Web Services | [AWS Laboratories](https://github.com/hectorandresladino/laboratorios-AWS) |
| Red Hat OpenShift | [OpenShift Laboratories](https://github.com/hectorandresladino/laboratorios-OpenShift) |

## Maintainer

**Hector Andres Ladino Torres**

Systems Engineer | PhD in Engineering | University Professor

Cloud Infrastructure | Enterprise Infrastructure | Cloud Security | Automation | DevOps

- [GitHub Professional Portfolio](https://github.com/hectorandresladino)
- [LinkedIn Professional Profile](https://www.linkedin.com/in/hector-andr%C3%A9s-ladino-torres-21a97030/)

## Disclaimer

This repository is intended for educational and professional demonstration purposes.

All infrastructure configurations must be reviewed before production deployment.

Cluster-level administrative laboratories require an authorized environment with appropriate permissions.

Laboratory resources should be removed after validation.

---

**Cloud Engineering | Platform Engineering | Infrastructure | Security | Automation**

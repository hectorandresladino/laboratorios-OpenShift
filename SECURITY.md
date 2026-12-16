
# Red Hat OpenShift Security Policy

## Overview

This repository contains educational and practical laboratories focused on Red Hat OpenShift, Kubernetes, Linux, Container Infrastructure, Platform Engineering, and DevSecOps.

## Security Scope

- Red Hat OpenShift
- Kubernetes
- Linux Security
- Podman
- Container Security
- Role-Based Access Control (RBAC)
- Security Context Constraints (SCC)
- Network Policies
- Kubernetes Secrets
- Container Image Scanning
- OpenShift Routes and TLS
- CI/CD Pipelines
- GitOps
- Infrastructure Automation

## Security Guidelines

- Apply the principle of least privilege.
- Avoid privileged containers unless strictly required.
- Run containers as non-root whenever possible.
- Never publish cluster credentials or access tokens.
- Protect Kubernetes and OpenShift secrets.
- Use trusted container images.
- Review container image vulnerabilities.
- Implement network segmentation.
- Protect routes using TLS where appropriate.
- Review deployment manifests before execution.
- Remove temporary laboratory resources after validation.

## Supported Versions

The current main branch contains the maintained laboratory documentation and infrastructure examples.

## Reporting a Vulnerability

Report security vulnerabilities privately through GitHub's private vulnerability reporting feature.

Do not publicly disclose cluster credentials, kubeconfig files, tokens, or sensitive configuration information.

## Responsible Disclosure

Security reports will be reviewed according to their severity, impact, and remediation requirements.

## Maintainer

Hector Andres Ladino Torres

OpenShift | Kubernetes | Platform Engineering | Container Security | DevSecOps

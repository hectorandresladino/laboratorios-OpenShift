
# Red Hat OpenShift Enterprise Monitoring and Observability

## Professional Overview

This section focuses on enterprise Kubernetes infrastructure
monitoring, cluster observability, centralized logging,
distributed tracing, performance management, infrastructure
availability, incident management, Site Reliability
Engineering (SRE), and automated cloud operations
in Red Hat OpenShift Container Platform.

## Technical Scope

- OpenShift Monitoring Stack
- Kubernetes Infrastructure Monitoring
- Cluster Monitoring Operator
- Prometheus Operator
- Prometheus
- Prometheus Query Language (PromQL)
- Alertmanager
- Grafana
- Thanos
- Node Exporter
- Kube-State-Metrics
- User Workload Monitoring
- ServiceMonitor
- PodMonitor
- PrometheusRule
- OpenShift Logging
- Loki
- LokiStack
- Vector Log Collector
- ClusterLogForwarder
- OpenTelemetry
- OpenTelemetry Collector
- Distributed Tracing
- Grafana Tempo
- Network Observability Operator
- Infrastructure Performance Monitoring
- Infrastructure Capacity Monitoring
- Infrastructure Health Assessment
- Centralized Event Management
- Site Reliability Engineering (SRE)
- Service Level Indicators (SLIs)
- Service Level Objectives (SLOs)
- Service Level Agreements (SLAs)
- Error Budgets
- Incident Management
- Root Cause Analysis
- Infrastructure Monitoring Automation
- Hybrid Cloud Observability
- Multi-Cluster Observability

Feature availability depends on the OpenShift version,
installed operators, infrastructure platform,
subscriptions, and administrative permissions.

## Laboratory Roadmap

| Laboratory | Status |
|---|---|
| OpenShift Monitoring Architecture | Planned |
| Cluster Infrastructure Monitoring | Planned |
| Prometheus Metrics Collection | Planned |
| PromQL Infrastructure Queries | Planned |
| Alertmanager Configuration | Planned |
| Infrastructure Monitoring Dashboards | Planned |
| User Workload Monitoring | Planned |
| ServiceMonitor and PodMonitor Configuration | Planned |
| Infrastructure Alerting Rules | Planned |
| OpenShift Centralized Logging | Planned |
| Loki and Vector Log Management | Planned |
| OpenTelemetry Configuration | Planned |
| Distributed Infrastructure Tracing | Planned |
| Network Infrastructure Observability | Planned |
| Cluster Performance Monitoring | Planned |
| Infrastructure Capacity Planning | Planned |
| SRE and Service Level Objectives | Planned |
| Infrastructure Incident Management | Planned |
| Automated Monitoring Infrastructure | Planned |
| Multi-Cluster Observability Architecture | Planned |

## Advanced Practice Scenarios

- Enterprise Infrastructure Monitoring
- Kubernetes Cluster Health Assessment
- Control Plane Monitoring
- Worker Node Monitoring
- Infrastructure Node Monitoring
- Container Runtime Monitoring
- Distributed Infrastructure Observability
- Centralized Log Management
- Infrastructure Performance Analysis
- Infrastructure Capacity Planning
- Automated Infrastructure Alerting
- Network Traffic Monitoring
- Storage Infrastructure Monitoring
- Infrastructure Security Monitoring
- Cluster Operator Health Monitoring
- Infrastructure Availability Monitoring
- Infrastructure Incident Detection
- Infrastructure Incident Response
- Infrastructure Root Cause Analysis
- Automated Operational Remediation
- Multi-Cluster Infrastructure Monitoring
- Hybrid Cloud Observability
- Enterprise Site Reliability Engineering

## Enterprise Monitoring Tools

| Technology | Purpose |
|---|---|
| Cluster Monitoring Operator | OpenShift monitoring stack management |
| Prometheus | Infrastructure metrics collection |
| PromQL | Infrastructure metrics analysis |
| Alertmanager | Alert routing and notification management |
| Grafana | Infrastructure dashboard visualization |
| Thanos | Prometheus metrics aggregation and querying |
| Node Exporter | Operating system and node metrics |
| Kube-State-Metrics | Kubernetes resource state metrics |
| OpenShift Logging | Centralized log management |
| Loki | Log aggregation and querying |
| Vector | Log collection and forwarding |
| OpenTelemetry | Standardized telemetry collection |
| Tempo | Distributed tracing storage |
| Network Observability Operator | Network flow visibility |
| Red Hat Advanced Cluster Management | Multi-cluster observability |
| Red Hat Advanced Cluster Security | Infrastructure security monitoring |
| Ansible | Monitoring and operational automation |
| Terraform | Monitoring infrastructure provisioning |
| GitHub Actions | Automated configuration validation |

## Enterprise Observability Architecture

### Metrics

- Infrastructure Resource Metrics
- CPU Utilization
- Memory Utilization
- Disk Utilization
- Network Utilization
- Cluster Availability Metrics
- Container Resource Metrics
- Infrastructure Performance Metrics
- Infrastructure Capacity Metrics

### Logs

- Infrastructure System Logs
- Kubernetes Container Logs
- OpenShift Platform Logs
- Kubernetes Audit Logs
- Security Event Logs
- Network Infrastructure Logs
- Centralized Log Collection
- Log Aggregation
- Log Retention Management

### Traces

- Distributed Request Tracing
- OpenTelemetry Instrumentation
- Trace Context Propagation
- Infrastructure Dependency Analysis
- Request Latency Analysis
- Distributed Performance Analysis
- Service Dependency Visualization
- Infrastructure Root Cause Analysis

## OpenShift Monitoring Stack

- Cluster Monitoring Operator
- Prometheus Operator
- Platform Prometheus Instances
- Alertmanager
- Thanos Querier
- Node Exporter
- Kube-State-Metrics
- OpenShift State Metrics
- Telemetry Collection
- Cluster Monitoring Configuration
- Infrastructure Metrics Collection
- Monitoring Component Health
- Monitoring Resource Management
- Monitoring High Availability

The built-in monitoring stack should be configured
through supported OpenShift configuration mechanisms.

Unsupported modifications to managed monitoring
components should be avoided.

## Prometheus Administration

- Prometheus Architecture
- Metrics Collection
- Pull-Based Monitoring
- Metrics Endpoints
- Scrape Configuration
- Service Discovery
- Time Series Data
- Metric Labels
- Recording Rules
- Alerting Rules
- Metrics Retention
- Persistent Metrics Storage
- Prometheus Federation
- Prometheus High Availability
- Prometheus Performance Optimization
- Prometheus Troubleshooting

## Prometheus Query Language

- PromQL Fundamentals
- Instant Vectors
- Range Vectors
- Metric Selectors
- Label Selectors
- Aggregation Operators
- Arithmetic Operators
- Comparison Operators
- Rate Functions
- Increase Functions
- Histogram Quantiles
- Infrastructure Resource Queries
- Infrastructure Availability Queries
- Infrastructure Performance Queries
- Infrastructure Capacity Queries
- Infrastructure Alerting Expressions

## Example Infrastructure Queries

### Node CPU Utilization

    100 * (
      1 - avg by (instance) (
        rate(node_cpu_seconds_total{mode="idle"}[5m])
      )
    )

### Node Memory Utilization

    100 * (
      1 - (
        node_memory_MemAvailable_bytes
        /
        node_memory_MemTotal_bytes
      )
    )

### Node Filesystem Utilization

    100 * (
      1 - (
        node_filesystem_avail_bytes
        /
        node_filesystem_size_bytes
      )
    )

### Container Restart Count

    sum by (namespace, pod) (
      increase(
        kube_pod_container_status_restarts_total[1h]
      )
    )

### Node Network Receive Rate

    sum by (instance) (
      rate(node_network_receive_bytes_total[5m])
    )

### Node Readiness

    kube_node_status_condition{
      condition="Ready",
      status="true"
    }

### Persistent Volume Claim Utilization

    100 * (
      kubelet_volume_stats_used_bytes
      /
      kubelet_volume_stats_capacity_bytes
    )

These queries are illustrative examples.

Metric availability, labels, filesystem filters,
network interface filters, and aggregation rules
must be validated against the target environment.

## Alertmanager Administration

- Alertmanager Architecture
- Alert Routing
- Alert Grouping
- Alert Deduplication
- Alert Inhibition
- Alert Silences
- Notification Receivers
- Email Notification Integration
- Microsoft Teams Integration
- Slack Integration
- PagerDuty Integration
- Webhook Integration
- Infrastructure Alert Escalation
- Incident Notification Management
- Alertmanager High Availability
- Alertmanager Troubleshooting

## Infrastructure Alerting Strategy

| Alert | Example Condition | Severity |
|---|---|---|
| Node Unavailable | Node NotReady for 5 minutes | Critical |
| High CPU Utilization | CPU above 85% for 15 minutes | Warning |
| High Memory Utilization | Memory above 90% for 10 minutes | Warning |
| Disk Capacity Exhaustion | Filesystem usage above 95% | Critical |
| Persistent Volume Capacity | Volume usage above 85% | Warning |
| Container Restart Increase | Repeated container restarts | Warning |
| Cluster Operator Degraded | Operator reports degraded state | Critical |
| API Server Unavailable | API health check failure | Critical |
| Certificate Expiration | Certificate expires within 15 days | Warning |
| Storage Cluster Unhealthy | Storage health degradation | Critical |
| Monitoring Target Unavailable | Metrics endpoint unavailable | Warning |
| Network Performance Degradation | Latency exceeds defined SLO | Warning |

Thresholds are illustrative and must be adjusted
according to workload requirements, infrastructure
baselines, and enterprise operational policies.

## User Workload Monitoring

- User Workload Monitoring Configuration
- Namespace-Level Metrics
- ServiceMonitor Resources
- PodMonitor Resources
- PrometheusRule Resources
- Custom Infrastructure Metrics
- Workload Metrics Collection
- Namespace Monitoring Permissions
- Workload Alerting Rules
- Monitoring Resource Isolation
- Multi-Tenant Monitoring
- Monitoring Configuration Validation

## Enterprise Infrastructure Dashboards

- Cluster Health Dashboard
- Control Plane Dashboard
- Worker Node Dashboard
- Infrastructure Node Dashboard
- CPU Utilization Dashboard
- Memory Utilization Dashboard
- Storage Infrastructure Dashboard
- Network Infrastructure Dashboard
- Kubernetes Resource Dashboard
- Container Runtime Dashboard
- Cluster Operator Dashboard
- Infrastructure Availability Dashboard
- Infrastructure Capacity Dashboard
- Security Monitoring Dashboard
- Incident Management Dashboard
- Multi-Cluster Operations Dashboard

Grafana may be deployed separately where supported.
OpenShift also provides built-in monitoring
and metrics visualization capabilities.

## OpenShift Centralized Logging

- OpenShift Logging Architecture
- ClusterLogForwarder Resources
- Vector Log Collection
- LokiStack
- Kubernetes Container Logs
- OpenShift Infrastructure Logs
- Kubernetes Audit Logs
- Namespace Log Management
- Centralized Log Aggregation
- Log Forwarding
- Log Filtering
- Log Transformation
- Log Retention Policies
- Log Storage Management
- Log Access Control
- External Logging Integration
- Security Information and Event Management (SIEM)
- Centralized Infrastructure Log Analysis

## Loki Log Management

- Loki Architecture
- LokiStack Configuration
- Log Streams
- Log Labels
- LogQL
- Log Querying
- Infrastructure Log Analysis
- Log Aggregation
- Object Storage Integration
- Log Retention Management
- Multi-Tenant Log Management
- Log Storage Optimization
- Log Security
- Loki Performance Monitoring
- Loki Troubleshooting

## OpenTelemetry and Distributed Tracing

- OpenTelemetry Architecture
- OpenTelemetry Collector
- OpenTelemetry Protocol (OTLP)
- Telemetry Receivers
- Telemetry Processors
- Telemetry Exporters
- Telemetry Pipelines
- Distributed Tracing
- Trace Context Propagation
- Grafana Tempo
- Infrastructure Dependency Analysis
- Distributed Request Analysis
- Telemetry Correlation
- Trace Sampling
- Distributed Performance Monitoring
- Infrastructure Root Cause Analysis

## Network Infrastructure Observability

- Network Observability Operator
- Network Flow Collection
- Network Flow Visualization
- Network Traffic Analysis
- Namespace Network Traffic
- Pod Network Traffic
- Node Network Traffic
- Ingress Traffic Monitoring
- Egress Traffic Monitoring
- Network Latency Analysis
- Network Throughput Analysis
- Network Packet Drop Analysis
- DNS Performance Monitoring
- OVN-Kubernetes Monitoring
- Network Security Visibility
- Network Infrastructure Troubleshooting

## Storage Infrastructure Monitoring

- Persistent Volume Monitoring
- Persistent Volume Claim Monitoring
- StorageClass Monitoring
- CSI Driver Monitoring
- Storage Capacity Monitoring
- Storage Utilization Monitoring
- Storage Latency Monitoring
- Storage Throughput Monitoring
- Storage IOPS Monitoring
- OpenShift Data Foundation Monitoring
- Ceph Cluster Health
- Ceph OSD Monitoring
- Storage Replication Monitoring
- Storage Failure Detection
- Storage Infrastructure Alerting

## Cluster Health Monitoring

- Kubernetes API Server Health
- etcd Cluster Health
- Kubernetes Scheduler Health
- Controller Manager Health
- Cluster Operator Conditions
- Cluster Version Status
- MachineConfigPool Status
- Node Readiness
- Kubelet Health
- CRI-O Runtime Health
- Pod Scheduling Status
- Infrastructure Resource Availability
- Cluster Update Monitoring
- Infrastructure Failure Detection
- Cluster Infrastructure Alerting

## Site Reliability Engineering

- Service Reliability Engineering
- Infrastructure Availability Management
- Service Level Indicators
- Service Level Objectives
- Service Level Agreements
- Error Budget Management
- Infrastructure Reliability Assessment
- Reliability Engineering Principles
- Infrastructure Capacity Planning
- Operational Toil Reduction
- Automated Infrastructure Operations
- Incident Management
- Post-Incident Reviews
- Blameless Postmortems
- Continuous Reliability Improvement

## Service Level Objectives

| Service Indicator | Example Objective |
|---|---|
| API Server Availability | 99.95% |
| Infrastructure Availability | 99.90% |
| DNS Resolution Success | 99.90% |
| Monitoring Availability | 99.90% |
| Storage Availability | 99.90% |
| Network Availability | 99.90% |
| Incident Detection Time | Less than 5 minutes |
| Incident Recovery Time | Less than 30 minutes |

These objectives are proposed laboratory targets.
They are not measured availability results,
contractual guarantees, or production commitments.

## Infrastructure Incident Management

- Incident Detection
- Incident Classification
- Incident Prioritization
- Incident Severity Assessment
- Incident Triage
- Incident Escalation
- Infrastructure Impact Assessment
- Incident Communication
- Incident Containment
- Controlled Infrastructure Remediation
- Infrastructure Recovery
- Service Restoration Validation
- Root Cause Analysis
- Post-Incident Review
- Incident Documentation
- Continuous Operational Improvement

## Infrastructure Capacity Planning

- CPU Capacity Assessment
- Memory Capacity Assessment
- Storage Capacity Assessment
- Network Capacity Assessment
- Infrastructure Growth Forecasting
- Resource Utilization Analysis
- Workload Resource Rightsizing
- Cluster Capacity Optimization
- Infrastructure Scaling Recommendations
- Resource Exhaustion Prevention
- Infrastructure Performance Baselines
- Infrastructure Capacity Reporting

## Hybrid and Multi-Cloud Observability

- Microsoft Azure Monitor Integration
- Amazon CloudWatch Integration
- OpenShift on Microsoft Azure
- OpenShift on Amazon Web Services
- Azure Red Hat OpenShift (ARO)
- Red Hat OpenShift Service on AWS (ROSA)
- Red Hat Advanced Cluster Management
- Multi-Cluster Observability
- Centralized Infrastructure Metrics
- Centralized Infrastructure Logging
- Cross-Cloud Telemetry Collection
- OpenTelemetry Integration
- Multi-Cluster Alert Management
- Hybrid Cloud Performance Monitoring
- Multi-Cloud Infrastructure Dashboards
- Centralized Cloud Operations

## Infrastructure Monitoring Automation

- OpenShift CLI (oc)
- Kubernetes CLI (kubectl)
- YAML Monitoring Manifests
- Terraform
- Ansible Automation Platform
- Ansible Kubernetes Collection
- Python Kubernetes Client
- Prometheus HTTP API
- Bash Scripting
- PowerShell
- GitHub Actions
- Helm
- Kustomize
- OpenShift GitOps
- Argo CD
- Monitoring as Code
- Alerting as Code
- Dashboard as Code
- Automated Infrastructure Health Checks
- Automated Incident Notifications
- Controlled Infrastructure Remediation

## Monitoring Implementation Lifecycle

1. Identify Infrastructure Monitoring Requirements
2. Define Infrastructure Availability Objectives
3. Define Service Level Indicators
4. Establish Infrastructure Performance Baselines
5. Design Monitoring Architecture
6. Define Metrics Collection Requirements
7. Define Logging and Tracing Requirements
8. Define Alerting and Escalation Policies
9. Develop Monitoring Configuration
10. Validate Monitoring Manifests
11. Estimate Infrastructure Costs
12. Obtain Deployment Approval
13. Implement Monitoring Infrastructure
14. Validate Telemetry Collection
15. Validate Alerting and Notifications
16. Test Infrastructure Failure Scenarios
17. Document Operational Evidence
18. Implement Continuous Improvement

## Monitoring Security Best Practices

- Principle of Least Privilege
- Role-Based Access Control
- Restricted Monitoring Administrator Access
- Namespace-Level Metrics Isolation
- Secure Metrics Endpoints
- TLS Encryption
- Secure Monitoring Credentials
- Centralized Secret Management
- Secure Log Storage
- Sensitive Data Redaction
- Restricted Audit Log Access
- Secure Alert Notification Channels
- Monitoring Infrastructure Auditing
- Log Retention Governance
- No Hardcoded Credentials
- No Published Authentication Tokens
- Automated Configuration Validation
- Controlled Monitoring Configuration Changes
- Continuous Monitoring Security Assessment

## Monitoring Troubleshooting

- Prometheus Target Discovery Failures
- Metrics Collection Failures
- ServiceMonitor Configuration Issues
- PodMonitor Configuration Issues
- PromQL Query Errors
- Alerting Rule Configuration Issues
- Alertmanager Notification Failures
- Monitoring Storage Exhaustion
- High Metrics Cardinality
- Loki Log Collection Failures
- Vector Log Forwarding Failures
- Log Storage Configuration Issues
- OpenTelemetry Collector Failures
- Distributed Tracing Issues
- Cluster Monitoring Operator Degradation
- Network Observability Issues
- Infrastructure Performance Degradation
- Infrastructure Root Cause Analysis

## Infrastructure Diagnostic Tools

| Command or Tool | Purpose |
|---|---|
| oc get nodes | Inspect node availability |
| oc get clusteroperators | Inspect cluster operator health |
| oc get clusterversion | Inspect cluster release status |
| oc get events | Inspect infrastructure events |
| oc adm top nodes | Inspect node resource utilization |
| oc adm top pods | Inspect pod resource utilization |
| oc get servicemonitors -A | Inspect service monitoring resources |
| oc get podmonitors -A | Inspect pod monitoring resources |
| oc get prometheusrules -A | Inspect alerting and recording rules |
| oc get alertmanagers -A | Inspect Alertmanager resources |
| oc get lokistacks -A | Inspect installed LokiStack resources |
| oc logs | Analyze authorized component logs |
| oc describe | Inspect infrastructure configuration |
| oc adm must-gather | Collect cluster diagnostics |
| promtool | Validate Prometheus rules and configuration |
| amtool | Inspect and validate Alertmanager configuration |
| LogQL | Analyze centralized logs |
| PromQL | Analyze infrastructure metrics |
| curl | Validate authorized telemetry endpoints |
| iostat | Analyze storage performance |
| vmstat | Analyze system resource utilization |
| sar | Analyze historical system performance |

Diagnostic commands require appropriate permissions,
installed components, and authorized infrastructure access.

## Security and Compliance Frameworks

- Red Hat OpenShift Operational Best Practices
- Kubernetes Observability Best Practices
- Google Site Reliability Engineering Principles
- ITIL 4
- COBIT
- ISO/IEC 20000
- ISO/IEC 27001
- ISO 22301
- NIST Cybersecurity Framework
- NIST SP 800-53
- CIS Kubernetes Benchmark
- OpenTelemetry Standards
- Enterprise Cloud Governance

## Recommended Directory Structure

    06-monitoring/
        README.md
        architecture/
        diagrams/
        cluster-monitoring/
        prometheus/
            configuration/
            queries/
            recording-rules/
            alerting-rules/
        alertmanager/
            configuration/
            receivers/
            notifications/
        dashboards/
            grafana/
            cluster-health/
            compute/
            networking/
            storage/
            security/
        user-workload-monitoring/
            servicemonitors/
            podmonitors/
            prometheusrules/
        logging/
            loki/
            vector/
            log-forwarding/
            logql/
        tracing/
            opentelemetry/
            collectors/
            tempo/
        network-observability/
        storage-monitoring/
        cluster-health/
        performance-monitoring/
        capacity-planning/
        sre/
            sli/
            slo/
            sla/
            error-budgets/
        incident-management/
            runbooks/
            postmortems/
            root-cause-analysis/
        hybrid-cloud/
            azure/
            aws/
        multi-cluster-observability/
        automation/
            python/
            powershell/
            bash/
        terraform/
        ansible/
        gitops/
        troubleshooting/
        tests/
        evidence/
        documentation/

GitHub Actions workflows should be stored in the
repository-level .github/workflows/ directory.

## Certification and Training Alignment

- Red Hat OpenShift Administration I (DO180)
- Red Hat OpenShift Administration II (DO280)
- Red Hat OpenShift Administration III (DO380)
- Red Hat Certified OpenShift Administrator (EX280)
- Red Hat Certified System Administrator (RHCSA)
- Red Hat Certified Engineer (RHCE)
- Red Hat Certified Architect (RHCA)
- Certified Kubernetes Administrator (CKA)
- Prometheus Certified Associate (PCA)
- OpenTelemetry Certified Associate (OTCA)
- AWS Certified CloudOps Engineer - Associate
- Microsoft Azure Administrator Associate (AZ-104)
- HashiCorp Terraform Associate
- ITIL 4 Foundation

## Key Performance Indicators (KPIs)

- Infrastructure Availability
- Cluster Availability
- Control Plane Availability
- Worker Node Availability
- Monitoring Coverage
- Metrics Collection Success Rate
- Log Collection Success Rate
- Trace Collection Success Rate
- CPU Utilization
- Memory Utilization
- Storage Utilization
- Network Throughput
- Network Latency
- Alert Notification Success Rate
- Mean Time to Detect (MTTD)
- Mean Time to Acknowledge (MTTA)
- Mean Time to Restore (MTTR)
- Incident Resolution Rate
- Service Level Objective Compliance
- Error Budget Consumption
- Infrastructure Automation Coverage
- Infrastructure Cost Efficiency

## Cost and Resource Management

- Monitoring Infrastructure Cost Estimation
- Metrics Storage Optimization
- Metrics Retention Optimization
- Metrics Cardinality Management
- Log Retention Optimization
- Log Storage Optimization
- Distributed Trace Sampling
- Monitoring Resource Rightsizing
- Monitoring Infrastructure Capacity Planning
- Object Storage Cost Assessment
- Cross-Cloud Telemetry Transfer Cost Assessment
- Unused Monitoring Resource Identification
- Subscription and Licensing Assessment
- Laboratory Resource Cleanup

## Laboratory Execution Policy

- Design monitoring infrastructure before deployment
- Validate monitoring configuration locally
- Use Prometheus and Grafana locally where possible
- Use OpenShift Local for supported scenarios
- Use Developer Sandbox within available permissions
- Use synthetic metrics and log data
- Use isolated and authorized test environments
- Never publish sensitive infrastructure logs
- Never publish confidential monitoring data
- Never publish authentication credentials
- Review administrative permissions
- Estimate infrastructure and subscription costs
- Require explicit approval for cloud deployment
- Disable automatic cloud deployment by default
- Never disable production monitoring automatically
- Never trigger unauthorized failure scenarios
- Never execute destructive remediation automatically
- Avoid unnecessary paid infrastructure
- Remove authorized temporary laboratory resources
- Verify resource cleanup after testing

## Validation and Evidence

Each laboratory should document:

- Enterprise observability architecture diagrams
- Infrastructure monitoring requirements
- Monitoring configuration manifests
- Prometheus configuration
- PromQL queries
- Recording rule configuration
- Alerting rule configuration
- Alertmanager configuration
- Notification validation results
- Infrastructure dashboard screenshots
- ServiceMonitor manifests
- PodMonitor manifests
- Centralized logging configuration
- Loki configuration
- Vector configuration
- OpenTelemetry configuration
- Distributed tracing evidence
- Network observability evidence
- Storage monitoring evidence
- Infrastructure performance metrics
- Cluster health validation results
- Service Level Objectives
- Error budget calculations
- Incident management runbooks
- Root cause analysis reports
- Infrastructure automation source code
- Sanitized troubleshooting evidence
- Security validation results
- Infrastructure cost estimates
- Resource cleanup procedures
- Lessons learned

## Official Learning Resources

- Red Hat OpenShift Documentation:
  https://docs.redhat.com/en/documentation/openshift_container_platform/

- Red Hat OpenShift Logging:
  https://docs.redhat.com/en/documentation/red_hat_openshift_logging/

- Red Hat Advanced Cluster Management:
  https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/

- Prometheus:
  https://prometheus.io/docs/

- Grafana:
  https://grafana.com/docs/

- Grafana Loki:
  https://grafana.com/docs/loki/

- Grafana Tempo:
  https://grafana.com/docs/tempo/

- OpenTelemetry:
  https://opentelemetry.io/docs/

- Thanos:
  https://thanos.io/

- Vector:
  https://vector.dev/docs/

- Kubernetes Documentation:
  https://kubernetes.io/docs/

- Google Site Reliability Engineering:
  https://sre.google/

- Red Hat Training:
  https://www.redhat.com/en/services/training

## Status

Under development.

---

Cloud Engineering | Red Hat OpenShift | Kubernetes | Infrastructure Monitoring | Observability | Prometheus | Grafana | OpenTelemetry | SRE | Cloud Operations | Infrastructure Automation

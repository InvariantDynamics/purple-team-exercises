# Azure Security Baseline and Hardening Standard

This standard defines the initial Azure security baseline for the Organization's cloud resources. It is driven by Azure Advisor evidence, the Azure risk assessment, the transformation plan, NIST CSF 2.0, and SP 800-53 Rev. 5 control families.

## Objectives

- reduce public exposure
- standardize identity and privileged access
- enforce encryption and secure transfer
- improve logging and incident evidence
- strengthen backup and recovery confidence
- drive changes through governed maintenance windows and IaC where feasible

## Baseline Requirements

| Area | Standard |
| --- | --- |
| Network exposure | Internet exposure must be justified, owner-approved, documented, and monitored |
| Private access | Use private endpoints/private link for critical data services where feasible |
| NSG rules | Broad ingress such as `0.0.0.0/0` for administrative ports must be eliminated or risk-accepted |
| Storage access | Restrict public access, restrict network access, prefer identity-based access, and reduce shared key use |
| Key Vault | Use RBAC where appropriate, private access, diagnostic logs, firewall, and deletion protection |
| SQL/database | Disable public network access where feasible, use Entra authentication where supported, enable auditing and vulnerability assessment |
| Compute encryption | Enable encryption at host or disk encryption according to workload requirements |
| Managed identity | Prefer managed identities over static secrets for Azure-hosted workloads |
| Defender coverage | Enable Defender plans for critical supported workloads where justified |
| Logging | Enable diagnostic logs for critical App Service, Key Vault, SQL, storage, firewall, and Service Bus resources |
| Backup | Critical workloads must have documented backup and restore path |
| Redundancy | Critical services must evaluate zone redundancy, ZRS, cross-region restore, and failover needs |
| IaC | Production Azure changes should flow through OpenTofu/Terraform and pull requests where feasible |
| Tags/ownership | Resources must carry owner, service, environment, criticality, and cost tags where policy permits |

## Maintenance Window Candidates

Azure hardening commonly requires maintenance or change windows for:

- private endpoint migration
- public access restriction
- NSG/firewall changes
- TLS/storage access changes
- SQL auth/audit/vulnerability changes
- Key Vault access model changes
- compute encryption changes
- backup/restore validation
- App Service scaling or health check changes
- Defender/logging onboarding

## Exception Handling

Exceptions require:

- service owner
- business owner
- reason
- compensating controls
- review date
- NIST mapping
- risk acceptance record

## NIST Alignment

| NIST CSF 2.0 | Purpose |
| --- | --- |
| PR.AA | Identity and access |
| PR.DS | Data security |
| PR.PS | Platform security |
| PR.IR | Infrastructure resilience |
| DE.CM | Monitoring |
| RS.MI | Mitigation |
| RC.RP | Recovery execution |

Selected SP 800-53 Rev. 5 controls/families: AC, IA, AU, CM, CP, IR, MA, RA, SC, SI, SR.


# Logging, Monitoring, and Alerting Standard

This standard defines minimum logging, monitoring, alerting, and evidence requirements for the Organization's systems and services.

## Objectives

- detect security and reliability incidents
- support incident scope and timeline reconstruction
- provide evidence for NIST, BCDR, and control validation
- route actionable alerts to accountable owners
- reduce blind spots across cloud, SaaS, identity, endpoint, application, and network systems

## Minimum Log Source Categories

| Category | Examples |
| --- | --- |
| Identity | Sign-ins, MFA, conditional access, privileged role activation, account changes |
| Cloud control plane | Resource changes, role assignments, policy changes, service principal activity |
| Endpoint | EDR alerts, malware events, process/network activity where available |
| Network | Firewall, WAF, DNS, VPN, public ingress, NSG/flow evidence where available |
| SaaS | Admin actions, access logs, integration/token changes, data export events |
| Applications | Authentication, authorization, errors, transaction failures, audit events |
| Data stores | SQL audit, storage access, Key Vault access, database role changes |
| Backup/recovery | Backup job success/failure, restore tests, vault changes |
| CI/CD and GitHub | Pull requests, approvals, secret scanning, workflow changes, branch protection |
| Vendor/security tools | MDR/EDR/SIEM alerts, support events, tool health |

## Minimum Requirements

| Requirement | Standard |
| --- | --- |
| Ownership | Every log source has technical owner and security owner |
| Retention | Retention must match business, legal, incident, and audit needs |
| Alert routing | Alerts must route to an accountable team with escalation path |
| Test cadence | Critical alerts must be tested periodically |
| Severity mapping | Alerts must map to incident severity criteria |
| Evidence quality | Logs must support timeline, scope, impact, containment, and recovery decisions |
| Health monitoring | Logging pipelines and agents must be monitored for failure |
| Change tracking | Logging changes must follow change/maintenance governance |

## Alert Classes

| Alert class | Examples | Required action |
| --- | --- | --- |
| Critical security | Privileged account compromise, cloud control-plane anomaly, ransomware indicator | Immediate triage and incident declaration assessment |
| High security | Suspicious admin change, exposed service, data export anomaly, malware alert | Same-day triage and containment decision |
| Critical reliability | Critical service outage, backup failure affecting recovery, storage/database failure | Incident assessment and business owner notification |
| High reliability | Degradation affecting major workflow or recovery confidence | Owner triage and status tracking |
| Compliance/control | Audit logging disabled, Defender disabled, policy drift | Control owner review and remediation |

## Evidence Record

| Field | Requirement |
| --- | --- |
| Log source | System/tool |
| Owner | Technical and security owner |
| Data captured | Event types |
| Retention | Duration |
| Alert rules | Rule names or references |
| Routing | Team/channel/ticket path |
| Test date | Last validation |
| Gaps | Missing coverage |
| NIST mapping | CSF and control family |

## NIST Alignment

| NIST CSF 2.0 | Purpose |
| --- | --- |
| DE.CM | Continuous monitoring |
| DE.AE | Adverse event analysis |
| RS.AN | Incident analysis |
| RS.CO | Reporting and communication |
| GV.OV | Oversight |

Selected SP 800-53 Rev. 5 controls/families: AU-2, AU-6, AU-8, AU-9, AU-12, IR-5, SI-4, CA-7.


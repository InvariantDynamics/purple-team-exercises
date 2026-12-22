# Security Tool Review Register

This register defines the minimum review model for the Organization's security, IT, SaaS, cloud, application, integration, BCDR, and monitoring tools. It supports NIST CSF 2.0 assessment, BCDR planning, incident response readiness, and maintenance-window governance.

## Review Objectives

- identify what each tool protects, observes, changes, or recovers
- confirm business owner, technical owner, security owner, and vendor/support owner
- identify data classes and privileged access paths
- verify logging, alerting, retention, backup/export, and recovery behavior
- identify duplicate, unused, unsupported, or unmanaged tools
- identify tools that require maintenance windows for configuration, connector, patching, or validation work
- convert tool gaps into owner-backed action items

## Minimum Tool Profile

| Field | Requirement |
| --- | --- |
| Tool name | Product, service, platform, or internal application name |
| Purpose | What business or security function it supports |
| Business owner | Person accountable for business use and risk acceptance |
| Technical owner | Person accountable for configuration and operation |
| Security owner | Person accountable for security posture, monitoring, and evidence |
| Vendor/support owner | Person accountable for vendor escalation and SLA path |
| Data classes | Public, internal, confidential, regulated, privileged |
| Criticality | Critical, high, medium, low |
| Admin model | Admin roles, break-glass path, PIM/JIT, delegated support model |
| Identity integration | SSO, MFA, local accounts, service accounts, API principals |
| Logging | Logs available, retention, owner, SIEM/MDR routing |
| Alerting | Alerts configured, recipients, test evidence |
| Backup/export | Backup, export, restore, and data recovery path |
| Integrations | Upstream/downstream tools, tokens, APIs, data flows |
| Maintenance needs | Patching, hardening, connector validation, detection tuning, restore tests |
| Known gaps | NIST, IRP, BCDR, reliability, vendor, or governance gaps |
| Evidence state | Missing, asserted, documented, tool-observed, tested, exercised |

## Review Questions

| Area | Questions |
| --- | --- |
| Ownership | Who owns the business risk, technical operation, security posture, and vendor path? |
| Access | Are admins separate? Is MFA enforced? Are stale users removed? Are privileged actions logged? |
| Monitoring | Are logs enabled, retained, searchable, and routed to the right responders? |
| Response | Can the team contain misuse, disable integrations, rotate tokens, or invoke support quickly? |
| Recovery | Can the system be restored, exported, rebuilt, or operated in degraded mode? |
| Evidence | What current evidence proves the control state? When does it expire? |
| Maintenance | What work needs an approved maintenance window? What is the risk if delayed? |
| Compliance | Which NIST CSF categories, SP 800-53 families, privacy obligations, or contractual requirements apply? |

## Tool Review Disposition

| Disposition | Meaning | Required follow-up |
| --- | --- | --- |
| Approved | Tool is owned, governed, monitored, and recoverable for its criticality | Review on normal cadence |
| Approved with conditions | Tool can remain in use, but gaps require tracked remediation | Create action items with due dates |
| Restricted | Tool can be used only under defined constraints | Document compensating controls and exception owner |
| Remediate before expansion | Tool should not expand until control gaps are closed | Assign remediation and validation |
| Retire or replace | Tool is unsupported, duplicative, unmanaged, or too risky | Create migration/retirement plan |
| Unknown | Evidence is insufficient | Assign owner and evidence request |

## Reporting

Tool review status should roll up into the NIST assessment and leadership report:

| Metric | Meaning |
| --- | --- |
| Total tools reviewed | Current review coverage |
| Critical tools without owners | Governance gap |
| Critical tools without logging evidence | Detection gap |
| Critical tools without recovery evidence | BCDR gap |
| Tools requiring maintenance windows | Operating-plan demand |
| Tools with accepted risk | Leadership risk posture |
| Tools retired or consolidated | Reduced operational complexity |


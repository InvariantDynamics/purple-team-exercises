# Azure Advisor Evidence Summary - 2026-05-20

This document summarizes Azure Advisor CSV exports provided on 2026-05-20. It is a sanitized evidence appendix for NIST CSF 2.0 alignment, BCDR planning, incident response readiness, tool review, and maintenance-window governance.

Raw CSV exports should remain outside this repository unless explicitly approved for restricted handling. This document stores aggregate counts, recommendation themes, and planning implications only.

## Source Exports

| Source file | Rows parsed | Apparent scope |
| --- | ---: | --- |
| `<advisor-export-dir>/Advisor_2026-05-20T18_02_14.587Z.csv` | 10 | Cost recommendations |
| `<advisor-export-dir>/Advisor_2026-05-20T18_05_49.474Z.csv` | 555 | Security recommendations |
| `<advisor-export-dir>/Advisor_2026-05-20T18_06_05.899Z.csv` | 49 | Operational excellence recommendations |
| `<advisor-export-dir>/Advisor_2026-05-20T18_06_20.759Z.csv` | 294 | Reliability recommendations |
| `<advisor-export-dir>/Advisor_2026-05-20T18_06_37.328Z.csv` | 906 | Combined export |

The combined export is used as the rollup source to avoid double-counting category-specific exports.

## Executive Signal

Azure Advisor reports enough security and resilience recommendations to justify a governed foundation-first program and controlled security maintenance windows.

| Category | Count |
| --- | ---: |
| Security | 555 |
| Reliability | 293 |
| Operational excellence | 49 |
| Cost | 8 |
| Performance | 1 |
| Total combined recommendations | 906 |

| Business impact | Count |
| --- | ---: |
| High | 311 |
| Medium | 488 |
| Low | 107 |

Potential annual cost savings in the combined export: `$1,075 USD`.

The cost figure is not the main business case. The stronger business case is that Azure Advisor is flagging security, reliability, backup, encryption, logging, network exposure, patching, and recovery-control gaps across production-relevant cloud assets.

## Highest-Volume Recommendation Themes

| Count | Impact | Category | Recommendation theme | Planning implication |
| ---: | --- | --- | --- | --- |
| 49 | Medium | Security | Storage accounts should prevent shared key access | Identity and access control hardening; reduce key-based access risk |
| 45 | Medium | Security | Storage account should use a private link connection | Network isolation and data-plane exposure reduction |
| 43 | Medium | Security | Storage accounts should restrict network access using virtual network rules | Data service network boundary control |
| 42 | Medium | Security | Guest Configuration extension should be installed on machines | Baseline drift detection and configuration visibility |
| 42 | High | Security | Windows virtual machines should enable Azure Disk Encryption or EncryptionAtHost | Data protection, endpoint/server resilience, and compliance evidence |
| 40 | Medium | Reliability | Migrate workload to Virtual Machine Scale Sets Flex | Availability and modernization planning |
| 39 | Medium | Security | Virtual machines and scale sets should have encryption at host enabled | Platform data protection |
| 35 | Medium | Operational excellence | Add explicit outbound method to disable default outbound | Egress governance and predictable network behavior |
| 35 | Medium | Security | Machines should have a vulnerability assessment solution | Vulnerability management coverage |
| 33 | High | Reliability | Ensure Azure Disks are in the same zone as VMs | Availability-zone alignment and recovery confidence |
| 31 | High | Security | Machines should periodically check for missing system updates | Patch management and maintenance-window demand |
| 27 | Medium | Reliability | Enable Soft Delete to protect blob data | Accidental or malicious deletion recovery |
| 23 | High | Reliability | Enable zone redundancy for storage accounts | High availability for critical data services |
| 23 | Low | Security | Azure Backup should be enabled for virtual machines | Backup coverage and BCDR baseline |
| 17 | High | Security | Automation account variables should be encrypted | Secret/configuration protection |
| 15 | High | Reliability | Enable zone redundancy for Azure SQL Database | Database availability and critical service resilience |
| 12 | High | Security | Managed identity should be enabled on web apps | Reduce static credential and secret handling |
| 11 | Medium | Reliability | Enable Cross Region Restore for Recovery Services Vault | Recovery confidence and regional-failure readiness |
| 11 | High | Reliability | Enable ZRS for vault storage to protect backups from zone failures | Backup durability |
| 11 | Medium | Security | Diagnostic logs in App Service should be enabled | Detection and incident reconstruction |

## High-Impact Security Themes

| Count | Recommendation theme | NIST / program mapping |
| ---: | --- | --- |
| 42 | VM disk encryption or EncryptionAtHost for Windows VMs | PR.DS, PR.PS, PR.IR |
| 31 | Periodic missing system update checks | PR.PS, DE.CM, MA / CM control families |
| 17 | Encrypt Automation account variables | PR.DS, PR.AA, SC / SI control families |
| 12 | Managed identity on web apps | PR.AA, GV.SC, SA / IA control families |
| 5 | Key Vault should use role-based access control | PR.AA, GV.RR, AC / IA control families |
| 5 | Restrict all network ports on NSGs associated to VMs | PR.PS, DE.CM, SC control family |
| 4 | Microsoft Defender for SQL should be enabled | DE.CM, RS.AN, SI / IR control families |
| 2 | SQL servers should have vulnerability assessment configured | ID.RA, PR.PS, RA / SI control families |
| 2 | Secure transfer to storage accounts should be enabled | PR.DS, SC control family |
| 1 | Disabled accounts with owner permissions on Azure resources should be removed | PR.AA, GV.RR, AC control family |
| 1 | Disabled accounts with read/write permissions on Azure resources should be removed | PR.AA, GV.RR, AC control family |
| 1 | Microsoft Defender for servers should be enabled | DE.CM, RS.AN, SI / IR control families |
| 1 | Microsoft Defender for Resource Manager should be enabled | DE.CM, RS.AN, cloud control-plane monitoring |

## High-Impact Reliability And BCDR Themes

| Count | Recommendation theme | BCDR / recovery implication |
| ---: | --- | --- |
| 33 | Azure Disks should be in the same zone as VMs | Availability assumptions may not match actual deployment topology |
| 23 | Enable zone redundancy for storage accounts | Storage availability and recovery target evidence gap |
| 15 | Enable zone redundancy for Azure SQL Database | Critical database availability gap |
| 11 | Enable ZRS for Recovery Services Vault storage | Backup durability gap |
| 11 | Enable Cross Region Restore for Recovery Services Vault | Regional recovery capability gap |
| 10 | Use Availability Zones | High-availability architecture gap |
| 6 | Use zone-supported App Service Plan | App service recovery and availability gap |
| 4 | Set minimum App Service instance count to 2 | Single-instance availability risk |
| 3 | Enable App Service Health Check | Recovery, routing, and service-health visibility |
| 2 | Geo-replication for resilience | Regional-failure recovery gap |
| 2 | Service Bus autoscaling / geo-replication | Integration and messaging resilience gap |
| 1 | Create an Azure Service Health alert | Operational awareness and incident-detection gap |

## Maintenance-Window Justification

These findings create concrete maintenance-window demand. The security team needs approved windows to:

- enable or validate encryption controls
- deploy or validate guest configuration and vulnerability assessment coverage
- apply patch and missing-update remediation
- update networking patterns for private link, VNet rules, NAT gateway, and explicit outbound
- enable diagnostic logs and route them to monitoring owners
- validate Azure Backup, soft delete, cross-region restore, and Recovery Services Vault durability
- remediate Key Vault, SQL, storage, web app, Service Bus, and App Service hardening findings
- test changes and rollback paths without creating unmanaged production disruption

If maintenance windows are denied or deferred, each deferred window should produce a risk-acceptance record with:

- affected Advisor recommendation theme
- affected NIST category and control family
- affected business service
- owner accepting the risk
- cost of action
- cost of inaction
- compensating controls
- expiration date

## Leadership Talking Points

- This is not speculative. Azure Advisor is reporting hundreds of security and reliability recommendations in the current cloud estate.
- The work directly maps to the CIO's stated prerequisites: documentation, IRP clarity, NIST assessment, BCP/DR, tool review, and operational follow-up.
- The evidence supports a foundation-first sequence, but it also supports controlled maintenance windows now.
- A denied maintenance window is not neutral; it is a decision to carry known Advisor-identified risk until a named owner accepts or remediates it.
- GitHub should hold the sanitized governance record: recommendations, owners, risk decisions, NIST mapping, maintenance status, and after-action evidence. Raw Azure exports and sensitive operational evidence should remain in approved restricted systems.

## Immediate Actions

| Priority | Action | Owner to assign | Validation |
| --- | --- | --- | --- |
| 1 | Load Azure Advisor themes into the NIST CSF 2.0 gap register | Security owner | Each theme maps to CSF category, owner, evidence state, and remediation path |
| 2 | Identify critical systems in the Advisor export | IT and application owners | Criticality and business service mapping completed |
| 3 | Convert high-impact security and reliability findings into maintenance-window candidates | Security and IT | Window request includes cost of action and inaction |
| 4 | Validate backup and restore findings against BCDR documentation | BCDR owner and IT | Backup/export/restore evidence attached or gap recorded |
| 5 | Review logging and monitoring recommendations against IRP needs | Security operations | Incident evidence requirements mapped to log sources |
| 6 | Produce leadership rollup | Security owner | CIO receives current risk, accepted risk, decisions needed, and next windows |


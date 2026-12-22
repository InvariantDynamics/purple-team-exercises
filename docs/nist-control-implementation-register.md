# NIST Control Implementation Register

This register starts the Organization's NIST implementation layer. It maps current evidence, documentation gaps, and immediate remediation work to NIST CSF 2.0 outcomes and selected NIST SP 800-53 Rev. 5 control families and controls.

This is not a full formal authorization package. It is the first implementation register for turning gaps into owners, evidence, maintenance windows, and leadership decisions.

## Control Status Model

| Status | Meaning |
| --- | --- |
| Not started | No documented implementation or owner identified |
| Drafted | Policy, standard, or register exists but is not approved |
| Implementing | Owner is assigned and work is in progress |
| Implemented | Control is operating, but evidence may still be incomplete |
| Measured | Control has metrics, cadence, review, and exception handling |
| Tested | Control has been validated through technical test, access review, restore test, tabletop, or incident |
| Accepted risk | Control gap is documented and risk is accepted by the right owner |

## Evidence Confidence

| Confidence | Meaning |
| --- | --- |
| Missing | No evidence collected |
| Source-derived | Evidence comes from provided PDF/CSV/source summary |
| Documented | Procedure or policy exists |
| Tool-observed | Portal, tool, ticket, log, or report shows control state |
| Tested | A validation action confirmed behavior |
| Exercised | Incident, tabletop, audit, or after-action confirmed workflow |

## Priority Wave 1 Controls

| ID | CSF 2.0 | SP 800-53 Rev. 5 alignment | Control objective | Current evidence | Status | Next action |
| --- | --- | --- | --- | --- | --- | --- |
| CTRL-001 | GV.OC, GV.RR, GV.OV | PM-1, PM-9, PL-2 | Establish security governance, owner model, review cadence, and leadership reporting | CIO feedback; current docs; source evidence register | Drafted | Draft Security Governance Charter and assign owners |
| CTRL-002 | GV.PO, GV.OV | PL-1, PM-1, CA-7 | Maintain versioned security policy and procedure documentation in a governed control plane | Repo docs and GitHub control-plane proposal | Drafted | Define CODEOWNERS, branch protection, review cadence, and evidence boundary |
| CTRL-003 | GV.RM, ID.RA | RA-3, PM-9 | Maintain cyber risk register and risk acceptance workflow | Advisor evidence; Azure risk assessment themes | Not started | Draft risk register and risk acceptance standard |
| CTRL-004 | ID.AM, GV.RR | CM-8, PM-5 | Maintain inventory of critical services, systems, data stores, integrations, owners, and dependencies | BCDR policy requires mission-critical systems; current roster exists | Not started | Draft critical service register |
| CTRL-005 | PR.AA, GV.RR | AC-1, AC-2, AC-6, IA-2, IA-5 | Enforce identity, access, MFA, least privilege, privileged access, and access review standards | Advisor identity and disabled-account themes; source evidence | Not started | Draft Identity and Access Control Standard |
| CTRL-006 | PR.DS, PR.PS | SC-8, SC-13, CM-6 | Protect data through encryption, secure transfer, TLS, and approved cryptographic settings | Advisor encryption/TLS/storage themes; Azure risk assessment | Implementing | Create Azure hardening backlog and maintenance-window candidates |
| CTRL-007 | PR.PS, RS.MI | CM-2, CM-3, CM-6, SI-2 | Govern secure configuration, patching, baselines, and change control | Advisor missing-update and hardening recommendations | Not started | Draft Secure Change and Configuration Management Standard and Vulnerability/Patch Standard |
| CTRL-008 | DE.CM, DE.AE | AU-2, AU-6, AU-12, SI-4 | Enable logs, monitoring, alert routing, and detection evidence for critical systems | Advisor diagnostic logging themes; IRP-versus-reality gap | Not started | Draft Logging, Monitoring, and Alerting Standard |
| CTRL-009 | RS.MA, RS.AN, RS.CO, RS.MI | IR-1, IR-4, IR-5, IR-6, IR-8 | Establish incident management policy, roles, severity, communications, handling, and reporting | Incident response protocols and severity model drafted | Drafted | Draft Incident Management Policy and approval workflow |
| CTRL-010 | RC.RP, RC.CO, PR.IR | CP-1, CP-2, CP-4, CP-9, CP-10 | Validate BCDR, backup, restore, recovery, and communication paths for critical services | BCDR policy baseline; Advisor backup/reliability themes | Drafted | Draft Backup, Restore, and Recovery Validation Standard |
| CTRL-011 | GV.SC, ID.AM | SA-9, SR-3, SR-5, SR-6 | Govern third-party dependencies, vendors, support paths, and service risk | BCDR policy third-party dependency baseline | Partial | Draft Third-Party Dependency and Vendor Risk Standard |
| CTRL-012 | MA, PR.PS, RS.MI | MA-2, CM-3, SI-2 | Govern security maintenance windows, emergency changes, rollback, and risk acceptance | Maintenance-window governance drafted; Advisor evidence | Drafted | Assign approval authority and convert Advisor findings into window candidates |
| CTRL-013 | PR.IR, RC.RP | CP-2, CP-4, IR-3 | Exercise incident, BCDR, and leadership decision workflows | Consequence-based tabletop program drafted | Drafted | Build first tabletop package from source evidence |
| CTRL-014 | ID.IM, GV.OV | CA-2, CA-7, IR-4, PM-14 | Convert incidents, exercises, and findings into corrective actions and continuous improvement | Existing docs require after-action tracking | Not started | Draft After-Action and Corrective Action Standard |
| CTRL-015 | PR.DS, RS.AN | MP-4, PT-2, AU-9 | Define evidence handling and sensitive-data boundaries for investigations and documentation | Repo rules and source evidence boundaries exist | Partial | Draft Security Evidence Handling Standard |

## Supporting Standards Started

| Control area | Supporting artifact |
| --- | --- |
| Risk and acceptance | [Cyber Risk Register and Risk Acceptance Standard](cyber-risk-register-and-acceptance-standard.md) |
| Critical services | [Critical Service Register](critical-service-register.md) |
| Backup, restore, and recovery | [Backup, Restore, and Recovery Validation Standard](backup-restore-recovery-validation-standard.md) |
| Evidence handling | [Security Evidence Handling Standard](security-evidence-handling-standard.md) |
| Governance | [Security Governance Charter](security-governance-charter.md) |
| Identity and access | [Identity and Access Control Standard](identity-and-access-control-standard.md) |
| Logging and monitoring | [Logging, Monitoring, and Alerting Standard](logging-monitoring-alerting-standard.md) |
| Vulnerability and patching | [Vulnerability and Patch Management Standard](vulnerability-and-patch-management-standard.md) |
| Azure hardening | [Azure Security Baseline and Hardening Standard](azure-security-baseline-and-hardening-standard.md) |
| Change and configuration | [Secure Change and Configuration Management Standard](secure-change-and-configuration-management-standard.md) |
| Incident communications | [Incident Communications Plan](incident-communications-plan.md) |
| Third-party/vendor risk | [Third-Party Dependency and Vendor Risk Standard](third-party-dependency-and-vendor-risk-standard.md) |
| Data classification | [Data Classification and Handling Standard](data-classification-and-handling-standard.md) |
| Secure SDLC and integrations | [Secure SDLC and Integration Security Standard](secure-sdlc-and-integration-security-standard.md) |
| After-action and corrective action | [After-Action and Corrective Action Standard](after-action-and-corrective-action-standard.md) |
| Metrics and reporting | [Security Metrics and Leadership Reporting Standard](security-metrics-and-leadership-reporting-standard.md) |
| Exceptions | [Security Exception Standard](security-exception-standard.md) |
| Training and exercises | [Security Training and Role-Based Exercise Plan](security-training-and-role-based-exercise-plan.md) |

## Initial NIST Implementation Backlog

| Priority | Control IDs | Work package | Output |
| --- | --- | --- | --- |
| 1 | CTRL-009 | Incident management policy | Approved policy, incident commander model, severity authority, communications thresholds |
| 1 | CTRL-003 | Risk register and risk acceptance | Register template, accepted-risk workflow, maintenance deferral handling |
| 1 | CTRL-004 | Critical service register | Service inventory, owners, dependencies, data class, RTO/RPO, recovery path |
| 1 | CTRL-010 | Backup/restore validation | Recovery validation standard and test evidence model |
| 2 | CTRL-008 | Logging and monitoring | Log source inventory, retention, alert routing, owner, test cadence |
| 2 | CTRL-005 | Identity and access | Access control policy, admin model, PIM/JIT, access review cadence |
| 2 | CTRL-006, CTRL-007 | Azure hardening and patching | Azure baseline, hardening backlog, maintenance windows |
| 2 | CTRL-001, CTRL-002 | Governance and GitHub control plane | Security charter, CODEOWNERS, branch rules, leadership reporting |
| 3 | CTRL-011 | Vendor and third-party risk | Vendor dependency register and escalation model |
| 3 | CTRL-013, CTRL-014 | Exercises and continuous improvement | Tabletop package and after-action standard |

## Evidence Sources

| Source | Evidence use |
| --- | --- |
| Azure Advisor evidence summary | Current cloud security, reliability, backup, logging, encryption, and maintenance-window demand |
| Source evidence register | BCDR policy baseline, Azure risk assessment themes, Azure transformation target model |
| Threat Hound posture snapshot | Fresh Azure/Okta/IaC posture evidence mapped to controls, services, risks, and maintenance windows |
| Incident response protocols and severity model | Draft incident operating model |
| BCDR tabletop and software review program | BCDR and tabletop operating model |
| Security maintenance window governance | Maintenance-window control model |
| Security tool review register | Tool ownership, logging, evidence, and support-path model |

## Review Cadence

- Update this register weekly while the foundation program is forming.
- Review with leadership monthly or after major incidents, high-risk findings, denied maintenance windows, or completed tabletop exercises.
- Do not mark a control as `Implemented`, `Measured`, `Tested`, or `Exercised` without evidence reference and owner signoff.

# Security Documentation Gap Assessment

This assessment defines the current documentation gap for the Organization's security office and the documentation set required to operate a foundation-first security, reliability, incident response, BCDR, and NIST-aligned program.

This is not a statement that the organization has no policies anywhere. It is a working assessment of what is missing, incomplete, unverified, or not yet operationalized in the current security-office documentation surface.

## Assessment Method

Inputs:

- current `purple-team-exercises` documentation set
- Azure Advisor evidence summary from 2026-05-20
- BCDR policy source summary
- Azure risk assessment source summary
- Azure cloud transformation source summary
- NIST CSF 2.0, NIST SP 800-53 Rev. 5, NIST SP 800-61 Rev. 3, and CISA incident response planning guidance

Assessment statuses:

| Status | Meaning |
| --- | --- |
| Present | A draft or source artifact exists in this repo or a summarized source document |
| Partial | A document exists but lacks owners, evidence, operating procedure, approval path, or validation |
| Missing | No usable document is present in the current security-office documentation surface |
| External source | A source exists outside this repo and needs sanitized incorporation or governed reference |
| Needs approval | A draft exists but requires leadership or control-owner review |

## Current Documentation Inventory

| Document | Status | Use |
| --- | --- | --- |
| `README.md` | Present | Repo index and operating boundary |
| `AGENTS.md` | Present | Safety and documentation rules for this repo |
| `high-assurance-documentation-standard.md` | Present draft | Documentation quality gate, evidence discipline, review model, and assurance levels |
| `security-office-operating-doctrine.md` | Present draft | Security office operating doctrine for foundation-first execution |
| `document-control-index.md` | Present draft | Document inventory, assurance state, approval path, and next hardening action |
| `user-durability-red-team-program.md` | Present | Purple-team/user durability program doctrine |
| `threat-procedure-library.md` | Present | Threat procedure library and simulation boundaries |
| `bcdr-tabletop-and-software-review-program.md` | Present | BCDR, tabletop, and software review program |
| `bcdr-planning-stakeholder-roster.md` | Present | Initial BCDR/tabletop participant roster |
| `cio-foundation-first-security-program-response.md` | Present | Leadership response and sequencing model |
| `nist-csf-2-assessment-and-alignment.md` | Present | CSF 2.0 assessment model |
| `incident-response-protocols-and-severity-model.md` | Present | Incident roles, severity, incident types, lifecycle, closure criteria |
| `consequence-based-bcdr-tabletop-program.md` | Present | Leadership-pressure tabletop design |
| `security-maintenance-window-governance.md` | Present | Controlled security maintenance window model |
| `security-tool-review-register.md` | Present | Tool review model |
| `azure-advisor-evidence-2026-05-20.md` | Present | Sanitized Azure Advisor evidence summary |
| `source-evidence-register-2026-05-20.md` | Present | Sanitized source register for PDFs and Advisor exports |
| `threat-hound-posture-snapshot-and-control-crosswalk.md` | Present draft | Threat Hound audit-to-control crosswalk runbook |
| `threat-hound-snapshot-gap-register-template.md` | Present draft | Snapshot gap register template |
| `compliance-control-book-intake-request.md` | Present draft | Compliance control-book intake request |
| `nist-control-implementation-register.md` | Present | Initial NIST implementation control backlog |
| `incident-management-policy.md` | Present draft | Incident management policy authority |
| `cyber-risk-register-and-acceptance-standard.md` | Present draft | Risk register and risk acceptance standard |
| `critical-service-register.md` | Present draft | Critical service inventory structure |
| `backup-restore-recovery-validation-standard.md` | Present draft | Recovery validation standard |
| `security-evidence-handling-standard.md` | Present draft | Evidence handling and GitHub boundary standard |
| `security-governance-charter.md` | Present draft | Security governance and documentation control-plane charter |
| `identity-and-access-control-standard.md` | Present draft | Identity, access, privileged access, and access review standard |
| `logging-monitoring-alerting-standard.md` | Present draft | Logging, monitoring, alert routing, and evidence standard |
| `vulnerability-and-patch-management-standard.md` | Present draft | Vulnerability and patch remediation standard |
| `azure-security-baseline-and-hardening-standard.md` | Present draft | Azure hardening and baseline standard |
| `secure-change-and-configuration-management-standard.md` | Present draft | Secure change, IaC, drift, and configuration management standard |
| `incident-communications-plan.md` | Present draft | Incident communication plan |
| `third-party-dependency-and-vendor-risk-standard.md` | Present draft | Third-party and vendor risk standard |
| `data-classification-and-handling-standard.md` | Present draft | Data classification and handling standard |
| `secure-sdlc-and-integration-security-standard.md` | Present draft | Secure software and integration standard |
| `after-action-and-corrective-action-standard.md` | Present draft | After-action and corrective action standard |
| `security-metrics-and-leadership-reporting-standard.md` | Present draft | Security metrics and leadership reporting standard |
| `security-exception-standard.md` | Present draft | Security exception standard |
| `security-training-and-role-based-exercise-plan.md` | Present draft | Role-based training and exercise plan |
| `rules-of-engagement-template.md` | Present | Exercise authorization template |
| `exercise-intake-template.md` | Present | Exercise intake template |
| `scenario-backlog.md` | Present | Initial scenario backlog |

## Critical Documentation Gaps

These gaps block a mature NIST, IRP, BCDR, and security-office operating model.

| Priority | Gap | Current state | Required document or register | Why it matters |
| --- | --- | --- | --- | --- |
| 1 | High-assurance documentation quality gate | Present draft | High-Assurance Documentation Standard | Prevents policy, incident, BCDR, and NIST artifacts from becoming unreviewed narrative instead of decision-grade operating documents |
| 1 | Security office operating doctrine | Present draft | Security Office Operating Doctrine | Converts the foundation-first directive into a disciplined operating model with cadence, decision rights, maintenance, tabletop, and control-plane expectations |
| 1 | Document control index | Present draft | Document Control Index | Tracks assurance state, audience, evidence boundary, approval path, and next hardening action across the documentation set |
| 1 | Security governance charter | Present draft | Security Governance Charter | Defines authority, decision rights, review cadence, GitHub control plane, and leadership visibility |
| 1 | Control ownership model | Partial | Control Owner RACI | Assigns NIST/control ownership across security, IT, apps, data, legal/privacy, PMO, and business owners |
| 1 | Risk register and risk acceptance | Present draft | Cyber Risk Register and Risk Acceptance Standard | Converts gaps, denied maintenance windows, and accepted exceptions into accountable decisions |
| 1 | System and critical service register | Present draft | Critical Service Register | Required for BCDR, NIST Identify, RTO/RPO, incident severity, and owner mapping |
| 1 | Incident management policy | Present draft | Incident Management Policy | Converts incident response protocols into approved operating policy |
| 1 | Incident communication plan | Present draft | Incident Communications Plan | Defines executive, business, customer, vendor, legal/privacy, and regulator communication paths |
| 1 | Evidence handling standard | Present draft | Security Evidence Handling Standard | Prevents raw sensitive data from being stored in GitHub while preserving auditability |
| 1 | Backup and restore standard | Present draft | Backup, Restore, and Recovery Validation Standard | Turns BCDR policy into testable recovery requirements |
| 1 | Security maintenance policy | Present draft | Security Maintenance Window Governance | Needs approval, owner mapping, and linkage to change management |
| 2 | Access control and identity policy | Present draft | Identity and Access Control Standard | Required for MFA, privileged access, PIM/JIT, admin separation, and access reviews |
| 2 | Logging and monitoring standard | Present draft | Logging, Monitoring, and Alerting Standard | Required for IRP execution, detection, evidence, and Advisor logging gaps |
| 2 | Vulnerability and patch management standard | Present draft | Vulnerability and Patch Management Standard | Required for missing updates, vulnerability assessment, maintenance windows, and risk treatment |
| 2 | Cloud security baseline | Present draft | Azure Security Baseline and Hardening Standard | Required for private link, VNet rules, NSG restrictions, storage, SQL, Key Vault, App Service, Defender, and TLS |
| 2 | Configuration and change management | Present draft | Secure Change and Configuration Management Standard | Required for IaC, GitHub PRs, drift, emergency changes, and rollback |
| 2 | Third-party and vendor risk | Present draft | Third-Party Dependency and Vendor Risk Standard | Required for BCDR, vendor outage, support paths, data classes, and contractual escalation |
| 2 | Data classification and handling | Present draft | Data Classification and Handling Standard | Required for ePHI, confidential data, evidence boundaries, backups, and incident reporting |
| 2 | Secure software and integration standard | Present draft | Secure SDLC and Integration Security Standard | Required for custom apps, CI/CD, code review, secrets, API tokens, and service integrations |
| 3 | Security tool inventory | Present draft | Tool Review Register | Needs populated inventory, owners, evidence state, and disposition |
| 3 | Tabletop after-action standard | Present draft | After-Action and Corrective Action Standard | Required to turn exercises and incidents into tracked remediation |
| 3 | Metrics and reporting standard | Present draft | Security Metrics and Leadership Reporting Standard | Required for CIO visibility and operating rhythm |
| 3 | Exception management | Present draft | Security Exception Standard | Required for temporary deviations from policy or delayed remediation |
| 3 | Training and awareness plan | Present draft | Security Training and Role-Based Exercise Plan | Required for users, service desk, admins, developers, leaders, and incident roles |

## Policy Set To Draft

Draft these as first-class Markdown artifacts.

| Wave | Artifact | Owner to assign | Approval path |
| --- | --- | --- | --- |
| 1 | High-Assurance Documentation Standard | Security owner | CIO, security, compliance, legal/privacy |
| 1 | Security Office Operating Doctrine | CIO / security owner | CIO, security, IT, PMO |
| 1 | Document Control Index | Security owner / compliance | Security, compliance |
| 1 | Security Governance Charter | CIO / security owner | CIO, security, IT, legal/privacy |
| 1 | Incident Management Policy | Security owner | CIO, security, IT, communications, legal/privacy |
| 1 | Cyber Risk Register and Risk Acceptance Standard | Security owner | CIO, risk owner, business owner |
| 1 | Critical Service Register | Security and IT | Security, IT, application/data owners, business owners |
| 1 | Backup, Restore, and Recovery Validation Standard | IT / BCDR owner | CIO, security, IT, application owners |
| 1 | Security Evidence Handling Standard | Security owner | Security, legal/privacy |
| 2 | Identity and Access Control Standard | IT / security engineering | Security, IT, application owners |
| 2 | Logging, Monitoring, and Alerting Standard | Security operations | Security, IT, application owners |
| 2 | Vulnerability and Patch Management Standard | Security engineering / IT | Security, IT, business owners |
| 2 | Azure Security Baseline and Hardening Standard | Security engineering / cloud owner | Security, IT, cloud/app owners |
| 2 | Secure Change and Configuration Management Standard | Platform / IT | Security, IT, PMO |
| 2 | Third-Party Dependency and Vendor Risk Standard | Vendor management / security | Security, procurement, legal/privacy, business owners |
| 2 | Data Classification and Handling Standard | Data owner / legal/privacy | Security, legal/privacy, data owners |
| 3 | Secure SDLC and Integration Security Standard | Development / security | Security, development, application owners |
| 3 | After-Action and Corrective Action Standard | Security operations / PMO | Security, IT, business owners |
| 3 | Security Metrics and Leadership Reporting Standard | Security owner | CIO, security, IT |
| 3 | Security Exception Standard | Security owner | CIO, risk owner, business owner |
| 3 | Security Training and Role-Based Exercise Plan | Security / HR | Security, HR, IT, business owners |

## NIST Mapping For Gaps

| Gap family | CSF 2.0 mapping | SP 800-53 Rev. 5 families |
| --- | --- | --- |
| Governance, policy, oversight, risk acceptance | GV.OC, GV.RM, GV.RR, GV.PO, GV.OV | PM, PL, RA, CA |
| Asset and critical service inventory | ID.AM, ID.RA | CM, PM, RA |
| Identity and access | PR.AA, GV.RR | AC, IA, PS |
| Data protection and handling | PR.DS | MP, PT, SC |
| Cloud/platform hardening | PR.PS, PR.IR | CM, SC, SI |
| Logging, monitoring, detection | DE.CM, DE.AE | AU, SI, IR |
| Incident management | RS.MA, RS.AN, RS.CO, RS.MI | IR, AU, CP |
| Recovery and BCDR | RC.RP, RC.CO, PR.IR | CP, IR, MA |
| Third-party dependencies | GV.SC, ID.AM | SA, SR, RA |
| Maintenance and patching | PR.PS, RS.MI | MA, CM, SI |
| Secure software and integrations | GV.SC, PR.PS, DE.CM | SA, SI, SC, AC |
| Continuous improvement | ID.IM | CA, PM, IR |

## Immediate Documentation Backlog

| Order | Artifact | Reason to start now |
| ---: | --- | --- |
| 1 | Incident Management Policy | No stable incident operating standard can exist without policy authority |
| 2 | Initial NIST Control Implementation Register | Converts evidence into controls, owners, status, and next actions |
| 3 | Cyber Risk Register and Risk Acceptance Standard | Makes maintenance-window denials and open gaps explicit decisions |
| 4 | Critical Service Register | BCDR, severity, and recovery cannot be evaluated without services and owners |
| 5 | Security Governance Charter | Establishes GitHub, review, CODEOWNERS, and leadership cadence |
| 6 | Backup, Restore, and Recovery Validation Standard | Turns BCDR policy into testable recovery evidence |
| 7 | Logging, Monitoring, and Alerting Standard | IRP cannot work without evidence and alert routing |
| 8 | Identity and Access Control Standard | Highest-leverage control area for cloud, SaaS, and service desk risk |
| 9 | Azure Security Baseline and Hardening Standard | Directly addresses Advisor and Azure risk assessment findings |
| 10 | Vulnerability and Patch Management Standard | Directly supports maintenance windows and patch/update findings |

## Validation Needed

- Confirm which of the Organization's policies already exist outside this repo.
- Confirm policy owners and approval authority.
- Confirm whether GitHub is approved as the sanitized documentation control plane.
- Confirm where restricted evidence, raw logs, tickets, contacts, and sensitive source documents must live.
- Confirm current Azure, SaaS, identity, endpoint, service desk, and application owner lists.
- Confirm current incident response tooling, ticketing workflow, and communications channels.
- Confirm current BCDR plan location and whether the placeholder sections in the source policy have been completed elsewhere.
- Request Compliance's current control book, policy inventory, evidence requirements, exception process, and audit calendar, then map it to the current GitHub documentation set.

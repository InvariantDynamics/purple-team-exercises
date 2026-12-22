# Document Control Index

This index tracks the Organization's security documentation set, intended audience, assurance state, evidence boundary, approval path, and next hardening action.

Use this index to keep the documentation surface disciplined as the security office moves from draft artifacts to approved operating policy.

## Control Fields

| Field | Meaning |
| --- | --- |
| Status | Draft, review, approved, superseded, retired |
| Assurance | L0 working note, L1 structured draft, L2 evidence-bound draft, L3 operational draft, L4 approved artifact, L5 exercised artifact |
| Evidence boundary | What type of evidence is allowed in the document |
| Approval path | Owners who must approve before operational use |
| Next hardening action | Highest-value step to improve assurance |

## Core Governance And Control Plane

| Document | Audience | Status | Assurance | Evidence boundary | Approval path | Next hardening action |
| --- | --- | --- | --- | --- | --- | --- |
| [README](../README.md) | All repo users | Draft | L2 | Sanitized repo boundary and index only | Security owner | Keep index current as documents are added |
| [High-Assurance Documentation Standard](high-assurance-documentation-standard.md) | Security, IT, compliance, leadership | Draft | L3 | Sanitized documentation-control requirements | Security, compliance, legal/privacy, CIO | Approve as documentation quality gate |
| [Security Office Operating Doctrine](security-office-operating-doctrine.md) | Security, IT, PMO, leadership | Draft | L3 | Sanitized operating model and decision doctrine | CIO, security, IT | Review with CIO as foundation-first execution model |
| [Distributed Leadership and Participant Empowerment Standard](distributed-leadership-and-participant-empowerment-standard.md) | Security, IT, compliance, legal/privacy, leadership | Draft | L3 | Sanitized role, authority, drill, and participant-experience requirements | Security, IT, compliance, legal/privacy, CIO | Approve as tabletop and incident participation model |
| [Security Governance Charter](security-governance-charter.md) | Leadership, security, IT, PMO | Draft | L3 | Sanitized governance and decision rights | CIO, security, IT, legal/privacy | Assign governance body members and CODEOWNERS |
| [Security Documentation Gap Assessment](security-documentation-gap-assessment.md) | Security, compliance, leadership | Draft | L2 | Source-derived summaries and missing-evidence statements | Security, compliance | Cross-check against compliance control book |
| [Document Control Index](document-control-index.md) | Security, compliance, leadership | Draft | L2 | Sanitized document metadata only | Security, compliance | Add owners, review dates, and approval state |
| [Source Evidence Register - 2026-05-20](source-evidence-register-2026-05-20.md) | Security, compliance | Draft | L2 | Sanitized source summaries only | Security, legal/privacy, compliance | Assign evidence IDs and restricted-system locations |
| [Security Evidence Handling Standard](security-evidence-handling-standard.md) | Security, IT, legal/privacy, compliance | Draft | L3 | Evidence classes and handling rules only | Security, legal/privacy | Align with records retention and legal hold process |
| [Compliance Control Book Intake Request](compliance-control-book-intake-request.md) | Compliance, security, audit | Draft | L2 | Sanitized request and mapping fields only | Security, compliance | Send to compliance and reconcile returned control book |
| [CIO Security Readiness Book - 2026-05-21](cio-security-readiness-book-2026-05-21.md) | CIO, security, IT, BCDR, compliance | Draft | L2 | Sanitized decision packet, source links, and PR references only | CIO, security, IT, legal/privacy | Review maintenance-window and SecOps OpenAI decision requests |
| [CIO Security Status Email Draft - 2026-05-21](cio-security-status-email-draft-2026-05-21.md) | CIO and security owner | Draft | L1 | Sanitized email language only | Security owner | Thread into original CIO email after final recipient/thread confirmation |

## NIST, Risk, And Reporting

| Document | Audience | Status | Assurance | Evidence boundary | Approval path | Next hardening action |
| --- | --- | --- | --- | --- | --- | --- |
| [NIST CSF 2.0 Assessment and Alignment](nist-csf-2-assessment-and-alignment.md) | Security, compliance, leadership | Draft | L2 | Source-derived and tool-observed summaries | Security, compliance, CIO | Add control owners and target maturity decisions |
| [NIST Control Implementation Register](nist-control-implementation-register.md) | Security, IT, control owners | Draft | L2 | Sanitized control status and evidence IDs | Security, IT, compliance | Populate owner, due date, evidence ID, and exception fields |
| [Cyber Risk Register and Risk Acceptance Standard](cyber-risk-register-and-acceptance-standard.md) | Leadership, security, risk owners | Draft | L3 | Sanitized risk statements and decision fields | CIO, security, business owners | Open initial high-risk entries from Advisor and source reports |
| [Security Exception Standard](security-exception-standard.md) | Security, IT, business owners | Draft | L3 | Sanitized exception records only | CIO, security, affected owner | Define exception expiration and review workflow |
| [Security Metrics and Leadership Reporting Standard](security-metrics-and-leadership-reporting-standard.md) | Leadership, security, IT | Draft | L3 | Aggregate metrics and sanitized decision requests | CIO, security, IT | Create first monthly posture report template |

## Incident Response And Communications

| Document | Audience | Status | Assurance | Evidence boundary | Approval path | Next hardening action |
| --- | --- | --- | --- | --- | --- | --- |
| [Incident Management Policy](incident-management-policy.md) | Security, IT, leadership | Draft | L3 | Sanitized policy and role model | CIO, security, IT, legal/privacy | Approve severity authority and incident commander model |
| [Incident Response Protocols and Severity Model](incident-response-protocols-and-severity-model.md) | Security, IT, service desk, application owners | Draft | L3 | Sanitized protocols and severity thresholds | Security, IT, legal/privacy | Tabletop SEV-1 identity and cloud-control-plane scenarios |
| [Incident Communications Plan](incident-communications-plan.md) | Communications, legal/privacy, security, leadership | Draft | L3 | Sanitized communications roles and templates | Communications, legal/privacy, CIO | Confirm notification triggers and spokesperson authority |
| [After-Action and Corrective Action Standard](after-action-and-corrective-action-standard.md) | Security, IT, PMO, business owners | Draft | L3 | Sanitized after-action records and corrective actions | Security, IT, PMO | Attach to first incident/tabletop after-action cycle |

## BCDR, Recovery, And Tabletop

| Document | Audience | Status | Assurance | Evidence boundary | Approval path | Next hardening action |
| --- | --- | --- | --- | --- | --- | --- |
| [BCDR Tabletop and Software Review Program](bcdr-tabletop-and-software-review-program.md) | BCDR team, security, IT, leadership | Draft | L3 | Sanitized program design and review model | CIO, security, IT, BCDR owner | Map critical services and first exercise schedule |
| [BCDR Planning and Response-Game Stakeholder Roster](bcdr-planning-stakeholder-roster.md) | Security, BCDR, PMO, leadership | Draft | L2 | User-provided roster; no private contact data | Security, BCDR owner, PMO | Confirm names, roles, and exercise cell assignments |
| [Consequence-Based BCDR Tabletop Program](consequence-based-bcdr-tabletop-program.md) | Leadership, white cell, business owners | Draft | L3 | Sanitized scenarios and decision injects | CIO, security, BCDR owner, legal/privacy | Build first pressure-tested scenario packet |
| [Critical Service Register](critical-service-register.md) | Security, IT, application owners, BCDR | Draft | L2 | Sanitized service metadata only | Security, IT, business owners | Populate services, owners, RTO/RPO, dependencies |
| [Backup, Restore, and Recovery Validation Standard](backup-restore-recovery-validation-standard.md) | IT, security, application owners | Draft | L3 | Sanitized recovery criteria and evidence IDs | CIO, IT, security | Execute first restore test and record evidence ID |

## Maintenance, Change, And Platform Security

| Document | Audience | Status | Assurance | Evidence boundary | Approval path | Next hardening action |
| --- | --- | --- | --- | --- | --- | --- |
| [Security Maintenance Window Governance](security-maintenance-window-governance.md) | Security, IT, service owners, leadership | Draft | L3 | Sanitized maintenance decisions and risk acceptance | CIO, security, IT, service owners | Approve recurring standard and emergency window model |
| [Secure Change and Configuration Management Standard](secure-change-and-configuration-management-standard.md) | IT, platform, engineering, security | Draft | L3 | Sanitized change/IaC requirements | Security, IT, PMO | Define branch protection, IaC review, rollback evidence |
| [Azure Security Baseline and Hardening Standard](azure-security-baseline-and-hardening-standard.md) | Cloud/platform owners, security | Draft | L3 | Sanitized Azure hardening requirements | Security, IT/cloud owner | Map Advisor and risk assessment findings into backlog |
| [Vulnerability and Patch Management Standard](vulnerability-and-patch-management-standard.md) | Security, IT, service owners | Draft | L3 | Sanitized vuln and patch requirements | Security, IT, business owners | Set SLA targets and exception workflow |
| [Logging, Monitoring, and Alerting Standard](logging-monitoring-alerting-standard.md) | Security operations, IT, app owners | Draft | L3 | Sanitized logging and alerting requirements | Security, IT, app owners | Build critical-source log coverage matrix |
| [Identity and Access Control Standard](identity-and-access-control-standard.md) | Security, IT, IAM, service desk | Draft | L3 | Sanitized access requirements | Security, IT, IAM owner | Start privileged access and access-review evidence plan |

## Data, Software, Vendors, And Tools

| Document | Audience | Status | Assurance | Evidence boundary | Approval path | Next hardening action |
| --- | --- | --- | --- | --- | --- | --- |
| [Data Classification and Handling Standard](data-classification-and-handling-standard.md) | Security, legal/privacy, data owners | Draft | L3 | Sanitized data categories and handling rules | Security, legal/privacy, data owners | Align to compliance and records-retention requirements |
| [Secure SDLC and Integration Security Standard](secure-sdlc-and-integration-security-standard.md) | Engineering, integration owners, security | Draft | L3 | Sanitized SDLC and integration requirements | Security, engineering, app owners | Map Salesforce, MuleSoft, AMS, and custom app controls |
| [Third-Party Dependency and Vendor Risk Standard](third-party-dependency-and-vendor-risk-standard.md) | Vendor owners, legal/privacy, security | Draft | L3 | Sanitized vendor and dependency requirements | Security, procurement, legal/privacy | Populate critical vendor support and BCDR paths |
| [Security Tool Review Register](security-tool-review-register.md) | Security, IT, leadership | Draft | L2 | Sanitized tool inventory and disposition | Security, IT, CIO | Populate inventory and renewal/coverage decisions |
| [Azure Advisor Evidence Summary - 2026-05-20](azure-advisor-evidence-2026-05-20.md) | Security, IT, leadership | Draft | L2 | Aggregated Advisor findings only | Security, IT/cloud owner | Convert high/medium findings into risk and remediation records |
| [Threat Hound Posture Snapshot and Control Crosswalk](threat-hound-posture-snapshot-and-control-crosswalk.md) | Security, IT, compliance | Draft | L2 | Sanitized Threat Hound snapshot outputs only | Security, IT, compliance | Run approved fresh snapshot and import summarized findings |
| [Threat Hound Snapshot Gap Register Template](threat-hound-snapshot-gap-register-template.md) | Security, IT, control owners | Draft | L2 | Sanitized gap records only | Security, IT | Use after first approved Threat Hound audit |

## Exercises, Rules, And Training

| Document | Audience | Status | Assurance | Evidence boundary | Approval path | Next hardening action |
| --- | --- | --- | --- | --- | --- | --- |
| [User Durability and Red-Team Validation Program](user-durability-red-team-program.md) | Security, IT, leadership | Draft | L3 | Authorized simulation design only | CIO, security, legal/privacy | Confirm exercise authorization and safety controls |
| [Threat Procedure Library](threat-procedure-library.md) | Security, assessors, blue team | Draft | L2 | Defensive procedure descriptions only | Security, legal/privacy | Review for safety and remove any unsafe operational detail |
| [Rules of Engagement Template](rules-of-engagement-template.md) | Exercise sponsors, assessors, white cell | Draft | L3 | Scope, authorization, and safety controls only | Executive sponsor, security, legal/privacy | Approve as required before any live activity |
| [Exercise Intake Template](exercise-intake-template.md) | Exercise requesters, security | Draft | L2 | Sanitized exercise intake fields only | Security, white cell | Add intake routing and approval SLA |
| [Scenario Backlog](scenario-backlog.md) | Security, white cell, blue team | Draft | L2 | Sanitized scenario outlines only | Security, legal/privacy | Score scenarios by business impact and control objective |
| [Security Training and Role-Based Exercise Plan](security-training-and-role-based-exercise-plan.md) | Security, IT, HR, business owners | Draft | L3 | Sanitized training and exercise requirements | Security, HR, IT | Build role-based training calendar |

## Immediate Control Actions

| Priority | Action | Owner to assign | Output |
| ---: | --- | --- | --- |
| 1 | Approve high-assurance documentation standard as the packet quality gate | Security owner / CIO | Approved standard and PR review rule |
| 2 | Confirm GitHub as sanitized control plane and name restricted evidence systems | Security, IT, legal/privacy | Evidence boundary decision |
| 3 | Assign owners to all L3 policy/standard drafts | Security owner / PMO | Owner field updates |
| 4 | Reconcile this index with compliance's current control book | Security / compliance | Control-book crosswalk |
| 5 | Run approved Threat Hound posture snapshot | Security operations | Sanitized posture summary and gap register |
| 6 | Convert Azure Advisor high/medium findings into risk and remediation records | Security / cloud owner | Risk register and maintenance backlog |
| 7 | Schedule first consequence-based BCDR tabletop | Security / BCDR owner / CIO | Exercise package and after-action plan |

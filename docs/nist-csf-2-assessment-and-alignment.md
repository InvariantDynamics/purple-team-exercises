# NIST CSF 2.0 Assessment and Alignment

This document defines the Organization's security assessment model for NIST Cybersecurity Framework 2.0 alignment. It is designed to produce a leadership-visible Current Profile, Target Profile, evidence register, gap register, and remediation backlog.

## Authoritative References

- NIST Cybersecurity Framework 2.0: https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20
- NIST CSF 2.0 Organizational Profiles: https://www.nist.gov/cyberframework/profiles
- NIST SP 800-61 Rev. 3, Incident Response Recommendations and Considerations for Cybersecurity Risk Management: https://csrc.nist.gov/pubs/sp/800/61/r3/final
- NIST SP 800-34 Rev. 1, Contingency Planning Guide for Federal Information Systems: https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final
- NIST SP 800-53 Rev. 5, Security and Privacy Controls for Information Systems and Organizations: https://csrc.nist.gov/Pubs/sp/800/53/r5/upd1/Final

## Assessment Outputs

The NIST assessment is complete only when these outputs exist:

| Output | Description | Review owner |
| --- | --- | --- |
| Current Profile | Evidence-backed current state for each CSF 2.0 category | Security owner |
| Target Profile | Required operating state for the Organization | Executive sponsor and security owner |
| Gap Register | Difference between current and target state | Security owner and control owners |
| Evidence Register | Linkable evidence, evidence boundary, owner, date, and confidence | Security and IT |
| Risk Register | Risk statement, likelihood, impact, owner, treatment, and deadline | Leadership |
| Remediation Backlog | Action, owner, due date, validation step, and dependency | Security, IT, application owners |
| Executive Summary | Material risks, accepted risks, progress, decisions needed, and next maintenance windows | CIO / leadership |

Use the [Azure Advisor Evidence Summary - 2026-05-20](azure-advisor-evidence-2026-05-20.md) as an initial evidence source for cloud security, reliability, BCDR, maintenance, and tool-review gaps. Azure Advisor findings are evidence inputs, not automatic risk closure; each recommendation still needs owner validation, criticality mapping, and remediation or risk acceptance.

Use the [Source Evidence Register - 2026-05-20](source-evidence-register-2026-05-20.md) as the source crosswalk for the BCDR policy, Azure risk assessment, Azure transformation plan, and Azure Advisor evidence. Treat the PDFs as source inputs with sensitivity boundaries; validate current technical state before marking any control as implemented, measured, tested, or exercised.

Use the [NIST Control Implementation Register](nist-control-implementation-register.md) as the active control backlog. The CSF assessment identifies the outcome; the implementation register assigns control objectives, source evidence, status, and next action.

## Scoring Model

Use this maturity scale for each CSF 2.0 category and major subcategory cluster.

| Score | Name | Definition | Evidence expectation |
| --- | --- | --- | --- |
| 0 | Unknown | No reliable evidence exists or ownership is unclear | Missing evidence |
| 1 | Ad hoc | Activity occurs informally but is not repeatable or owned | Interviews, isolated examples |
| 2 | Documented | Procedure, owner, and expected outcome are documented | Approved doc or ticket pattern |
| 3 | Implemented | Control is operating in production or business process | Tool-observed or owner-attested evidence |
| 4 | Measured | Control has metrics, review cadence, exception handling, and leadership visibility | Dashboard, report, audit trail, review record |
| 5 | Exercised | Control is tested through tabletop, restore test, incident, simulation, or audit and lessons are tracked | Exercise record, after-action item, validation result |

Evidence confidence:

| Confidence | Meaning |
| --- | --- |
| Missing | No evidence has been collected |
| Asserted | A stakeholder stated the control exists |
| Documented | A current document describes the control |
| Tool-observed | A system, portal, log, ticket, PR, or report shows the control state |
| Tested | A test, restore, access review, alert validation, or query confirms behavior |
| Exercised | A tabletop, response game, incident review, or audit tested decisions and workflow |

## NIST CSF 2.0 Category Assessment Matrix

| Function | Category | Assessment question | Evidence required | Target state | Primary owners |
| --- | --- | --- | --- | --- | --- |
| Govern | GV.OC Organizational Context | Are mission, stakeholders, critical services, legal/regulatory drivers, and risk context understood? | Business service list, stakeholder roster, legal/privacy inputs, critical process map | Critical services and expectations are documented and reviewed by leadership | Executive sponsor, security, business owners |
| Govern | GV.RM Risk Management Strategy | Is cybersecurity risk appetite, prioritization, acceptance, and treatment defined? | Risk register, acceptance records, prioritization criteria, board/CIO decisions | Risk decisions are explicit, time-bound, owned, and traceable | CIO, security owner, business owners |
| Govern | GV.RR Roles, Responsibilities, and Authorities | Are roles, authorities, escalation paths, and delegates defined? | RACI, incident command roster, application owner map, service desk escalation tree | Every critical function has a named owner and delegate | Leadership, security, IT, PMO |
| Govern | GV.PO Policy | Are security, IR, BCDR, access, maintenance, and evidence policies approved and maintained? | Policy repo, PR approvals, review cadence, exception register | Policies are versioned, reviewed, and tied to controls | Security owner, legal/privacy, IT |
| Govern | GV.OV Oversight | Does leadership receive meaningful risk, compliance, incident, and remediation status? | Status reports, metrics, remediation backlog, decision log | Leadership sees current risk, open decisions, and accepted risk | CIO, security owner |
| Govern | GV.SC Cybersecurity Supply Chain Risk Management | Are vendors, SaaS, integrations, support paths, and third-party risks governed? | Vendor inventory, contracts/SLA notes, token inventory, support escalation paths | Critical vendors have risk owner, escalation path, data class, and recovery role | Vendor management, application owners, security |
| Identify | ID.AM Asset Management | Do we know systems, SaaS, endpoints, identities, data stores, integrations, and owners? | Asset inventory, SaaS inventory, endpoint inventory, identity groups, integration map | Inventory is owner-backed and current for critical systems | IT, security, application owners |
| Identify | ID.RA Risk Assessment | Are threats, vulnerabilities, likelihood, impact, and business consequences assessed? | Risk assessments, vulnerability reports, audit results, threat scenarios | Risks are scored, prioritized, and converted into action | Security, IT, business owners |
| Identify | ID.IM Improvement | Are lessons learned and findings used to improve controls? | After-action reports, retrospectives, closed remediation evidence | Findings produce tracked changes and validation | Security, PMO, control owners |
| Protect | PR.AA Identity Management, Authentication, and Access Control | Are identities, MFA, privileged roles, admin separation, and access reviews governed? | Entra/IdP settings, admin group review, PIM/JIT evidence, access review records | Critical access is least-privilege, reviewed, and logged | IT, security, application owners |
| Protect | PR.AT Awareness and Training | Are users, IT, service desk, developers, and leaders trained for their roles? | Training records, tabletop attendance, service desk scripts, leadership briefings | Training maps to role-specific risks and incident decisions | HR/training, security, IT |
| Protect | PR.DS Data Security | Are sensitive data classes protected, retained, encrypted, backed up, and handled correctly? | Data classification, DLP settings, backup/export evidence, retention rules | Critical data has owner, class, protection, and recovery path | Data owners, security, IT |
| Protect | PR.PS Platform Security | Are endpoints, servers, SaaS, cloud, network, and application platforms hardened and maintained? | Patch status, baseline configs, vulnerability scans, EDR/MDR coverage | Platform controls are hardened, monitored, and patched through maintenance windows | IT, security engineering |
| Protect | PR.IR Technology Infrastructure Resilience | Can the technology estate operate under stress and recover? | Backup evidence, restore tests, redundancy maps, failover tests, degraded-mode procedures | Critical services have tested recovery and manual workarounds | IT, application owners, BCDR owners |
| Detect | DE.CM Continuous Monitoring | Are security, identity, endpoint, SaaS, cloud, network, and application signals monitored? | SIEM/MDR/EDR evidence, alert routing, log retention, coverage map | Monitoring coverage is owned and tested for critical systems | Security operations, IT |
| Detect | DE.AE Adverse Event Analysis | Are alerts and events triaged, correlated, scoped, and escalated consistently? | Triage procedures, sample cases, event timeline, enrichment sources | Analysts can build evidence-backed timelines and incident declarations | Security operations |
| Respond | RS.MA Incident Management | Is there a standard incident command process? | IRP, role roster, bridge process, incident ticket template, commander checklist | SEV-based incident command is repeatable and trained | Security owner, IT, communications |
| Respond | RS.AN Incident Analysis | Are incidents analyzed for scope, impact, root cause, and containment needs? | Case notes, forensic boundaries, analysis templates, evidence handling rules | Analysis is defensible, bounded, and decision-ready | Security operations, security engineering |
| Respond | RS.CO Incident Response Reporting and Communication | Are internal, executive, customer, legal, vendor, and regulator communications controlled? | Communications plan, notification thresholds, templates, approval flow | Comms are timely, accurate, approved, and recorded | Communications, legal/privacy, security |
| Respond | RS.MI Incident Mitigation | Are containment, eradication, and workaround actions authorized and tracked? | Containment playbooks, approval gates, change records, rollback plans | Mitigations are risk-scored, approved, and validated | Security, IT, application owners |
| Recover | RC.RP Incident Recovery Plan Execution | Can critical services be restored safely after cyber or reliability incidents? | Restore runbooks, backup tests, clean-room rebuild notes, recovery decision tree | Recovery is tested and integrated with IR command | IT, BCDR owners, application owners |
| Recover | RC.CO Incident Recovery Communication | Are recovery updates, customer/business impacts, and residual risks communicated? | Status templates, executive updates, business owner updates, after-action reports | Recovery communication is measured, approved, and tied to risk | Communications, leadership, security |

## NIST SP 800-53 Alignment Layer

Use CSF 2.0 as the executive outcome model and SP 800-53 Rev. 5 as the control catalog. Do not claim control equivalence without evidence. Use this table as the starting alignment layer.

| Control family | Organization use | Evidence examples |
| --- | --- | --- |
| AC Access Control | Least privilege, admin separation, SaaS access, service desk access | Access reviews, admin group exports, application roles |
| AT Awareness and Training | Role-based security training and tabletop attendance | Training records, exercise attendance, service desk scripts |
| AU Audit and Accountability | Logging, audit trails, log retention, admin action review | SIEM coverage, audit logs, retention settings |
| CA Assessment, Authorization, and Monitoring | Control validation and ongoing assessment | NIST profile, audit reports, control testing records |
| CM Configuration Management | Baselines, change control, maintenance windows | Change tickets, baseline configs, rollback plans |
| CP Contingency Planning | BCP/DR, backups, restore testing, alternate procedures | BIA, restore test evidence, recovery runbooks |
| IA Identification and Authentication | MFA, SSO, privileged identity, account lifecycle | IdP policy, MFA reports, PIM/JIT evidence |
| IR Incident Response | IRP, severity, command, reporting, lessons learned | Incident tickets, timelines, after-action reports |
| MA Maintenance | Planned security maintenance and controlled repair windows | Approved windows, maintenance records, risk acceptances |
| MP Media Protection | Handling of exports, backups, removable media, evidence | Media handling records, encryption, disposal logs |
| PE Physical and Environmental Protection | Office, data center, endpoint, and facility dependencies | Facility controls, vendor attestations, access logs |
| PL Planning | Policies, system security plans, risk plans | GitHub policy repo, approvals, review calendar |
| PM Program Management | Enterprise security governance and portfolio risk | Steering meetings, metrics, program backlog |
| PS Personnel Security | Joiner/mover/leaver and sensitive-role handling | HR workflows, termination checklists, access removal |
| PT PII Processing and Transparency | Privacy and regulated data handling | Privacy review, data maps, retention evidence |
| RA Risk Assessment | Threat, vulnerability, and business risk analysis | Risk register, vulnerability reports, likelihood/impact scoring |
| SA System and Services Acquisition | Vendor, SaaS, software, and integration risk | Vendor reviews, contract/SLA notes, security questionnaires |
| SC System and Communications Protection | Network, cloud, encryption, boundary, DNS/WAF | Network diagrams, firewall/WAF rules, TLS configs |
| SI System and Information Integrity | Vulnerability, patching, malware protection, monitoring | Patch reports, EDR status, vulnerability remediation |
| SR Supply Chain Risk Management | Third-party, dependency, and service provider risk | Vendor register, dependency review, support escalation |

## Evidence Rules

- Store policy, assessment, sanitized references, decisions, action items, and after-action reports in GitHub.
- Store raw operational evidence only in approved restricted systems.
- Every evidence entry needs owner, source system, date, boundary, confidence, and expiration or review date.
- Every gap needs an owner, target state, remediation path, validation method, and risk if delayed.
- Every accepted risk needs business owner, reason, compensating controls, expiration, and review trigger.

## Assessment Workflow

1. Confirm executive sponsor, assessment owner, reviewer list, and scope.
2. Build the critical service and system inventory.
3. Collect evidence for each CSF 2.0 category.
4. Score current state using the maturity and evidence-confidence model.
5. Define target state by service criticality and business risk.
6. Identify gaps, risks, dependencies, and required maintenance windows.
7. Convert gaps into GitHub issues, Threat Hound cases, tickets, or approved project tasks.
8. Review with leadership and record accepted risk.
9. Validate remediations through tests, restore exercises, access reviews, or tabletop decisions.
10. Update Current Profile, Target Profile, and executive summary monthly.

## Leadership Reporting Template

| Section | Required content |
| --- | --- |
| Executive risk posture | Top risks, trend, and decisions needed |
| Material changes | New findings, closed gaps, accepted risks, new dependencies |
| CSF progress | Current and target score by function and category |
| BCDR readiness | Critical service recovery status and untested assumptions |
| IR readiness | Incident protocol maturity, severity drills, open playbook gaps |
| Maintenance windows | Approved, completed, deferred, and risk-accepted windows |
| Tool review | Coverage, duplicate tools, missing owners, unsupported systems, and tool dispositions from the [Security Tool Review Register](security-tool-review-register.md) |
| Next decisions | Specific asks with owner and deadline |

# CIO Security Readiness Book - 2026-05-21

Status: Draft for CIO review
Owner: Security owner
Executive sponsor: CIO / delegated executive sponsor
Audience: CIO, security, IT, BCDR owner, application owners, compliance, legal/privacy, PMO
Scope: the Organization's security governance, BCDR, incident response, maintenance windows, SecOps runbooks, and managed OpenAI enablement
Evidence boundary: Sanitized GitHub artifacts, source-derived summaries, PR status, and official vendor documentation only
Sensitive-data boundary: No raw logs, mailbox bodies, endpoint exports, regulated records, secrets, private contact lists, or production screenshots
Decision enabled: Approve maintenance-window authority and managed OpenAI workspace support for SecOps

## Executive Position

The Organization now has a versioned security operating base in GitHub for the areas the CIO asked to stabilize first:

- BCDR planning and tabletop design
- incident management policy and incident response protocols
- evidence handling and high-assurance documentation rules
- cyber risk acceptance and maintenance-window governance
- NIST-aligned control planning
- KB-derived SecOps procedures and runbooks

The honest status is not "everything is finished." The defensible status is stronger: the control plane exists, the operating model is written, the evidence boundaries are explicit, the runbook corpus has been migrated into reviewable GitHub form, and the remaining weak areas are now visible as owner, approval, test, and maintenance-window decisions.

The next executive decision is not whether security should keep documenting. That work is already underway. The decision is whether the business will authorize the windows and tool account required to operationalize, test, and maintain the foundation.

## Decision Page

The security team needs two CIO-backed decisions now.

| Decision | Requested approval | Why it is needed now | Cost of inaction |
| --- | --- | --- | --- |
| Security maintenance windows | Authorize a recurring standard security maintenance window model, an emergency security maintenance path, and BCDR validation windows | Patching, identity changes, telemetry validation, backup/restore tests, connector validation, and high-risk runbook execution need approved time and rollback discipline | Deferred security work becomes unmanaged accepted risk, restore claims remain untested, and incident remediation may stall during business pressure |
| Managed OpenAI account for SecOps | Back a managed OpenAI Business/Enterprise or otherwise approved organization workspace for SecOps, with admin ownership, SSO/MFA where available, usage policy, and approved billing | SecOps needs governed AI support for runbook conversion, evidence summarization, analyst drafting, procedure QA, and automation design without personal-account sprawl | Analysts either lose speed or use ungoverned workarounds; security knowledge remains slower to convert into controlled runbooks |

Requested decision date: Friday, May 22, 2026, so the first maintenance-window candidates and SecOps OpenAI workspace controls can be scheduled next week.

If either decision is deferred, the deferral should be recorded as risk acceptance with a named risk owner, reason, expiration date, compensating controls, and next review date.

## Current State

### Governance and control plane

The [Security Governance Charter](security-governance-charter.md) defines GitHub as the governed control plane for policy, sanitized evidence summaries, NIST mapping, BCDR and tabletop artifacts, incident after-action summaries, risk and exception references, maintenance-window governance records, and documentation change history.

The charter also names the leadership decisions that cannot be delegated into ambiguity:

- the CIO or delegated executive/business owner accepts critical or high cyber or BCDR risk
- the CIO, security owner, and IT owner approve the incident severity model
- standard security maintenance windows require security, IT, and affected service-owner approval
- emergency security maintenance requires incident commander or security owner plus affected business-owner approval

### Incident response and IRP

The [Incident Management Policy](incident-management-policy.md) establishes a repeatable, evidence-backed, severity-driven model for declaring, managing, communicating, resolving, and learning from security and reliability incidents.

The [Incident Response Protocols and Severity Model](incident-response-protocols-and-severity-model.md) defines:

- SEV-0 through SEV-5 severity levels
- incident commander, security lead, IT operations lead, application lead, data lead, communications, legal/privacy, scribe, and executive sponsor roles
- escalation factors for identity, data, ransomware, cloud, SaaS, vendor, backup, restore, and recovery uncertainty
- incident-type decision tables
- decision log fields
- closure criteria

This is the IRP operating base. The next hardening step is CIO/control-owner approval and a tabletop that exercises the SEV model under pressure.

### BCDR and recovery

The [BCDR Tabletop and Software Review Program](bcdr-tabletop-and-software-review-program.md) defines the recovery-readiness model:

- critical software and service inventory
- owners, dependencies, data classes, authentication, logging, backup/export/recovery mechanisms
- RTO, RPO, manual workaround, vendor path, and communication tree
- tabletop scenarios for identity compromise, ransomware, cloud control-plane compromise, critical SaaS outage, third-party integration compromise, and public portal attack

The key weakness is explicit: policy-level recovery requirements still need system-level owner validation, RTO/RPO confirmation, backup evidence, restore evidence, communication paths, vendor paths, and maintenance-window candidates.

The [Backup, Restore, and Recovery Validation Standard](backup-restore-recovery-validation-standard.md) turns BCDR expectations into testable recovery evidence. That standard needs approved windows to become tested evidence rather than policy language.

### Evidence handling

The [Security Evidence Handling Standard](security-evidence-handling-standard.md) prevents the security program from creating new risk while proving work. GitHub may hold sanitized policy, decisions, mappings, action items, aggregate counts, evidence IDs, and after-action summaries. It must not hold raw mailbox content, raw endpoint exports, regulated data, secrets, privileged screenshots, or sensitive portal dumps.

This matters for the CIO decision because it lets us use GitHub and OpenAI in a governed way without turning either into an uncontrolled evidence vault.

### Maintenance-window governance

The [Security Maintenance Window Governance](security-maintenance-window-governance.md) defines the window types needed to safely execute the security program:

- standard security window
- application-specific window
- BCDR validation window
- emergency security window
- tabletop preparation window

It also states the core risk rule: denied, deferred, shortened, or blocked maintenance windows must be recorded with decision owner, reason, affected systems and services, affected control areas, risk of delay, compensating controls, expiration date, and next review date. Unowned deferrals are not acceptable.

### SecOps runbook corpus

The `secops-runbooks` repo is the operational procedure surface for the Confluence KB migration.

Current migration state in the active runbook hardening branch:

- Confluence source space: the Organization's IT Team KB (`PG`)
- Export date: 2026-05-20
- Canonical current pages: 1915
- Generated runbook/reference pages: 81
- Fully source-converted in-review runbooks: 8
- Approval-gated hardened pages: 14
- Source-informed launch-point pages: 65
- Generic conversion stubs remaining: 0

Active PR: `secops-runbooks` pull request #3 (internal)
Status observed: open draft PR, clean merge state, `validate-docs` check passed.
Scope: hardens critical/high approval-gated runbooks with stop conditions, evidence requirements, rollback/recovery notes, automation-readiness boundaries, and reviewer checklists.

High-impact hardened runbooks include Conditional Access review/block workflows, remote wipe to Autopilot, Exchange message purge, compliance log export, computer decommissioning, Intune/Autopilot enrollment, Intune compliance reporting, risky user triage, suspicious email investigation, USB DLP alert handling, WDA Autopilot, and Windows 365 Cloud PC resize.

All pages remain `in-review` until SecOps and domain owners approve them. That is correct governance, not a blocker. The runbooks are now usable as review launch points and procedure hardening targets.

## Evidence Register

| Domain | Evidence artifact | What it proves | Current status | Weak area to fortify |
| --- | --- | --- | --- | --- |
| Governance | [Security Governance Charter](security-governance-charter.md) | Security work has a versioned control plane, leadership decision rights, and review cadence | Draft L3 operating artifact | Assign governance members, CODEOWNERS, and approval owners |
| Documentation quality | [High-Assurance Documentation Standard](high-assurance-documentation-standard.md) | Material security docs must separate evidence, inference, risk, recommendation, and decision requests | Draft L3 standard | Approve as packet quality gate and enforce through PR review |
| Evidence handling | [Security Evidence Handling Standard](security-evidence-handling-standard.md) | Raw sensitive evidence is excluded from GitHub and chat; sanitized references are allowed | Draft L3 standard | Name restricted evidence systems and retention owners |
| Incident response | [Incident Management Policy](incident-management-policy.md) | Incident declaration, command, evidence, communications, maintenance, closure, and after-action requirements exist | Draft L3 policy | Approve severity authority and incident commander model |
| IR protocols | [Incident Response Protocols and Severity Model](incident-response-protocols-and-severity-model.md) | SEV model, incident roles, incident types, decision log, closure criteria, and communications thresholds exist | Draft L3 protocol | Tabletop SEV-1 identity and cloud-control-plane scenarios |
| BCDR | [BCDR Tabletop and Software Review Program](bcdr-tabletop-and-software-review-program.md) | BCDR method, service mapping, tabletop scenarios, response-game loop, and 30-day execution plan exist | Draft L3 program | Validate critical services, RTO/RPO, backups, restore tests, and vendor paths |
| Recovery validation | [Backup, Restore, and Recovery Validation Standard](backup-restore-recovery-validation-standard.md) | Recovery evidence must be testable and date/owner/result based | Draft L3 standard | Schedule restore/export/failover validation windows |
| Risk acceptance | [Cyber Risk Register and Risk Acceptance Standard](cyber-risk-register-and-acceptance-standard.md) | Denied maintenance windows, unresolved gaps, and deferred remediation must be owned and time-bound | Draft L3 standard | Open initial risk entries for blocked windows and missing restore evidence |
| Maintenance | [Security Maintenance Window Governance](security-maintenance-window-governance.md) | Window types, request fields, execution rules, and deferral handling are defined | Draft L3 governance artifact | CIO/IT/service-owner approval of recurring and emergency window model |
| SecOps procedures | `secops-runbooks` pull request #3 (internal) | KB material is being converted into GitHub-reviewed, approval-gated runbooks | Draft PR with docs validation passing | Domain-owner review, approval, and eventual automation template extraction |

## Managed OpenAI Account Ask

The ask is not for uncontrolled AI use. The ask is for a managed, accountable SecOps OpenAI workspace with the Organization's controls.

Minimum control requirements:

- organization-owned billing and administration
- named SecOps users only
- SSO/MFA and domain controls where available
- admin ownership by CIO delegate and security owner
- written permitted-use and prohibited-use policy
- no secrets, credentials, raw mailbox bodies, regulated records, endpoint exports, or privileged screenshots in prompts
- sanitized evidence IDs, case summaries, procedure drafts, and non-sensitive runbook text only
- analyst review before AI-assisted content becomes a runbook, ticket update, report, or procedure
- periodic usage review and offboarding process

Official OpenAI source check, 2026-05-21:

- OpenAI business data/privacy documentation describes business data privacy and default non-training commitments for business/API offerings: <https://openai.com/index/business-data>
- OpenAI platform data controls describe API data usage and retention controls: <https://platform.openai.com/docs/guides/your-data>
- OpenAI ChatGPT Enterprise documentation describes enterprise security/privacy and admin controls such as domain verification, SSO, SCIM, and usage insights: <https://help.openai.com/en/articles/8265053-what-is-chatgpt-enterprise>

Security position: a managed OpenAI account reduces risk compared with ad hoc personal-account use because it gives the business a controlled account boundary, usage expectations, administrative ownership, and a clear data-handling policy.

## Open Weak Areas And Fortification Backlog

These are not reasons to pause. They are the next work queue.

| Weak area | Risk if not fortified | Fortification action | Owner needed |
| --- | --- | --- | --- |
| Draft artifacts not formally approved | Policy, IRP, BCDR, and maintenance rules may be treated as optional | Approve the L3 artifacts or mark required edits with owner and deadline | CIO, security, IT, legal/privacy |
| Maintenance windows not formally granted | Critical remediation, telemetry, and recovery validation remain ad hoc | Approve recurring standard, emergency, and BCDR validation windows | CIO, security, IT, service owners |
| Critical service ownership incomplete | BCDR and incident decisions stall during pressure | Populate and validate service owner, technical owner, RTO/RPO, and dependency fields | BCDR owner, IT, app owners |
| Restore/failover evidence incomplete | Recovery claims remain assumptions | Run restore/export/failover checks and record evidence IDs | IT, BCDR owner, app owners |
| Runbooks remain in-review | Procedures are useful launch points but not approved operating doctrine | Assign domain-owner reviews and promote approved runbooks through PR | SecOps, identity, endpoint, email, DLP owners |
| Restricted evidence system not named in every path | Evidence may drift into chat, email, or unmanaged local storage | Name approved evidence repositories and retention owners | Security, legal/privacy, compliance |
| SecOps OpenAI account not approved | Team loses speed or uses unmanaged workarounds | Approve managed workspace, policy, seats, and admin ownership | CIO, security owner |
| Tabletop not yet exercised | IRP/BCDR documents remain untested under pressure | Schedule first SEV-1 identity/cloud or BCDR consequence tabletop | CIO, security, BCDR owner |
| Automation boundaries not extracted into templates | Human-readable runbooks do not yet become repeatable automation contracts | Convert approved runbooks into case templates, checklists, and controlled action proposals | SecOps, Threat Hound/product owners |

## CIO Approval Language

Recommended approval language:

> I approve the security office to proceed with governed maintenance-window scheduling and SecOps OpenAI workspace enablement under the evidence-handling, maintenance-window, and high-assurance documentation rules in this packet. Standard windows, emergency windows, and BCDR validation windows must use named owners, change plans, rollback criteria, evidence capture, and post-window reporting. SecOps OpenAI use must remain managed, auditable, and restricted to sanitized content unless separately approved by legal/privacy and security.

If the CIO is not ready to approve, request a written deferral:

> I defer approval of [maintenance windows / managed SecOps OpenAI account] until [date]. The accountable risk owner for the deferral is [name/role]. The compensating controls are [controls]. The next review date is [date].

## Immediate Next Steps

1. CIO approves or defers the maintenance-window model.
2. CIO approves or defers the managed OpenAI account for SecOps.
3. Security and IT name the first three maintenance-window candidates:
   - one identity/security control change
   - one telemetry or evidence-validation change
   - one BCDR restore/export validation window
4. SecOps and domain owners review the 14 hardened approval-gated runbooks in `secops-runbooks` PR #3.
5. Security schedules the first SEV-1 identity/cloud-control-plane tabletop using the incident protocol and BCDR program.
6. Open risk entries for any denied windows, missing restore evidence, or blocked tooling.

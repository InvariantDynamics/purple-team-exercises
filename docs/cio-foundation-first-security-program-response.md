# Foundation-First Security Program Response

This document turns the CIO's sequencing guidance into a governed execution plan. The posture is straightforward: no uncontrolled activity, no premature live exercise, and no workstream without ownership, evidence, and review. The security office will first stabilize ownership, documentation, IRP clarity, NIST alignment, BCP/DR evidence, tool review, operational rhythm, and maintenance-window governance.

This is not a retreat from security validation. It is the control plane required to do validation responsibly.

## Executive Position

The Organization should treat the CIO feedback as a program charter:

- foundation before live pressure testing
- named ownership before broad activity
- evidence before claims
- documented incident protocols before ad hoc response
- BCDR and recovery evidence before recovery assumptions
- governed maintenance windows before unmanaged operational drift
- versioned leadership-visible documentation before scattered files and private notes

The result should be a security office that can prove what it knows, what it owns, what remains open, who must decide, and what risk the business is accepting when work is delayed.

The 2026-05-20 Azure Advisor exports provide immediate evidence for this posture: the combined export contains 906 recommendations, including 555 security recommendations, 293 reliability recommendations, and 311 high-impact rows. See [Azure Advisor Evidence Summary - 2026-05-20](azure-advisor-evidence-2026-05-20.md).

Additional source documents reinforce the same direction: the existing BCDR policy creates authority for continuity, recovery, RTO/RPO, backups, incident response, third-party dependency planning, testing, and updates; the Azure risk assessment frames IaC, version control, public exposure, logging, ownership, and IRP execution as structural risk areas; and the Azure transformation plan defines the target state around OpenTofu/Terraform, GitHub Enterprise, Zero Trust, observability, SRE practices, and governed change windows. See [Source Evidence Register - 2026-05-20](source-evidence-register-2026-05-20.md).

The current documentation gap is tracked in the [Security Documentation Gap Assessment](security-documentation-gap-assessment.md), and the first control backlog is tracked in the [NIST Control Implementation Register](nist-control-implementation-register.md).

## Sequencing Commitments

| CIO concern | Security office response | Primary artifact |
| --- | --- | --- |
| Team structure needs stabilization | Establish named executive sponsor, security owner, incident commander bench, white-cell lead, IT owner, application owners, data owners, communications owner, legal/privacy contacts, and delegates | Stakeholder roster and IRP role model |
| Core documentation needs work | Store policy, planning, IRP, tabletop, BCDR, NIST, tool review, and after-action documents in GitHub with review history | GitHub-governed docs set |
| IRP needs clarity | Standardize incident roles, severity, declaration thresholds, communications, evidence handling, containment, recovery, and after-action process | Incident Response Protocols and Severity Model |
| NIST assessment needs completion | Build a CSF 2.0 Current Profile, Target Profile, gap register, control evidence map, and remediation backlog | NIST CSF 2.0 Assessment and Alignment |
| BCP/DR documentation needs completion | Map critical business services, owners, dependencies, RTO/RPO, backup evidence, restore evidence, degraded-mode paths, and communication trees | BCDR Tabletop and Software Review Program |
| Tool review needs structure | Review tools by business owner, data class, admin model, logging, backup/export, vendor path, security posture, and recovery role | Security Tool Review Register |
| Operational items are open | Convert open items into versioned action proposals with owner, due date, evidence, risk, and validation step | GitHub issues, PRs, and Threat Hound cases |
| Activity could outrun foundation | Gate all live exercises behind ROE, approval, maintenance window, safety controls, and after-action accountability | Rules of Engagement and Exercise Intake |

## GitHub As The Security Documentation Control Plane

The best place to land this foundation is GitHub, provided the repository is governed correctly.

GitHub gives the Organization:

- version history for every material policy and plan change
- branch protection and pull-request review for leadership-visible approvals
- CODEOWNERS for required review by security, IT, application, legal/privacy, and executive stakeholders
- issues and projects for open item ownership, due dates, evidence links, and remediation tracking
- diffable changes so leadership can see exactly what changed
- auditability for who proposed, reviewed, approved, and merged a change
- separation between public planning language, restricted evidence references, and live operational evidence
- a durable record that does not disappear into inboxes, chats, or local files

GitHub is not the evidence vault. Raw sensitive evidence, mailbox content, endpoint exports, regulated data, secrets, and privileged screenshots stay in approved restricted systems. GitHub stores sanitized references, policy, decisions, action items, and evidence boundaries.

## Maintenance Windows Are A Control Requirement

Maintenance windows are not optional convenience slots. They are how the enterprise safely performs security work without hiding risk inside normal business hours.

Security maintenance windows should be used for:

- patching and configuration hardening
- logging and telemetry onboarding
- backup/export and restore validation
- identity and access control changes
- detection tuning and alert routing tests
- tool review and connector validation
- BCDR evidence collection
- tabletop or response-game preparation

If a maintenance window is denied, delayed, or narrowed, the decision should be recorded as risk acceptance with business owner, reason, affected controls, operational consequence, expiration date, and compensating controls.

## Foundation Gates

| Gate | Required outcome | Exit criteria |
| --- | --- | --- |
| Gate 0: Authority | Leadership confirms scope, owner model, and GitHub documentation governance | Sponsor, security owner, IT owner, application/data owners, and approval path are named |
| Gate 1: Inventory | Critical services and systems are identified | Initial system register has owner, criticality, data class, dependencies, vendor, RTO/RPO, and recovery notes |
| Gate 2: NIST Profile | CSF 2.0 Current and Target Profiles are established | Every CSF 2.0 category has score, evidence state, owner, gap, and remediation path |
| Gate 3: IRP | Standard incident protocols and severity model are approved | SEV model, commander role, communications thresholds, and incident-type playbooks are published |
| Gate 4: BCDR | Recovery assumptions are evidence-backed | Critical services have backup/export evidence, restore/failover evidence, degraded-mode plan, and communication tree |
| Gate 5: Maintenance Rhythm | Security maintenance work has a governed operating cadence | Recurring windows, emergency windows, approvals, rollback expectations, and risk-acceptance handling are documented |
| Gate 6: Tabletop | Leaders can be placed under controlled pressure | ROE, safety controls, participant roster, scenario package, inject ledger, decision ledger, and after-action model are ready |

No live purple-team activity should occur before the appropriate gates are satisfied. Planning, documentation, tool review, evidence collection, and synthetic tabletop preparation should proceed immediately.

## Leadership Decision Model

The security office should make consequences visible:

| Decision | Cost of action | Cost of inaction |
| --- | --- | --- |
| Approve maintenance window | Short-term business disruption, change risk, communications burden | Unpatched systems, stale telemetry, untested restore paths, hidden accumulation of operational risk |
| Delay maintenance window | Fewer immediate interruptions | Risk remains open and must be accepted by an accountable business owner |
| Approve NIST evidence collection | Requires time from IT, application, data, and business owners | Assessment remains opinion-based and cannot support leadership decisions |
| Approve BCDR tabletop planning | Requires calendars, prep, and leadership attention | Recovery decisions are made first during a real incident |
| Approve live validation later | Requires ROE, safety, deconfliction, and maintenance window | Controls remain assumed rather than exercised |

## Recommended Ask To The CIO

Ask for these decisions:

1. Approve GitHub as the governed system of record for security planning, policy, IRP, BCDR, NIST alignment, tabletop design, and action tracking.
2. Confirm the first set of executive, IT, application, data, legal/privacy, communications, and business owners.
3. Approve the NIST CSF 2.0 assessment model and current/target profile process.
4. Approve the incident response severity model and incident command role structure for review.
5. Approve recurring security maintenance windows as controlled change windows.
6. Approve BCDR/tabletop planning now, with live exercises gated behind ROE, evidence, and leadership authorization.

## Draft Reply

Hi,

I agree with the sequencing concern. We should not run ahead of the foundation. I am going to use that guidance to tighten the foundation first: team ownership, core documentation, IRP clarity, NIST CSF 2.0 assessment, BCP/DR evidence, tool review, maintenance-window governance, and operational rhythm.

The security team will keep live validation and purple-team activity gated behind documented scope, ROE, safety controls, and approval. In parallel, we should move the foundation into GitHub so leadership has a versioned, transparent, reviewable source of truth for what is approved, what is open, who owns it, and what evidence supports each claim.

I do want to be explicit that maintenance windows are part of that foundation. They are how we patch, validate telemetry, test backups/restores, tune detections, and reduce risk in a controlled way. If a window is denied or deferred, we should record the accepted risk, owner, expiration, and compensating controls.

I will come back with a structured foundation-first package: NIST assessment model, incident severity and response protocols, BCDR planning model, tabletop readiness gates, tool review structure, and the operating cadence needed to close the current gaps before broader exercises.

# Consequence-Based BCDR Tabletop Program

This document defines the Organization's BCDR tabletop model for leadership and operational decision-making under pressure. It is inspired by high-consequence red-team decision games: leaders receive incomplete facts, face constrained options, and must choose between action and inaction while consequences accumulate.

Do not describe this program as a live attack, live red-team exercise, or punitive test. It is a controlled, authorized, evidence-backed leadership and operations exercise.

## Program Objective

The tabletop must answer these questions:

- Who is in command?
- Who has authority to accept business risk?
- Which systems and business services matter most?
- What are the real RTO/RPO expectations?
- Which recovery paths are proven versus assumed?
- Which communications happen first, by whom, and with what approvals?
- What happens when every option has a cost?
- Which gaps must be fixed before a real incident?

## Participant Operating Intent

Every participant should feel that the exercise gives them a stronger operating seat.

The tabletop must:

- give each participant a defined role and authority lane
- show which decision instrument applies to their seat
- make compliance, legal/privacy, business, and executive riders active decision partners
- create confidence through clear boundaries, not through easy scenarios
- let people practice hard choices with disciplined support around them
- leave participants with a visible improvement in how they understand risk, response, recovery, and ownership

No one should leave unclear about what they owned, what they decided, what evidence mattered, or what the next action is.

## Exercise Cells

| Cell | Role |
| --- | --- |
| Executive cell | Makes business tradeoff, risk acceptance, public posture, customer impact, and resource decisions |
| White cell | Controls scenario, injects, safety, clock, rules, and stop conditions |
| Security cell | Analyzes cyber facts, containment options, evidence boundaries, and incident severity |
| IT operations cell | Handles identity, endpoint, network, telephony, cloud, backup, and service restoration choices |
| Application/data cell | Handles application dependencies, data integrity, reporting, integration, and vendor paths |
| Communications/legal/privacy cell | Handles internal communications, customer/vendor/regulator decisions, legal hold, and privacy review |
| Observer/scribe cell | Captures timeline, decisions, consequences, evidence gaps, and after-action items |

Use the [BCDR Planning and Response-Game Stakeholder Roster](bcdr-planning-stakeholder-roster.md) as the initial participant pool.

## Seat Cards

Each exercise participant must have a seat card.

| Field | Requirement |
| --- | --- |
| Seat | Role occupied in the exercise |
| Mission | What this person is here to protect, decide, or advise |
| Authority | What this seat may decide without further escalation |
| Recommendation lane | What this seat is expected to recommend |
| Decision instruments | Severity model, decision ledger, risk register, RTO/RPO, control map, evidence class, communications plan |
| Escalation trigger | Condition that forces escalation to incident commander, executive owner, legal/privacy, or white cell |
| Expected output | Decision, recommendation, evidence note, after-action item, or risk acceptance |

## Pressure Mechanics

The exercise creates pressure without creating real-world harm.

| Mechanic | Purpose | Example |
| --- | --- | --- |
| Decision clock | Forces leaders to make timely choices with imperfect information | "You have 10 minutes to decide whether to isolate the affected integration." |
| Resource constraint | Forces prioritization | "Only one engineering team can work the next hour: identity, Salesforce, or telephony." |
| Conflicting stakeholder needs | Tests governance | "Sales needs CRM restored; security wants containment; legal wants evidence preserved." |
| Delayed evidence | Tests uncertainty management | "Backup status will not be known for 30 minutes." |
| Action cost | Makes aggressive decisions visible | "Disabling SSO stops compromise path but locks out field operations." |
| Inaction cost | Makes delay visible | "Waiting preserves business continuity but increases possible data exposure." |
| Escalating injects | Tests decision fatigue and operating rhythm | "Vendor status changes, user reports increase, executive asks for customer statement." |
| Public-pressure inject | Tests communications discipline | "A customer, reporter, or partner asks whether the Organization is affected." |

## Decision Ledger

Every material decision must be captured.

| Field | Description |
| --- | --- |
| Scenario time | Exercise clock time |
| Real time | Actual timestamp |
| Decision owner | Role or person accountable |
| Decision | What was chosen |
| Alternative | What was not chosen |
| Cost of action | Business, technical, legal, privacy, customer, or operational cost |
| Cost of inaction | Risk caused by delay or no action |
| Evidence available | Facts known at the time |
| Evidence missing | Unknowns that mattered |
| Consequence applied | Scenario result of the choice |
| After-action item | Gap, owner, due date, and validation step |

## Consequence Model

| Decision area | Possible action cost | Possible inaction cost |
| --- | --- | --- |
| Disable account or session | User/business disruption, executive friction, false-positive risk | Continued unauthorized access, lateral movement, mailbox misuse |
| Isolate endpoint or segment | Operational outage, support load, possible lost productivity | Malware spread, data loss, larger recovery scope |
| Shut down integration | Broken business workflow, missed deadline, manual workaround burden | Data corruption, token abuse, downstream compromise |
| Restore from backup | Data rollback, reconciliation effort, downtime | Extended outage, corrupted state, missed RTO |
| Notify customers | Reputation impact, legal review burden, incomplete facts risk | Loss of trust, contractual exposure, delayed obligations |
| Engage vendor | Cost, time, dependency on third party | Missed SLA path, unsupported recovery, poor evidence |
| Use emergency maintenance window | Disruption and change risk | Known vulnerability or outage remains unresolved |
| Delay maintenance | Short-term business continuity | Accumulating security and reliability debt |

## Tabletop Phases

| Phase | Goal | Example decisions |
| --- | --- | --- |
| Phase 0: Readiness check | Confirm roles, scope, evidence rules, stop conditions, and scenario assumptions | Who can declare incident? Who can approve downtime? Who owns communications? |
| Phase 1: Ambiguous signal | Test triage, severity, evidence quality, and escalation | Is this an incident? What severity? Who joins the bridge? |
| Phase 2: Business impact | Test operational tradeoffs and critical service priorities | Which service is restored first? Who accepts manual workaround? |
| Phase 3: Escalation | Test executive pressure, legal/privacy, vendor, customer, and media decisions | Do we notify? Do we invoke vendor SLA? Do we stop a business process? |
| Phase 4: Recovery | Test RTO/RPO, restore validation, data reconciliation, and residual risk | Are we recovered? What remains unsafe? Who accepts residual risk? |
| Phase 5: After action | Convert lessons into owned remediation | What failed? Who owns it? How will we validate closure? |

## Scoring Dimensions

This is not a pass/fail theater exercise. Score the organization's readiness in a way that converts directly into work.

| Dimension | Good outcome |
| --- | --- |
| Command | Incident commander is named, active, and effective |
| Severity | Severity is declared using the standard model |
| Ownership | Business, technical, security, communications, and legal/privacy owners are clear |
| Evidence | Decisions are based on recorded facts and known unknowns |
| Containment | Containment choices are authorized, proportionate, and logged |
| Recovery | RTO/RPO and restore assumptions are tested |
| Communications | Updates are accurate, timely, approved, and audience-specific |
| Risk acceptance | Delays, outages, and residual risks are accepted by the right owner |
| Decision quality | Leaders weigh cost of action and inaction explicitly |
| Follow-through | Findings become tracked actions with validation steps |

## Scenario Packages

Each package must include:

- title and business objective
- scope and out-of-scope boundaries
- participants and required decision authorities
- starting facts
- technical injects
- business injects
- communications injects
- evidence artifacts or synthetic references
- expected decisions
- consequence table
- stop conditions
- after-action template

Initial scenario priorities:

1. Identity compromise with mailbox and privileged-access uncertainty.
2. Ransomware affecting endpoints, file shares, backups, and business deadlines.
3. Critical SaaS outage affecting Salesforce, Epic/Benefit Point, RingCentral, or reporting.
4. Third-party integration compromise involving API tokens, MuleSoft, or data export.
5. Cloud control-plane or DNS/WAF change with customer-facing impact.
6. Backup/restore failure discovered during an active operational disruption.

## Safety Rules

- Use synthetic or sanitized evidence unless live read-only evidence is explicitly approved.
- Do not use malware, credential collection, destructive tooling, real exfiltration, or unapproved live testing.
- Stop if a real incident is discovered and transfer to the incident commander.
- Stop if the exercise causes business disruption beyond the approved tolerance.
- Keep sensitive evidence out of GitHub; store only references and decisions.
- Do not shame individuals. The target is the system: ownership, decisions, evidence, and recovery.

## Exit Criteria

The tabletop is successful when:

- leaders make documented decisions under realistic pressure
- action and inaction consequences are recorded
- critical ownership gaps are identified
- untested recovery assumptions are exposed
- IRP and BCDR documents receive concrete updates
- NIST gaps are mapped to categories and control families
- remediation has owners, due dates, and validation steps

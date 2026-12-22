# Security Office Operating Doctrine

This doctrine defines how the Organization's security office should operate while the organization closes foundational gaps in governance, documentation, NIST alignment, BCDR, incident response, tool review, and security maintenance.

The operating model is disciplined, evidence-backed, and leadership-visible. Security work should not create unmanaged activity. It should create controlled execution, accountable decisions, and a documented chain from posture evidence to risk treatment.

## Command Intent

Build a security office that can:

- see the environment clearly
- name the risk precisely
- assign ownership without ambiguity
- distribute leadership through clear intent, authority lanes, and decision instruments
- move changes through governed maintenance windows
- respond to incidents using a standardized severity model
- recover critical services using tested BCDR evidence
- map controls to NIST and compliance expectations
- brief leadership with decision-grade facts
- preserve auditability without exposing sensitive evidence

## Governing Principle

If leadership asks to tighten the basics first, the answer is a stronger operating system:

- documented control ownership
- versioned policy and standards
- NIST-aligned control register
- BCDR and recovery evidence
- incident response protocols
- risk acceptance discipline
- Threat Hound posture snapshots
- maintenance-window governance
- consequence-based tabletop exercises
- leadership reporting with open decisions

This is not extra activity. This is the foundation.

## Distributed Leadership Doctrine

The security office should operate through distributed leadership: clear intent at the top, decision authority pushed to the right seat, and tight feedback loops back to command.

Every participant brought into an incident, tabletop, BCDR session, or control review must understand:

- the mission of their seat
- what they can decide
- what they can recommend
- what they must escalate
- which tools, matrices, standards, or registers they are expected to use
- what evidence they must preserve
- how their decision changes the operating picture

Compliance, legal/privacy, business, IT, and executive participants are not decorative observers. When they ride with the security team, they receive a real seat with a real purpose.

## Participant Experience Doctrine

People should feel more capable after working with the security office.

| Participant | Desired experience |
| --- | --- |
| Security team member | "I know my craft, my tools, my boundaries, and my authority." |
| Compliance partner | "I can map decisions to controls and evidence while the operation is moving." |
| Legal/privacy partner | "I can protect privilege, notification decisions, and sensitive evidence without freezing the team." |
| IT or application owner | "I know which service decision is mine and what evidence proves recovery." |
| Executive | "I can see the tradeoff, choose deliberately, and understand the consequence." |
| Service desk participant | "I know how to identify, verify, escalate, and communicate without improvising." |

The tone should be disciplined and calm. The team should be well drilled in tools, playbooks, decision matrices, evidence handling, communications, and recovery paths, with enough composure that pressure does not turn into noise.

## Operating Rules

| Rule | Standard |
| --- | --- |
| Evidence before assertion | Claims must cite source-derived, tool-observed, tested, or explicitly missing evidence |
| Owner before motion | Work must have an accountable owner or a visible `TBD` gap |
| Risk before delay | Deferred security work must become accepted risk, not invisible backlog |
| Version before policy | Policy, standards, controls, and decisions live in governed version control |
| Compartment before convenience | Raw sensitive evidence stays out of GitHub and remains in approved systems |
| Scenario before confidence | BCDR and incident readiness must be exercised, not only described |
| Consequence before comfort | Tabletop decisions must expose tradeoffs, costs, and risk ownership |
| Closure before applause | Work is not closed until evidence, owner, validation, and residual risk are recorded |
| Seat before session | Every participant has a role, authority lane, instrument, escalation path, and expected output |

## GitHub As The Control Plane

GitHub should be the sanitized documentation and governance control plane for the security office.

GitHub is appropriate for:

- policy and standard drafts
- approved policy text
- NIST mappings and control registers
- sanitized evidence summaries
- risk and exception references
- BCDR/tabletop planning
- incident after-action summaries
- maintenance-window records
- decision logs
- review history

GitHub is not appropriate for:

- raw sensitive evidence
- secrets or credentials
- regulated records
- mailbox bodies
- endpoint exports
- sensitive portal screenshots
- raw cloud exports containing sensitive identifiers
- private employee or customer contact data

The control-plane value is traceability. Leadership should be able to see what changed, who reviewed it, what evidence supported it, what risk remains, and what decision is needed next.

## Operating Cadence

| Cadence | Meeting or workflow | Purpose | Required output |
| --- | --- | --- | --- |
| Weekly | Foundation backlog review | Move open documentation, NIST, IRP, BCDR, tool, and maintenance items | Updated backlog, blockers, decision requests |
| Weekly | Security maintenance review | Approve, defer, or risk-accept security maintenance | Approved windows or documented risk acceptance |
| Biweekly | Control owner review | Review control status, evidence, exceptions, and remediation | Updated NIST/control register |
| Monthly | Leadership posture review | Present top risks, denied windows, control progress, incident posture, BCDR readiness | Executive decision log |
| Quarterly | Consequence-based tabletop | Exercise leadership and operational decision-making under pressure | After-action report and corrective-action register |
| After incident | Incident review | Confirm root cause, decisions, evidence, communications, and corrective actions | After-action report |
| After major change | Recovery validation | Verify rollback, restore, and monitoring assumptions | Recovery evidence record |

## Decision Doctrine

Security decisions must be documented with consequence.

| Decision type | Required treatment |
| --- | --- |
| Approve maintenance | Define scope, owner, timing, rollback, validation, communications |
| Defer maintenance | Record risk, business reason, expiration date, and accountable approver |
| Accept risk | Record risk statement, impacted assets, compensating controls, expiration, owner |
| Declare incident | Record severity, incident commander, decision cadence, evidence handling, communications |
| Execute recovery | Record service priority, RTO/RPO target, restore authority, validation evidence |
| Close incident or exercise | Record residual risk, corrective actions, owners, due dates, and evidence needed |

## Maintenance Window Doctrine

Security maintenance windows are not optional hygiene. They are the mechanism that converts identified risk into controlled remediation.

When a window is denied or delayed, the security office records:

- the affected vulnerability, control gap, or reliability risk
- systems and business services affected
- consequence of delay
- compensating controls
- new target date
- accountable risk owner
- leadership visibility

The right operating model is not unlimited change. It is disciplined change with explicit risk ownership.

## Incident And Reliability Doctrine

Incident response and reliability incidents must share a standardized severity model.

Minimum requirements:

- one severity scale for security and reliability incidents
- clear SEV-0 through SEV-4 thresholds
- incident commander role
- business owner role
- communications owner role
- legal/privacy escalation trigger
- evidence owner role
- decision cadence by severity
- after-action and corrective-action process

Security incidents, cloud outages, identity failures, ransomware scenarios, vendor outages, integration failures, data exposure, and backup/recovery failures all require the same operating discipline.

## BCDR And Tabletop Doctrine

BCDR documentation is incomplete until it answers four questions:

- What services matter most?
- Who owns them?
- How fast must they recover?
- What evidence proves they can recover?

Tabletops must force leadership decisions. A strong tabletop presents action and inaction costs:

- isolate a system and interrupt operations, or keep it online and risk spread
- restore from backup and lose recent data, or delay restoration for forensic preservation
- communicate early with uncertainty, or wait and risk trust loss
- disable integration paths and affect revenue workflows, or keep them open under suspicion
- invoke vendor escalation and incur cost, or absorb longer recovery time

The point is not drama. The point is decision readiness.

## Threat Hound Doctrine

Threat Hound should become the posture snapshot and evidence normalization layer.

Expected use:

- run fresh posture snapshots before major NIST/control reviews
- map findings to NIST controls, policies, standards, risks, and corrective actions
- export sanitized summaries into this repo
- keep raw cloud/SaaS/security-tool evidence in approved systems
- use gaps to update standards backward from observed posture
- use recurring snapshots to measure control improvement

Threat Hound output should feed the control register, risk register, tool review, maintenance-window backlog, incident readiness work, and BCDR evidence plan.

## Compliance Alignment Doctrine

Compliance must be treated as a source of requirements and audit evidence, not as an after-the-fact paperwork lane.

The security office should request:

- current policy inventory
- control framework mapping
- evidence requirements
- audit calendar
- exception process
- risk acceptance process
- records-retention requirements
- regulatory reporting triggers

Where compliance documentation is missing, stale, or incomplete, this repo becomes the structured intake and alignment surface until the official book is confirmed.

## Leadership Reporting Doctrine

Leadership reports must be short, direct, and decision-grade.

Each report should show:

- current top risks
- newly confirmed evidence
- open high/critical decisions
- maintenance windows approved, denied, or delayed
- accepted risks and expiration dates
- NIST/control progress
- BCDR readiness by critical service
- incident and after-action status
- blockers requiring executive action

No leadership report should bury a decision request in narrative.

## Definition Of Done

A security-office artifact or workstream is done only when:

- the owner is named
- the scope is clear
- the evidence class is recorded
- the decision path is visible
- the control or risk mapping is complete
- the sensitive-data boundary is respected
- validation is defined or completed
- residual risk is documented
- next review or expiration is recorded

## NIST Alignment

| NIST CSF 2.0 | Doctrine support |
| --- | --- |
| GV.OC | Operating context and mission alignment |
| GV.RM | Risk strategy, risk acceptance, and decision discipline |
| GV.RR | Security, IT, business, legal/privacy, and leadership roles |
| GV.PO | Policy and standard control plane |
| GV.OV | Oversight cadence and leadership reporting |
| ID.AM | Critical service, asset, and dependency visibility |
| ID.RA | Risk identification through evidence and Threat Hound snapshots |
| PR.PS | Maintenance, patching, hardening, and secure change |
| DE.CM | Monitoring and posture evidence |
| RS.MA | Incident management |
| RC.RP | Recovery planning and validation |

Selected SP 800-53 Rev. 5 families: PM, PL, RA, CA, CM, IR, CP, AU, SI, SR.

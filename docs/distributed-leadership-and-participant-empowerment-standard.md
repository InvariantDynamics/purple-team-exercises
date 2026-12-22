# Distributed Leadership and Participant Empowerment Standard

This standard defines how the Organization's security office creates disciplined, empowered participation during tabletop exercises, incident response, BCDR planning, control reviews, and real operational action.

The objective is simple: every person brought into the security operating system should leave more capable, more trusted, and more clear about their authority than when they entered.

## Operating Intent

Security work succeeds when people understand command intent, their decision space, the tools available to them, and the consequence of action or inaction.

The security office must build a pattern of behavior where:

- security team members act with confidence inside clear boundaries
- compliance, legal/privacy, business, and executive participants are treated as mission partners, not spectators
- table participants know which seat they occupy and what authority comes with it
- leaders make decisions with a decision matrix, not vibes
- technical contributors understand escalation and stop conditions
- every participant can ask sharp questions without being punished for exposing uncertainty
- after-action review improves the system without humiliating people

## Cultural Standard

The team posture is disciplined, calm, technically serious, and human.

| Standard | Meaning |
| --- | --- |
| High trust | People are given context, authority, and respect before pressure starts |
| High standards | Sloppy evidence, unclear ownership, and unbounded action are corrected quickly |
| Low ego | The system is the target; blame does not replace analysis |
| Calm under pressure | Decisions are made through severity, evidence, escalation, and risk ownership |
| Craft orientation | Tools, playbooks, and decision instruments are drilled until they become natural |
| Visible intent | Participants understand the why, not only the task |
| Controlled aggression | Urgency is applied through disciplined execution, not noise |

## Distributed Leadership Model

Distributed leadership means authority moves to the seat closest to the relevant decision while command intent remains clear.

| Element | Requirement |
| --- | --- |
| Intent | The exercise or incident starts with the outcome, constraints, risk appetite, and stop conditions |
| Seat | Each participant has a named role, decision lane, tools, and escalation path |
| Boundaries | Participants know what they may decide, recommend, execute, or escalate |
| Instrumentation | Decisions use severity models, risk matrices, service criticality, RTO/RPO, and evidence classes |
| Feedback | New facts update the decision picture quickly |
| Review | After-action review captures decisions, consequences, gaps, and improvements |

## Seat Design Standard

No participant should enter a tabletop, incident bridge, BCDR session, or control review without a clear seat.

Each seat must define:

- mission of the seat
- authority granted
- decisions owned
- recommendations expected
- tools or documents used
- information needed
- escalation trigger
- stop condition
- evidence captured
- handoff or closure criteria

## Seat Types

| Seat | Empowerment objective | Primary instruments |
| --- | --- | --- |
| Incident commander | Own tempo, severity, coordination, and closure | Severity model, incident lifecycle, decision log |
| Security operations | Turn signals into evidence-backed response options | Evidence classes, containment matrix, alert sources |
| Security engineering | Convert risk into controlled technical action | Change standard, maintenance model, hardening baseline |
| IT operations | Restore and stabilize services with clear risk tradeoffs | Critical service register, recovery standard, rollback plan |
| Service desk | Protect users and identities through repeatable intake and escalation | Identity drill, verification script, escalation runbook |
| Application owner | Explain business function, dependencies, degraded mode, and recovery limits | Service register, dependency map, RTO/RPO |
| Data owner | Advise on integrity, classification, reconciliation, and exposure risk | Data classification standard, recovery evidence |
| Compliance rider | Translate actions into control, audit, exception, and evidence implications | NIST register, compliance control book, evidence standard |
| Legal/privacy rider | Advise on privilege, notification, privacy, retention, and legal hold | Communications plan, evidence handling, escalation triggers |
| Communications owner | Keep messages accurate, approved, audience-specific, and timely | Communications plan, decision log |
| Executive decision owner | Accept business risk and choose between costly options | Decision matrix, risk register, consequence ledger |
| White cell controller | Protect realism, safety, clock, injects, and learning objectives | ROE, stop conditions, scenario packet |
| Scribe/observer | Preserve the timeline, decisions, evidence gaps, and after-action items | Decision ledger, after-action standard |

## Participant Experience Standard

Participants should feel the system working around them.

Before the session:

- they receive the purpose, seat, scope, constraints, and expected decisions
- they know what documents and tools will be used
- they understand what is simulated, what is real, and what is out of scope
- they know how to stop or escalate

During the session:

- they are asked for decisions or recommendations aligned to their seat
- they are shown the matrix or evidence behind the decision
- they see how their input changes the operating picture
- they receive clear prompts when time, evidence, or business pressure changes

After the session:

- they receive the decision log, after-action items, and owner mapping
- their contribution is reflected in system improvements
- they understand what changed because they participated

## Compliance, Legal, And Executive Riders

Specialist riders are embedded advisors with authority lanes.

| Rider | What they should feel | How the security team enables it |
| --- | --- | --- |
| Compliance | "I can map this operation to controls and evidence in real time." | Provide NIST mapping, evidence class, exception path, and audit implications |
| Legal/privacy | "I can protect privilege, notification decisions, and sensitive evidence without slowing the team blindly." | Provide exposure facts, decision points, communications triggers, and evidence boundaries |
| Executive | "I can see the tradeoff and make a better decision faster." | Provide action cost, inaction cost, service impact, severity, and risk-owner options |
| Business owner | "I understand how security decisions affect my operation and what I own." | Provide service criticality, workaround paths, RTO/RPO, and business-impact prompts |

Riders should not be parked in passive observer status unless the exercise explicitly names them as observers. If they are in the room, the team should give them a seat.

## Decision Instrument Standard

Every pressure exercise and major incident should use visible decision instruments.

| Instrument | Purpose |
| --- | --- |
| Severity model | Sets tempo, escalation, communications, and executive involvement |
| Decision ledger | Records choices, alternatives, costs, evidence, and consequences |
| Risk acceptance model | Names who owns risk when action is delayed or rejected |
| Critical service register | Shows what matters most and who owns it |
| RTO/RPO matrix | Shows recovery timing and data-loss tolerance |
| Evidence class model | Separates facts, assumptions, missing evidence, and tested claims |
| Communications plan | Controls who says what to whom and when |
| Stop-condition model | Preserves safety and authorization boundaries |

## Drill Standard

The team should drill until the mechanics become natural.

| Drill | Purpose | Minimum output |
| --- | --- | --- |
| Severity call drill | Practice declaring severity from incomplete facts | Severity, owner, next update time |
| Decision ledger drill | Practice recording action and inaction costs | Completed ledger row |
| Evidence boundary drill | Practice keeping raw sensitive data out of GitHub | Evidence class and storage decision |
| Maintenance-window drill | Practice approve, defer, or risk-accept workflow | Decision and risk owner |
| Executive decision drill | Practice briefing a costly decision in 3 minutes | Options, consequence, recommendation |
| Service desk identity drill | Practice intake, verification, escalation, and user messaging | Ticket path and escalation decision |
| Recovery claim drill | Practice proving a restore claim | RTO/RPO, evidence ID, residual risk |

## Facilitation Standard

Facilitators must create pressure without creating chaos.

Required behaviors:

- state the intent and learning objective
- place every participant in a seat
- use time pressure deliberately
- force tradeoffs through action and inaction costs
- protect safety and stop conditions
- invite the quiet expert into the right decision
- correct unclear ownership immediately
- separate uncertainty from failure
- keep the room moving toward a decision
- close with evidence, owners, and next actions

Avoid:

- gotcha exercises
- vague injects with no decision owner
- passive observers who should have authority
- long lectures during decision windows
- scoring people instead of system readiness
- letting executive decisions remain implied

## Documentation Pattern

Documents should reinforce distributed leadership by making authority visible.

Every incident, tabletop, BCDR, or control document should include:

- command intent
- participant seats
- decision rights
- decision instruments
- escalation paths
- evidence boundaries
- communications path
- stop conditions
- after-action ownership

## Example Seat Card

| Field | Example |
| --- | --- |
| Seat | Compliance rider |
| Mission | Translate exercise decisions into control, evidence, audit, and exception implications |
| Authority | Recommend evidence requirements, control mapping, and exception/risk documentation |
| Decisions owned | Whether a finding requires compliance tracking or audit evidence |
| Instruments | NIST register, evidence standard, compliance control book, exception standard |
| Escalation trigger | Missing required evidence, regulatory reporting uncertainty, policy conflict |
| Output | Control mapping, evidence requirement, exception decision, after-action item |

## NIST Alignment

| NIST CSF 2.0 | Purpose |
| --- | --- |
| GV.RR | Roles, responsibilities, authority, and distributed decision ownership |
| GV.OV | Oversight and leadership decision visibility |
| PR.AT | Role-based training and exercise readiness |
| RS.MA | Incident management roles and decision tempo |
| RS.CO | Coordinated incident communications |
| RC.RP | Recovery role clarity and restoration decisions |
| ID.IM | Continuous improvement through drills and after-action review |

Selected SP 800-53 Rev. 5 families: AT, IR, CP, PM, PL, RA.

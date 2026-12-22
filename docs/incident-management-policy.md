# Incident Management Policy

This policy establishes the Organization's standard for declaring, managing, communicating, resolving, and learning from security and reliability incidents.

This document is a draft for leadership and control-owner review. It operationalizes the [Incident Response Protocols and Severity Model](incident-response-protocols-and-severity-model.md).

## Purpose

The Organization must be able to respond to incidents through a repeatable, evidence-backed, severity-driven operating model. The goal is to reduce harm, preserve evidence, maintain business continuity, communicate accurately, recover safely, and convert lessons learned into corrective action.

## Scope

This policy applies to:

- cybersecurity incidents
- reliability incidents affecting business services
- suspected data exposure or privacy-impacting events
- identity, endpoint, network, SaaS, cloud, application, vendor, integration, and backup/recovery incidents
- events requiring executive, legal/privacy, communications, vendor, or customer coordination

This policy does not authorize live offensive testing, destructive activity, credential collection, real data exfiltration, or unapproved production changes.

## Policy Requirements

### 1. Incident Declaration

An incident must be declared when an event has actual or credible potential to affect:

- confidentiality, integrity, or availability of systems or data
- privileged identity, cloud control plane, security tooling, or critical SaaS administration
- critical business services or mission-critical systems
- regulated, confidential, financial, payroll, HR, legal, customer, or executive data
- backup integrity, restore confidence, or recovery objectives
- customer, vendor, legal, regulatory, or cyber-insurance obligations

Declared incidents must have:

- incident commander
- severity level
- incident type
- affected services and owners
- decision log
- communications owner
- evidence boundary
- action tracker
- closure criteria

### 2. Severity Model

The organization will use the SEV-0 through SEV-5 model defined in the [Incident Response Protocols and Severity Model](incident-response-protocols-and-severity-model.md).

Severity must be raised when scope, data exposure, privilege, customer impact, recovery uncertainty, or business consequence increases. Severity may be lowered only when scope, containment, data impact, and recovery confidence are documented.

### 3. Incident Command

Every SEV-0 through SEV-2 incident must have an active incident commander. The incident commander owns:

- severity declaration and changes
- meeting rhythm
- decision log
- action assignment
- escalation
- status cadence
- closure recommendation
- after-action scheduling

The incident commander does not need to be the most senior technical expert. The commander owns coordination and decisions; technical leads own analysis and execution.

### 4. Evidence Handling

Incident evidence must be handled according to the evidence boundary:

- Store raw logs, mailbox content, endpoint exports, regulated data, secrets, and privileged screenshots only in approved restricted systems.
- Store sanitized references, timeline notes, decisions, action items, and after-action summaries in GitHub or approved case systems.
- Preserve chain of custody when legal, privacy, cyber-insurance, regulator, or law-enforcement involvement may be required.
- Do not destroy, overwrite, or alter potentially relevant evidence without incident commander and legal/privacy approval.

### 5. Communications

Incident communications must be accurate, timely, role-appropriate, and approved.

| Audience | Owner | Requirement |
| --- | --- | --- |
| Executive leadership | Incident commander and communications lead | Provide severity, business impact, decisions needed, and next update time |
| Business/service owners | Incident commander and affected service owner | Provide impact, workaround, recovery expectation, and action needed |
| Employees/service desk | Communications lead and IT operations lead | Provide approved instructions and escalation path |
| Customers/vendors | Communications lead, legal/privacy, business owner | Communicate only through approved language and channel |
| Legal/privacy/regulatory | Legal/privacy lead | Assess notification, privilege, preservation, and reporting obligations |

### 6. Containment And Recovery

Containment and recovery actions must be:

- proportional to severity and risk
- assigned to an owner
- documented in the action log
- approved when they materially affect business operations
- validated after execution
- reversible where practical

Emergency changes must follow the emergency maintenance/change path and must be reconciled after the incident.

### 7. Maintenance Windows During Incidents

If remediation requires production change, the incident commander must determine whether the work proceeds through:

- approved standard maintenance window
- emergency security maintenance window
- documented temporary mitigation
- business-owner risk acceptance

Deferring incident remediation requires risk acceptance by the accountable business owner or executive sponsor.

### 8. Incident Records

Every declared incident must have an incident record containing:

- incident ID
- title
- severity
- incident type
- start time and detection time
- declaration time
- commander
- affected services
- business impact
- evidence references
- timeline
- decisions
- actions
- communications
- recovery validation
- closure approval
- after-action owner and date

### 9. Closure

An incident may close only when:

- scope is documented or explicitly unknown with reason
- containment is complete or residual risk is accepted
- recovery is validated by service owner
- communications obligations are closed or assigned
- evidence is preserved or referenced appropriately
- after-action owner and date are assigned
- remediation items have owners, due dates, and validation steps

### 10. After-Action Review

SEV-0 through SEV-2 incidents require formal after-action review. SEV-3 incidents require after-action review when there is material operational, customer, legal/privacy, or control impact.

After-action review must capture:

- what happened
- what was detected
- what was missed
- what decisions were made
- cost of action and cost of inaction
- what worked
- what failed
- control gaps
- documentation gaps
- training gaps
- corrective actions
- owners and due dates
- validation steps

## Roles

| Role | Minimum responsibility |
| --- | --- |
| CIO / Executive Sponsor | Owns business risk acceptance and executive prioritization |
| Security Owner | Owns policy, severity model, security response standards, and continuous improvement |
| Incident Commander | Owns coordination, severity, rhythm, decisions, and closure |
| Security Lead | Owns threat analysis, scope, containment recommendation, and evidence boundary |
| IT Operations Lead | Owns infrastructure, identity, endpoint, network, telephony, and restore operations |
| Application Lead | Owns application behavior, dependencies, vendor path, and application recovery |
| Data Lead | Owns data classification, data integrity, reporting impact, and reconciliation |
| Communications Lead | Owns approved internal/external communications |
| Legal/Privacy Lead | Owns legal hold, privilege, privacy impact, notification obligations |
| Scribe | Owns timeline, decision log, action tracker, and after-action draft |

## Required Supporting Artifacts

- Incident response protocols and severity model
- Incident communication templates
- Incident record template
- Decision log template
- Evidence handling standard
- Critical service register
- Contact and escalation tree in an approved restricted system
- Maintenance-window governance
- After-action and corrective action standard

## NIST Alignment

| NIST CSF 2.0 | Policy support |
| --- | --- |
| GV.RR | Roles, responsibilities, and authorities |
| GV.OV | Oversight, reporting, and leadership decision-making |
| DE.CM | Monitoring inputs and evidence requirements |
| DE.AE | Event analysis and incident declaration |
| RS.MA | Incident management |
| RS.AN | Incident analysis |
| RS.CO | Incident communication |
| RS.MI | Mitigation and containment |
| RC.RP | Recovery execution |
| RC.CO | Recovery communication |

Selected SP 800-53 Rev. 5 families: IR, AU, CP, CM, MA, RA, AC, IA, SI, SA, SR.

## Review And Approval

This policy should be reviewed at least annually and after:

- SEV-0 through SEV-2 incidents
- material BCDR tests
- tabletop exercises
- major cloud/platform changes
- legal/privacy requirement changes
- major tool or vendor changes

Approval owners to confirm:

- CIO / executive sponsor
- security owner
- IT owner
- legal/privacy owner
- communications owner
- affected business owners


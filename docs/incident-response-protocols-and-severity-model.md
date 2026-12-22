# Incident Response Protocols and Severity Model

This document standardizes the Organization's incident response protocols for security and reliability incidents. It is intended to be reviewed, approved, exercised, and updated through governed GitHub workflow.

The policy authority for these protocols is the [Incident Management Policy](incident-management-policy.md). This document provides the operating model, severity details, incident type mapping, and closure criteria.

## Operating Principles

- One incident commander owns coordination during a declared incident.
- Severity is based on business impact, safety, data sensitivity, privilege, scope, containment, regulatory exposure, and recovery uncertainty.
- Incident actions must be logged with owner, time, decision, evidence, and result.
- Containment and recovery actions must be approval-gated when they materially affect business operations.
- Raw sensitive evidence stays in approved restricted systems. GitHub stores sanitized references, decision records, protocols, and after-action summaries.
- Reliability incidents and security incidents share the same command model when business impact is material.

## Core Roles

| Role | Responsibility |
| --- | --- |
| Incident Commander | Owns severity declaration, meeting rhythm, decision log, task assignment, escalation, and closure |
| Security Lead | Owns security analysis, threat scope, containment recommendations, evidence boundary, and security communications input |
| IT Operations Lead | Owns infrastructure, endpoints, identity, network, telephony, and operational recovery actions |
| Application Lead | Owns application behavior, dependencies, logs, vendor path, and recovery steps |
| Data Lead | Owns data classification, reporting impact, backup/export questions, privacy implications, and data reconciliation |
| Communications Lead | Owns executive, internal, customer, vendor, and regulator communication drafts and approval flow |
| Legal/Privacy Lead | Owns legal hold, notification triggers, regulated data handling, and privilege considerations |
| Scribe | Owns timeline, decision log, action tracker, artifacts, and after-action draft |
| Executive Sponsor | Owns business tradeoffs, risk acceptance, external posture, and resource prioritization |

## Severity Levels

| Severity | Name | Definition | Examples | Required cadence |
| --- | --- | --- | --- | --- |
| SEV-0 | Crisis | Enterprise-threatening incident with active major business disruption, confirmed material data exposure, ransomware-scale impact, loss of core identity control, or executive-level legal/regulatory exposure | Ransomware impacting critical services, confirmed large-scale regulated data exposure, loss of privileged cloud control plane | Continuous bridge, executive sponsor engaged immediately |
| SEV-1 | Critical | Major incident affecting critical business service, privileged access, sensitive data, broad user population, or public/customer-facing service | Critical SaaS outage during business deadline, compromised admin account, widespread endpoint compromise | 30-minute updates until stable |
| SEV-2 | High | Material incident with limited scope but credible escalation path or sensitive process impact | BEC attempt with payment risk, malware on one endpoint with lateral movement concern, integration outage affecting reporting | 60-minute updates until contained |
| SEV-3 | Moderate | Controlled incident with bounded impact and known owner | Single user compromise without privilege, degraded noncritical app, failed job with workaround | Twice-daily updates until resolved |
| SEV-4 | Low | Minor event, policy violation, or suspicious activity requiring tracking but not command activation | Blocked phishing report, isolated alert, low-risk vulnerability exception | Daily or normal ticket cadence |
| SEV-5 | Informational | Log-only event, false positive, test signal, or awareness item | Test alert, duplicate report, confirmed benign event | Normal ticket closure |

## Severity Escalation Factors

Raise severity when any factor is true:

- privileged account, identity provider, domain admin, cloud admin, or security tool admin is involved
- regulated, confidential, financial, payroll, HR, legal, customer, or executive data is exposed or uncertain
- ransomware, destructive activity, persistence, or confirmed unauthorized lateral movement is suspected
- critical business service, phone system, service desk, email, identity, CRM, finance, reporting, or data platform is degraded
- customer-facing or public-facing system is impacted
- there is material uncertainty about scope, containment, backup integrity, or restoration path
- vendor, cyber insurance, regulator, law enforcement, or contractual notification may be required
- leadership decision is needed to choose between business continuity and security containment

Lower severity only when scope, containment, data impact, and recovery confidence are documented.

## Standard Incident Types

| Incident type | Initial owner | First decisions | Evidence needed | Key protocols |
| --- | --- | --- | --- | --- |
| Identity compromise | Security Lead and IT Operations Lead | Disable sessions? Reset credentials? Preserve mailbox? Review privilege? | Account timeline, MFA logs, sign-ins, mailbox rules, admin role history | Identity containment, user verification, access review |
| Email compromise / BEC | Security Lead, Service Desk, Communications | Stop payment/change request? Notify finance? Preserve mailbox? Block sender/domain? | Message headers, mailbox rules, forwarding, payment workflow, affected users | Finance escalation, mailbox containment, external comms review |
| Malware / ransomware | Security Lead and IT Operations Lead | Isolate host? Disable network segments? Preserve forensic evidence? Stop backups? | EDR alert, host identity, user, process tree, file activity, network indicators | Endpoint containment, backup protection, executive escalation |
| Endpoint loss or theft | IT Operations Lead | Remote wipe? Credential reset? Legal/privacy review? | Device owner, encryption status, last check-in, data class, location | Device response, account containment, privacy review |
| Cloud control-plane incident | Security Engineering and IT Operations | Freeze changes? Rotate credentials? Preserve logs? Disable principals? | Cloud audit logs, role assignments, service principals, resource changes | Privileged access containment, change freeze, recovery validation |
| SaaS outage or compromise | Application Lead and Security Lead | Invoke vendor? Switch degraded mode? Disable integrations? Communicate to users? | Vendor status, admin logs, affected workflows, integration status | Vendor escalation, business continuity, data review |
| Integration/API token issue | Application Lead and Security Engineering | Disable token? Rotate secret? Stop data flow? Review downstream impact? | Token scope, last use, connected systems, data touched, owner | Token containment, integration recovery, data reconciliation |
| Data exposure | Security Lead, Data Lead, Legal/Privacy | Stop exposure? Preserve evidence? Notify legal/privacy? Assess data class? | Data type, records affected, exposure path, access logs, retention | Data containment, legal/privacy review, notification decision |
| Vulnerability / zero-day | Security Engineering and IT Operations | Patch now? Apply mitigation? Accept downtime? Need emergency window? | Affected assets, exploitability, exposure, compensating controls | Emergency change, maintenance window, validation scan |
| Website / WAF / public portal attack | Security Lead and Application Lead | Block traffic? Rate limit? Fail closed? Notify business? | WAF logs, app logs, affected endpoints, customer impact | WAF containment, app review, communications |
| Network or telephony outage | IT Operations Lead | Failover? Vendor escalation? Business workaround? | Affected sites/users, carrier/vendor status, device logs | Network recovery, vendor escalation, business continuity |
| Backup/restore failure | IT Operations Lead and BCDR Owner | Freeze changes? Find alternate backup? Notify leadership? | Backup job logs, restore logs, affected data/services, RTO/RPO impact | BCDR escalation, risk acceptance, restore validation |
| Insider risk / policy concern | Security Lead and Legal/HR | Preserve evidence? Limit access? Engage HR/legal? | Access logs, policy context, manager input, data class | Legal/HR-led process, least-privilege containment |
| Third-party incident | Vendor Owner and Security Lead | Invoke contract path? Disable integration? Notify customers? | Vendor notice, data touched, integration scope, SLA | Vendor management, data review, compensating controls |

## Incident Lifecycle

1. Intake: record source, reporter, time, affected system, suspected type, and initial severity.
2. Declaration: incident commander declares SEV level and opens the incident record.
3. Stabilization: protect life/safety, business continuity, evidence, and communications discipline.
4. Scope: determine affected users, systems, data, vendors, time range, and blast radius.
5. Containment: stop ongoing harm using approved actions and documented decision authority.
6. Eradication: remove malicious access, vulnerable condition, failed dependency, or unstable state.
7. Recovery: restore service, validate integrity, monitor recurrence, and communicate residual risk.
8. Closure: confirm owner signoff, business recovery, evidence archive, and after-action schedule.
9. After action: identify root causes, decision quality, control gaps, documentation gaps, and remediation owners.

## Communications Thresholds

| Severity | Executive update | Business update | Legal/privacy review | Customer/vendor update |
| --- | --- | --- | --- | --- |
| SEV-0 | Immediate and continuous | Immediate | Immediate | Required decision |
| SEV-1 | Immediate, then every 30-60 minutes | Within 60 minutes | Required if data, legal, or regulatory uncertainty exists | Decision within first operating period |
| SEV-2 | Within 2 hours | As needed by impact | Required if sensitive data or external party involved | As needed |
| SEV-3 | Daily summary if material | As needed | Case-by-case | Case-by-case |
| SEV-4 | Normal reporting | Usually none | Usually none | Usually none |
| SEV-5 | None | None | None | None |

## Decision Log Minimum Fields

| Field | Requirement |
| --- | --- |
| Time | Timestamp with timezone |
| Decision | Plain-language decision made |
| Decision owner | Person or role accountable |
| Options considered | At least action and inaction for SEV-0 through SEV-2 |
| Cost of action | Business, operational, legal, privacy, or technical consequence |
| Cost of inaction | Risk created by delay or no action |
| Evidence used | Sanitized reference to source evidence |
| Review trigger | What would cause escalation, reversal, or closure |

## Incident Closure Criteria

An incident is not closed until:

- scope is documented or explicitly marked unknown with reason
- containment is complete or risk is accepted by the right owner
- recovery is validated by the service owner
- communications obligations are closed or assigned
- evidence is stored or referenced according to the evidence boundary
- after-action owner and date are assigned
- remediation items have owners, due dates, and validation steps

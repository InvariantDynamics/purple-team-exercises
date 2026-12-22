# High-Assurance Documentation Standard

This standard defines the documentation discipline required for the Organization's security, BCDR, incident response, NIST alignment, tabletop exercises, and leadership risk decisions.

The intent is SCIF-quality discipline without implying classified handling. These documents must be controlled, evidence-bound, compartment-aware, adversarially reviewable, and usable under pressure.

## Standard Of Work

Every material security document must meet these expectations:

- state the operating authority, scope, owner, and audience
- separate confirmed evidence, inference, assumption, risk, and recommendation
- identify the decision the document enables
- map to NIST CSF 2.0 and, where useful, SP 800-53 Rev. 5 families
- avoid raw sensitive data in GitHub
- reference source evidence through sanitized summaries or approved evidence IDs
- define operational roles, escalation paths, stop conditions, and validation criteria
- preserve residual risk and unresolved decisions instead of hiding them in narrative
- remain versioned, reviewable, and leadership-visible

## Non-Goals

This standard does not:

- classify any document as government classified information
- authorize storage of raw logs, regulated records, credentials, endpoint exports, mailbox content, or production screenshots in GitHub
- replace legal, privacy, compliance, records-retention, or regulatory guidance
- imply that a draft is approved policy before the accountable owners approve it

## Document Classes

| Class | Description | GitHub treatment |
| --- | --- | --- |
| Policy | Executive-approved requirement with authority | Allowed if sanitized |
| Standard | Required implementation discipline under a policy | Allowed if sanitized |
| Procedure | Stepwise operating workflow | Allowed if it contains no sensitive implementation detail |
| Register | Structured backlog, risk, control, evidence, or owner tracker | Allowed only with sanitized fields |
| Playbook | Incident, tabletop, or recovery execution guide | Allowed if it avoids exploit detail and raw sensitive data |
| Evidence summary | Sanitized statement derived from source systems | Allowed with source class and evidence boundary |
| Decision record | Captures a leadership or control-owner decision | Allowed if sanitized |

## Assurance Levels

| Level | Meaning | Minimum review |
| --- | --- | --- |
| L0 - Working note | Initial draft or scratch document | Author review |
| L1 - Structured draft | Clear purpose, owner placeholder, and scope | Security review |
| L2 - Evidence-bound draft | Source evidence cited or explicitly marked missing | Security and technical owner review |
| L3 - Operational draft | Roles, workflow, severity, validation, and residual risk defined | Security, IT/application owner, and affected business owner review |
| L4 - Approved operating artifact | Approved, owner-backed, versioned, and reportable | Accountable executive/control-owner approval |
| L5 - Exercised artifact | Used in incident, tabletop, restoration test, or control review | After-action review and corrective-action tracking |

No document should be presented as operationally mature unless it has reached at least L3. No policy should be presented as approved unless it has reached L4.

## Evidence Classes

| Evidence class | Definition | Acceptable use |
| --- | --- | --- |
| Missing | Required evidence is not available | Gap and remediation planning |
| Stated | Stakeholder statement, interview, meeting note, or policy assertion | Planning input only |
| Source-derived | Sanitized from an existing document, export, or report | Gap assessment, control mapping, leadership briefing |
| Tool-observed | Observed from Threat Hound, Azure Advisor, security tooling, SaaS inventory, or direct system query | Control evidence and risk triage |
| Tested | Verified through restore test, change test, alert test, tabletop, or live exercise | Readiness and control effectiveness |
| Continuously monitored | Backed by recurring telemetry or governed reporting | Operating metrics and trend reporting |

## Claim Discipline

Every material claim must be written in one of these forms:

| Claim type | Required wording discipline |
| --- | --- |
| Confirmed fact | Name the source and date, or cite the evidence ID |
| Inference | State what the inference is based on |
| Hypothesis | State the test needed to validate it |
| Risk | State impact, likelihood, affected system, and accountable owner |
| Recommendation | State the action, owner, deadline, verification method, and fallback |
| Decision request | State the decision, options, consequence of action, consequence of inaction, and risk owner |

Avoid vague language such as "should be fine," "appears secure," "industry standard," "low risk," or "handled" unless the document defines the evidence behind the statement.

## Required Front Matter

Every major document should include these fields near the top when it is promoted beyond L1:

| Field | Requirement |
| --- | --- |
| Status | Draft, review, approved, superseded, or retired |
| Owner | Accountable owner or owner role |
| Executive sponsor | Named role or person when leadership action is required |
| Audience | Security, IT, application owners, leadership, compliance, legal/privacy, PMO, business owners |
| Scope | Systems, services, teams, processes, or evidence covered |
| Evidence boundary | What sources support the document and what is explicitly excluded |
| Sensitive-data boundary | What must not be stored in the document |
| Last reviewed | Date or `TBD` |
| Next review | Date or cadence |
| Approval path | Required approvers |
| NIST mapping | CSF function/categories and, where useful, SP 800-53 families |

## High-Assurance Quality Gate

Before a document is used for leadership decision-making, incident execution, BCDR planning, maintenance-window governance, or audit response, it must pass this quality gate:

| Gate | Pass condition |
| --- | --- |
| Authority | The document states who can approve, enforce, and change it |
| Scope control | The document defines what is in scope and out of scope |
| Evidence boundary | Source classes are named; missing evidence is not disguised |
| Owner mapping | Accountable owners are named or owner roles are explicitly marked `TBD` |
| Decision utility | The document makes at least one real decision easier or more accountable |
| Operational workflow | Roles, escalation, timing, handoffs, and closure criteria are defined |
| Risk treatment | Accepted risk, residual risk, exception, or remediation is explicit |
| NIST/control mapping | Mappings are present and defensible |
| Sensitive-data discipline | No raw secrets, regulated data, mailbox content, raw exports, or sensitive portal screenshots |
| Review path | Reviewers and approval path are visible |
| Validation path | Test, tabletop, audit, tool query, or control-review method is defined |

## Review Roles

| Role | Review focus |
| --- | --- |
| Author | Accuracy, structure, and completeness |
| Security owner | Security control intent, risk, incident response, evidence handling |
| Technical owner | Technical feasibility, system context, tool evidence, implementation path |
| Business owner | Operational impact, criticality, business timing, accepted risk |
| Legal/privacy | Regulated data, breach/privacy thresholds, privilege, records handling |
| Compliance | Control mapping, audit evidence, policy alignment, exception handling |
| Executive sponsor | Risk acceptance, funding, priority, enforcement authority |

## Compartment Model

GitHub is the sanitized control plane. Restricted source evidence remains in approved systems.

| Compartment | Examples | GitHub content |
| --- | --- | --- |
| Public/sanitized | Policy text, aggregate counts, control mappings | Full text allowed |
| Internal planning | Owner roles, sanitized timelines, exercise design | Allowed when approved |
| Restricted operational | Logs, cloud exports, portal screenshots, raw tickets, endpoint evidence | Reference only by evidence ID |
| Regulated/sensitive | HR, legal, financial, customer, health, mailbox bodies | Reference only with legal/privacy-approved summary |
| Secret/credential | Tokens, passwords, keys, recovery secrets | Never reference values; use secret-system IDs only when approved |

## Leadership Decision Standard

Leadership-facing security documents must make decisions explicit:

| Decision field | Requirement |
| --- | --- |
| Decision needed | Exact decision requested |
| Options | At least action, delay, and reject where applicable |
| Cost of action | Downtime, resource cost, business disruption, user impact |
| Cost of inaction | Exposure, outage risk, control failure, recovery delay, audit risk |
| Trigger | Evidence or event requiring the decision |
| Deadline | Date or incident/event threshold |
| Risk owner | Person or role accepting consequence |
| Verification | How the decision outcome will be measured |

## Tabletop And Incident Documentation Bar

BCDR and incident documents must be executable under stress:

- severity definitions must drive communications, decision cadence, and escalation
- incident commander, business owner, technical owner, communications owner, and legal/privacy roles must be explicit
- tabletop injects must force tradeoffs, not trivia
- decisions must have cost of action and cost of inaction
- after-action items must have owners, due dates, evidence requirements, and acceptance criteria
- recovery claims require restoration evidence, not only policy language

## Repository Enforcement

This repo should enforce high-assurance documentation through:

- pull-request review for material changes
- CODEOWNERS for policy, incident, BCDR, NIST, and evidence-handling documents
- issue templates for risks, exceptions, after-action items, control gaps, and maintenance windows
- branch protection before documents are treated as approved policy
- local link checks and sensitive-pattern scans before merge
- periodic document-control review using the document-control index

## NIST Alignment

| NIST CSF 2.0 | Purpose |
| --- | --- |
| GV.OC | Organizational context and documentation boundary |
| GV.RM | Risk management and decision discipline |
| GV.RR | Roles, responsibilities, and authority |
| GV.PO | Policy structure and governance |
| GV.OV | Oversight, review, and approval |
| ID.IM | Improvement through evidence, testing, and after-action review |

Selected SP 800-53 Rev. 5 families: PM, PL, RA, CA, IR, CP, AU, SR.

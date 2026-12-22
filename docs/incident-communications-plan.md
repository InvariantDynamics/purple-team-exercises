# Incident Communications Plan

This plan defines how the Organization communicates during security, reliability, privacy, vendor, and BCDR incidents.

## Objectives

- communicate accurately and consistently
- avoid speculation
- preserve legal/privacy review
- support executives and business owners with decision-ready updates
- keep users and service desk aligned
- document communication decisions for after-action review

## Communication Principles

- One incident commander owns the operating rhythm.
- One communications lead owns message coordination.
- Legal/privacy reviews communications involving data exposure, regulated data, customers, regulators, law enforcement, or contractual obligations.
- External communication must be approved.
- Status updates must include severity, impact, actions, decisions needed, next update time, and known unknowns.
- Do not include raw evidence, sensitive data, or unapproved attribution in broad communications.

## Audience Matrix

| Audience | Owner | Trigger | Message content |
| --- | --- | --- | --- |
| Executive leadership | Incident commander / communications lead | SEV-0 through SEV-2, major business impact, decision needed | Severity, impact, risks, decisions, next update |
| Business owners | Incident commander / service owner | Affected service or business process | Impact, workaround, owner actions, expected cadence |
| IT / service desk | IT operations lead | User-impacting incident or identity/access action | Approved user instructions, escalation, known issues |
| Security team | Security lead | Security analysis or containment needed | Evidence references, scope, hypotheses, containment options |
| Legal/privacy | Legal/privacy lead | Data exposure, regulated data, contractual/regulatory uncertainty | Facts, evidence boundary, notification questions |
| Customers/partners | Communications lead / business owner / legal | Approved external-impact threshold | Approved facts, impact, actions, support path |
| Vendors/MSPs | Vendor owner / incident commander | Vendor support or third-party impact | Case details, support request, SLA/escalation path |

## Minimum Update Format

| Field | Requirement |
| --- | --- |
| Incident ID | Stable incident ID |
| Severity | SEV level |
| Summary | Two to four sentences |
| Current impact | Business, technical, user, customer, data |
| Actions underway | Current containment/recovery work |
| Decisions needed | Owner and deadline |
| Known unknowns | What is not yet confirmed |
| Next update | Time and channel |

## NIST Alignment

| NIST CSF 2.0 | Purpose |
| --- | --- |
| RS.CO | Incident communication |
| RC.CO | Recovery communication |
| GV.OV | Oversight |
| RS.MA | Incident management |

Selected SP 800-53 Rev. 5 families: IR, CP, AU, PT.


# After-Action and Corrective Action Standard

This standard defines how the Organization converts incidents, tabletop exercises, BCDR tests, tool reviews, audits, and maintenance outcomes into corrective action.

## Objectives

- capture lessons while evidence is fresh
- identify control, ownership, documentation, training, and tooling gaps
- assign owners and due dates
- validate remediation
- improve NIST control maturity

## When Required

Formal after-action review is required for:

- SEV-0 through SEV-2 incidents
- material SEV-3 incidents
- BCDR restore/failover failures
- tabletop exercises
- high-risk maintenance failures or rollbacks
- significant control failures
- audit or assessment findings requiring leadership visibility

## After-Action Minimum Fields

| Field | Requirement |
| --- | --- |
| Event ID | Incident, exercise, test, audit, or maintenance ID |
| Event type | Incident, tabletop, BCDR test, tool review, maintenance, audit |
| Date/time | Start and end |
| Summary | What happened |
| Impact | Business, technical, data, customer, vendor |
| What worked | Strengths |
| What failed | Gaps |
| Decisions | Key action/inaction decisions |
| Evidence | Sanitized references |
| Root causes | Technical, process, ownership, tooling, training |
| Corrective actions | Owner, due date, validation |
| NIST mapping | CSF/control relationship |
| Closure criteria | How action will be proven |

## NIST Alignment

| NIST CSF 2.0 | Purpose |
| --- | --- |
| ID.IM | Improvement |
| RS.MA | Incident management |
| RS.AN | Analysis |
| RC.RP | Recovery improvement |
| GV.OV | Oversight |

Selected SP 800-53 Rev. 5 families: IR, CA, PM, CP, RA.


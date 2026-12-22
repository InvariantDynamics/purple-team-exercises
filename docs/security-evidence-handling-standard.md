# Security Evidence Handling Standard

This standard defines how the Organization should collect, store, reference, share, and retain security, incident, BCDR, NIST, tabletop, and tool-review evidence.

## Policy Intent

Evidence must support decisions without creating new exposure. GitHub is appropriate for sanitized policy, decisions, mappings, action items, and evidence references. GitHub is not the place for raw sensitive evidence.

Evidence handling must also support the [High-Assurance Documentation Standard](high-assurance-documentation-standard.md): documents must name their evidence class, evidence boundary, missing evidence, and validation path before they are used for leadership decisions, incident execution, BCDR planning, audit response, or policy enforcement.

## Evidence Classes

| Class | Examples | Storage |
| --- | --- | --- |
| Public/sanitized | Policy text, control mappings, aggregate counts, sanitized findings, action IDs | GitHub permitted |
| Internal planning | Non-sensitive service names, owner roles, sanitized timelines, tabletop decisions | GitHub permitted if approved |
| Restricted operational | Logs, screenshots, ticket exports, cloud exports, endpoint evidence, mailbox metadata | Approved restricted systems only |
| Regulated/sensitive | ePHI, customer records, payroll, HR, legal, financial, mailbox bodies, privileged screenshots | Approved restricted systems only |
| Secret/credential | Passwords, tokens, private keys, session cookies, recovery secrets | Never store in GitHub; handle through approved secret systems |

## GitHub Rules

Allowed:

- sanitized summaries
- evidence IDs
- ticket/case references
- aggregate counts
- source names without sensitive values
- control mappings
- decision logs without raw sensitive data
- after-action summaries with redactions

Not allowed:

- secrets or credentials
- raw mailbox content
- raw endpoint exports
- raw customer or employee records
- regulated data
- raw vendor contact lists
- private phone numbers or email lists
- raw subscription IDs or sensitive resource exports unless approved
- screenshots with sensitive portal data

## Evidence Record Minimum Fields

| Field | Requirement |
| --- | --- |
| Evidence ID | Stable reference |
| Source system | Tool, ticketing system, portal, report, interview, tabletop, incident |
| Evidence class | Public/sanitized, internal planning, restricted operational, regulated/sensitive, secret/credential |
| Owner | Person responsible |
| Date collected | Timestamp/date |
| Control mapping | NIST/control/risk relationship |
| Summary | Sanitized description |
| Storage location | Approved system or sanitized repo reference |
| Retention requirement | Date or policy |
| Access restrictions | Who can view raw evidence |
| Validation status | Missing, source-derived, documented, tool-observed, tested, exercised |

## Incident Evidence Handling

During declared incidents:

- Preserve evidence before destructive remediation where feasible.
- Coordinate with legal/privacy for potential data exposure or legal hold.
- Keep the incident decision log sanitized.
- Record who accessed raw evidence.
- Use case IDs and evidence IDs in GitHub.
- Do not copy raw evidence into chat, email, local notes, or GitHub.

## NIST Alignment

| NIST CSF 2.0 | Purpose |
| --- | --- |
| GV.PO | Evidence handling policy |
| GV.OV | Oversight and review |
| RS.AN | Incident analysis evidence |
| RS.CO | Communication discipline |
| RC.RP | Recovery evidence |

Selected SP 800-53 Rev. 5 families: AU, IR, MP, PT, AC, SC, SI.

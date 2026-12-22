# Security Metrics and Leadership Reporting Standard

This standard defines the metrics the Organization should report to leadership for the foundation-first security program.

## Reporting Principles

- Metrics must support decisions, not vanity reporting.
- Report verified state separately from inferred or pending state.
- Show owner, trend, blocked items, accepted risk, and decisions needed.
- Do not expose sensitive raw evidence in broad reports.

## Monthly Leadership Report Sections

| Section | Minimum content |
| --- | --- |
| Executive posture | Top risks, trend, material change |
| NIST progress | Control status by CSF function and priority wave |
| Risk register | New, open, accepted, remediated, overdue risks |
| Maintenance windows | Requested, approved, completed, deferred, emergency, rolled back |
| BCDR readiness | Critical services with owner/RTO/RPO/restore evidence |
| Incident readiness | Open IRP gaps, incident records, after-action status |
| Azure/Advisor posture | High-impact themes, remediation status, blocked work |
| Threat Hound snapshot | Fresh inventory, findings, diagnostic coverage, owner/tag coverage, remediation queue, and gap trends |
| Tool review | Critical tools reviewed, missing owners, logging/recovery gaps |
| Identity/access | Privileged reviews, stale access, break-glass status |
| Vulnerability/patching | Critical/high open items, aging, exceptions |
| Decisions needed | Owner, deadline, consequence of inaction |

## Core Metrics

| Metric | Why it matters |
| --- | --- |
| Critical services with named owners | Governance and response readiness |
| Critical services with RTO/RPO | BCDR readiness |
| Critical services with restore evidence | Recovery confidence |
| High/critical risks accepted | Leadership risk posture |
| Deferred maintenance windows | Known risk carried forward |
| NIST controls drafted/implemented/tested | Program maturity |
| Incident after-actions closed on time | Continuous improvement |
| Log sources onboarded and tested | IRP execution readiness |
| Privileged groups reviewed | Identity risk |
| Vulnerabilities past SLA | Exposure and patch risk |

## NIST Alignment

| NIST CSF 2.0 | Purpose |
| --- | --- |
| GV.OV | Oversight |
| GV.RM | Risk management strategy |
| ID.IM | Improvement |
| DE.CM | Monitoring coverage |
| RS.MA | Incident management |
| RC.RP | Recovery progress |

Selected SP 800-53 Rev. 5 families: PM, CA, RA, IR, CP.

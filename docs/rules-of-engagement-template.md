# Rules of Engagement Template

This template defines the minimum authorization package for the Organization's security validation work.

## Authorization

| Field | Value |
| --- | --- |
| Executive sponsor | TBD |
| Security owner | TBD |
| Exercise controller | TBD |
| White-cell lead | TBD |
| Legal/HR/privacy approver | TBD |
| Start date/time | TBD |
| End date/time | TBD |
| Emergency stop contact | TBD |
| Incident commander for real incident handoff | TBD |
| Maintenance/change approver | TBD |

## Approved Scope

| Category | In scope | Out of scope |
| --- | --- | --- |
| People/cohorts | TBD | TBD |
| Systems | TBD | TBD |
| Tenants/accounts | TBD | TBD |
| Data classes | Synthetic or approved references | Real secrets, regulated data, mailbox bodies unless separately approved |
| Tooling | Threat Hound, approved vendor simulation tools, read-only telemetry | Unapproved agents, malware, credential collection, destructive tooling |
| Maintenance window | Approved window or documented no-change tabletop | Any unapproved production change |

## Allowed Activities

- Read-only telemetry review.
- Synthetic phishing or BEC-style simulation approved by leadership and white cell.
- Canary file or canary account validation.
- Tabletop injects and response games.
- Threat Hound case creation, evidence references, and action proposals.
- Detection and response timeline measurement.
- Consequence-based leadership decisions using documented cost of action and inaction.

## Prohibited Activities

- Collecting real passwords, session tokens, private keys, or secrets.
- Deploying malware, ransomware, persistence, destructive payloads, or exploit chains.
- Exfiltrating real customer, employee, mailbox, financial, or regulated data.
- Expanding scope without written approval.
- Executing live remediation from an automated agent path without human approval.
- Using coercive user-facing themes involving health, family emergencies, threats, payroll pressure, or other abusive pressure.

## Stop Conditions

Stop the exercise immediately if:

- Business disruption exceeds the approved tolerance.
- A real incident is discovered and the incident commander takes over.
- A user, system, vendor, or data class outside scope is affected.
- Sensitive data is exposed beyond approved handling.
- The exercise controller or sponsor calls stop.
- A production change is needed but no approved maintenance or emergency change path exists.

## Evidence Handling

Use sanitized references in this repository. Store operational evidence in approved systems and link it by Threat Hound case ID, ticket ID, or evidence reference.

# Cyber Risk Register and Risk Acceptance Standard

This standard defines how the Organization records cybersecurity, reliability, BCDR, vendor, maintenance, and control risks, and how those risks are accepted, remediated, transferred, or escalated.

## Policy Intent

Risk must be explicit, owned, time-bound, and reviewable. A denied maintenance window, unresolved control gap, unsupported system, missing restore test, or deferred incident remediation is not neutral. It is either remediated, mitigated, transferred, or accepted by the correct business owner.

## Risk Register Minimum Fields

| Field | Requirement |
| --- | --- |
| Risk ID | Stable identifier |
| Title | Clear risk statement |
| Source | Advisor, incident, audit, tabletop, BCDR review, tool review, vulnerability, vendor notice, owner report |
| Affected service/system | Critical service, system, SaaS, cloud resource, integration, vendor, or process |
| Business owner | Person accountable for business impact |
| Technical owner | Person accountable for remediation execution |
| Security owner | Person accountable for control interpretation and validation |
| NIST mapping | CSF category and SP 800-53 family/control where applicable |
| Severity | Critical, high, medium, low, informational |
| Likelihood | High, medium, low, unknown |
| Impact | High, medium, low, unknown |
| Evidence | Sanitized reference and evidence confidence |
| Treatment | Remediate, mitigate, transfer, accept, avoid |
| Due date | Required date or review date |
| Maintenance window needed | Yes/no/unknown |
| Cost of action | Business or operational cost of remediation |
| Cost of inaction | Risk of delay or non-action |
| Residual risk | Risk remaining after treatment |
| Status | Open, in progress, accepted, remediated, validated, closed |

## Risk Acceptance Requirements

Risk acceptance requires:

- named business owner
- risk description
- reason for acceptance
- compensating controls
- expiration date
- review trigger
- leadership visibility for high and critical risk
- validation plan if remediation is deferred

Risks may not be accepted by the team that lacks authority over the business consequence. Security can identify and recommend risk treatment; the accountable business or executive owner accepts business risk.

## Maintenance Window Deferrals

If a maintenance window is denied, deferred, or narrowed, create a risk entry.

Required additions:

- requested window
- work deferred
- affected controls
- affected business services
- Advisor/review/incident evidence
- deferral reason
- next available window
- owner accepting the delay

## Severity Criteria

| Severity | Criteria |
| --- | --- |
| Critical | Could materially disrupt enterprise operations, expose regulated/sensitive data, compromise privileged control, block recovery, or require executive/legal/regulatory action |
| High | Could affect critical service, privileged access, backup/recovery confidence, public exposure, customer impact, or incident response capability |
| Medium | Meaningful control gap with bounded scope, compensating controls, or limited business impact |
| Low | Localized issue with low likelihood or low impact |
| Informational | Tracking item, observation, duplicate, or accepted documentation note |

## NIST Alignment

| NIST CSF 2.0 | Purpose |
| --- | --- |
| GV.RM | Risk management strategy and risk treatment |
| GV.OV | Leadership oversight |
| ID.RA | Risk assessment |
| ID.IM | Improvement from findings |
| RS.MI | Incident mitigation and risk decisions |
| RC.RP | Recovery planning and residual risk |

Selected SP 800-53 Rev. 5 families: PM, RA, CA, IR, CP, CM, MA, SA, SR.


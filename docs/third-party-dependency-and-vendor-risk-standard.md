# Third-Party Dependency and Vendor Risk Standard

This standard defines how the Organization identifies, governs, reviews, and escalates third-party dependencies and vendor risk.

## Objectives

- identify critical vendors and service dependencies
- understand data classes and access paths
- define outage and incident escalation paths
- support BCDR and incident response
- keep vendor risk tied to owners and evidence

## Minimum Vendor Profile

| Field | Requirement |
| --- | --- |
| Vendor/service | Name or category |
| Business owner | Accountable Organization owner |
| Technical owner | Operational owner |
| Data class | Public, internal, confidential, regulated, privileged |
| Service criticality | Critical, high, medium, low |
| Supported business process | Process or service |
| Access model | SSO, local admin, API, support access, file transfer, managed service |
| Integration points | Upstream/downstream systems |
| Incident contact path | Store in approved restricted system; use sanitized owner reference in GitHub |
| Contract/SLA notes | Sanitized summary |
| BCDR dependency | Recovery role and workaround |
| Security evidence | SOC report, questionnaire, audit, attestation, contract clause, support history |
| Risk status | Approved, conditional, restricted, unknown, retire/replace |

## Review Triggers

- new vendor or integration
- criticality change
- data class change
- security incident
- outage or SLA failure
- contract renewal
- new API/token or admin access
- BCDR dependency identified
- material NIST or audit gap

## NIST Alignment

| NIST CSF 2.0 | Purpose |
| --- | --- |
| GV.SC | Supply chain risk management |
| ID.AM | External dependencies |
| ID.RA | Vendor risk assessment |
| RS.CO | Vendor incident communications |
| RC.RP | Recovery dependencies |

Selected SP 800-53 Rev. 5 families: SA, SR, RA, CP, IR, AC.


# Compliance Control Book Intake Request

This document defines the request package for Compliance, Legal/Privacy, Risk, or Audit when the Organization's security team needs to align the foundation-first security documentation set to the organization's official compliance book.

## Purpose

The security office is building a versioned, evidence-backed documentation and control model across NIST CSF 2.0, incident response, BCDR, maintenance windows, cloud posture, identity, logging, vendor risk, and tool review.

To avoid parallel control universes, Compliance should provide its current approved control book, policy library, assessment templates, audit evidence expectations, and reporting cadence so the security office can align this GitHub-governed documentation set to official compliance requirements.

## Request To Compliance

Please provide the current approved versions of:

| Requested item | Why needed |
| --- | --- |
| Compliance control book / control matrix | Map internal controls to NIST, HIPAA, SOC, cyber insurance, contractual, and audit requirements |
| Policy inventory | Confirm which security, privacy, BCDR, IRP, access, vendor, and data policies already exist |
| Evidence request list | Ensure Threat Hound, GitHub, tickets, and restricted systems collect the right artifacts |
| Risk register format | Align security risk acceptance to official enterprise risk handling |
| Exception process | Align security exceptions with compliance-approved workflow |
| Audit calendar | Align policy review, control testing, tabletop, and evidence collection |
| Regulated data definitions | Align data classification and incident severity to legal/privacy obligations |
| Incident reporting requirements | Align IRP communications, notification thresholds, and legal/privacy review |
| Vendor/compliance questionnaire requirements | Align third-party risk review and support-path documentation |
| BCDR testing requirements | Align restore tests, tabletop exercises, RTO/RPO, and after-action evidence |

## Security Documentation Set To Align

| Security artifact | Compliance alignment needed |
| --- | --- |
| Security Governance Charter | Governance authority, approval, oversight cadence |
| NIST Control Implementation Register | Control mappings, test status, evidence expectations |
| Incident Management Policy | Incident classification, escalation, notification, after-action |
| BCDR Tabletop and Software Review Program | BCP/DR requirements, testing cadence, recovery evidence |
| Cyber Risk Register and Risk Acceptance Standard | Enterprise risk process and approval thresholds |
| Security Evidence Handling Standard | Evidence retention, sensitivity, legal/privacy constraints |
| Identity and Access Control Standard | Access review, MFA, privileged access, joiner/mover/leaver |
| Logging, Monitoring, and Alerting Standard | Audit logging and monitoring evidence |
| Vulnerability and Patch Management Standard | Vulnerability SLAs and exception handling |
| Azure Security Baseline and Hardening Standard | Cloud configuration and control evidence |
| Third-Party Dependency and Vendor Risk Standard | Vendor due diligence and contractual control evidence |
| Data Classification and Handling Standard | Privacy, ePHI, customer, employee, and confidential data handling |
| Security Metrics and Leadership Reporting Standard | Compliance reporting cadence and leadership dashboard |

## Threat Hound Evidence Package

The security office can provide a sanitized posture package generated from Threat Hound:

- Azure inventory summary
- Azure security findings summary
- high/critical finding counts
- diagnostic/logging coverage summary
- tag/owner coverage summary
- remediation bundle summary
- Okta application inventory summary
- OpenTofu/IaC export summary where approved
- NIST/control gap mapping
- maintenance-window candidate list
- risk acceptance candidates

Raw exports and sensitive evidence will remain in approved restricted systems. GitHub will store only sanitized summaries and references unless Compliance explicitly approves a different evidence-storage rule.

## Questions For Compliance

1. What is the current authoritative control framework for the Organization?
2. Which policies are already approved and current?
3. Which policies are stale, missing, or under revision?
4. What evidence is required for NIST/BCDR/IRP/access/vendor/cloud controls?
5. What system is the official evidence repository?
6. Who can approve high/critical risk acceptance?
7. What is the required retention period for incident and control evidence?
8. What are the required incident notification thresholds?
9. What is the current BCDR tabletop or restore-test cadence?
10. Which compliance requirements should override or refine the current draft standards?

## Intake Output

After Compliance responds, update:

- source evidence register
- NIST control implementation register
- documentation gap assessment
- risk acceptance standard
- incident management policy
- BCDR program
- evidence handling standard
- metrics and leadership reporting standard


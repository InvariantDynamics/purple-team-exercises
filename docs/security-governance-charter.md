# Security Governance Charter

This charter defines the operating model for the Organization's security governance, documentation control, risk visibility, and leadership decision-making.

## Purpose

The security office requires a governed control plane for policy, NIST alignment, BCDR, incident response, risk acceptance, maintenance windows, tool review, and after-action work. The objective is to make security work versioned, reviewable, owner-backed, and transparent to leadership.

## Governance Principles

- Security work must have explicit owner, scope, evidence, and validation path.
- Policies and standards must be versioned and reviewed.
- Major documents must satisfy the [High-Assurance Documentation Standard](high-assurance-documentation-standard.md) before being used for leadership decisions, incident execution, BCDR planning, audit response, or policy enforcement.
- Raw sensitive evidence remains in approved restricted systems.
- GitHub stores sanitized policy, decisions, action items, mappings, and references.
- High-risk delays and denied maintenance windows require named risk acceptance.
- Security, IT, applications, data, legal/privacy, communications, PMO, and business owners share responsibility.
- Live exercises and production changes require authorization and stop conditions.

## Governance Bodies

| Body | Purpose | Minimum participants |
| --- | --- | --- |
| Security Steering Review | Review posture, risks, blocked maintenance, NIST progress, BCDR gaps, and decisions needed | CIO/executive sponsor, security owner, IT owner, PMO, key business owners |
| Control Owner Review | Review assigned controls, evidence, remediation, and exceptions | Security, IT, application, data, vendor, and control owners |
| Incident Review | Review declared incidents, after-action items, and corrective actions | Incident commander, security, IT, application/data owners, communications, legal/privacy as needed |
| BCDR/Tabletop Review | Review critical services, RTO/RPO, recovery evidence, tabletop design, and after-action items | Security, IT, BCDR owner, application owners, business owners, white cell |
| Maintenance Review | Approve, defer, or risk-accept security maintenance work | Security owner, IT owner, affected service owner, business owner |

## Decision Rights

| Decision | Accountable approver |
| --- | --- |
| Accept critical/high cyber or BCDR risk | CIO or delegated executive/business owner |
| Approve incident severity model | CIO, security owner, IT owner |
| Declare SEV-0 or SEV-1 | Incident commander with executive notification |
| Approve standard security maintenance window | Security owner, IT owner, affected service owner |
| Approve emergency security maintenance | Incident commander or security owner plus affected business owner |
| Approve live tabletop or purple-team exercise | Executive sponsor, security owner, exercise controller |
| Approve GitHub policy merge | CODEOWNERS-defined reviewers |
| Approve raw evidence handling exception | Security owner and legal/privacy |

## GitHub Documentation Governance

GitHub is the governed documentation control plane for:

- policies and standards
- sanitized evidence summaries
- NIST mapping and control implementation registers
- BCDR and tabletop planning artifacts
- incident after-action summaries
- risk and exception references
- maintenance-window governance records
- documentation change history

Required controls:

- branch protection for the main branch
- pull-request review for material policy changes
- document-control review using the [Document Control Index](document-control-index.md)
- CODEOWNERS for security, IT, legal/privacy, application/data, and executive-sensitive artifacts
- issue templates for risks, gaps, maintenance windows, and after-action items
- labels for severity, NIST function, owner group, status, and evidence state
- no raw sensitive data in GitHub

## Operating Rhythm

| Cadence | Activity |
| --- | --- |
| Weekly | Foundation backlog review, NIST gap triage, maintenance-window planning |
| Biweekly | Control owner evidence review |
| Monthly | Leadership posture report and risk acceptance review |
| Quarterly | BCDR/tabletop readiness review |
| After incident | Incident after-action and control update |
| After exercise | Tabletop after-action and corrective action review |
| Annually | Full policy and standard review |

## Leadership Reporting

Monthly reporting should include:

- top risks and changes
- high/critical accepted risks
- denied or deferred maintenance windows
- NIST control progress
- critical service BCDR readiness
- incident and after-action status
- tool review status
- open decisions needed from leadership

## NIST Alignment

| NIST CSF 2.0 | Charter support |
| --- | --- |
| GV.OC | Organizational context |
| GV.RM | Risk management strategy |
| GV.RR | Roles, responsibilities, and authorities |
| GV.PO | Policy |
| GV.OV | Oversight |
| GV.SC | Supply chain governance |

Selected SP 800-53 Rev. 5 families: PM, PL, RA, CA, SR, IR, CP.

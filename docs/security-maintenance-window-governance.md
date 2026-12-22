# Security Maintenance Window Governance

This document defines how the Organization should request, approve, execute, and track security maintenance windows. Maintenance windows are the controlled operating space required to stabilize the foundation before broader validation activity.

## Purpose

Security maintenance windows reduce risk by giving security, IT, application, data, and vendor owners approved time to make changes, validate controls, collect evidence, and recover safely if something fails.

The [Azure Advisor Evidence Summary - 2026-05-20](azure-advisor-evidence-2026-05-20.md) is a current evidence source for maintenance-window demand, including encryption, patching, vulnerability assessment, logging, network exposure, backup, restore, zone redundancy, and retirement/modernization recommendations.

The [Source Evidence Register - 2026-05-20](source-evidence-register-2026-05-20.md) adds policy and transformation-plan support for approved change windows, rollback discipline, observability, infrastructure reproducibility, and BCDR validation. Use these sources when documenting why a maintenance window is needed and what risk is accepted if it is deferred.

They are required for:

- patching and vulnerability remediation
- security baseline changes
- logging and telemetry onboarding
- alert routing and detection validation
- identity and access control changes
- backup/export and restore validation
- SaaS and integration configuration changes
- incident response drill preparation
- BCDR evidence collection
- tool connector validation
- emergency mitigation of high-risk findings

## NIST Alignment

| NIST area | Maintenance-window relevance |
| --- | --- |
| GV.OV Oversight | Leadership can see approved, completed, deferred, and risk-accepted work |
| GV.RM Risk Management Strategy | Deferred work becomes explicit accepted risk |
| PR.PS Platform Security | Patching and hardening require controlled change windows |
| PR.IR Technology Infrastructure Resilience | Restore tests and resilience validation need planned windows |
| DE.CM Continuous Monitoring | Logging, alert routing, and telemetry validation need safe execution time |
| RS.MI Incident Mitigation | Emergency containment may require expedited maintenance |
| RC.RP Incident Recovery Plan Execution | Recovery procedures must be tested before a crisis |
| SP 800-53 MA | Maintenance activities should be authorized, controlled, and documented |
| SP 800-53 CM | Configuration changes need approval, rollback, and evidence |
| SP 800-53 CP | Contingency planning requires testing, training, and exercises |

## Window Types

| Type | Use | Approval |
| --- | --- | --- |
| Standard security window | Routine patching, hardening, telemetry onboarding, tool validation | Security owner, IT owner, affected service owner |
| Application-specific window | SaaS, CRM, integration, reporting, or custom app changes | Application owner, security owner, business owner |
| BCDR validation window | Backup/export test, restore test, failover check, degraded-mode validation | BCDR owner, IT owner, business owner |
| Emergency security window | Active high-risk vulnerability, incident containment, critical exposure | Incident commander or security owner plus accountable business owner |
| Tabletop preparation window | Scenario setup, evidence staging, role validation, communication-tree testing | Exercise controller and affected owners |

## Request Template

| Field | Requirement |
| --- | --- |
| Window name | Clear name tied to system or control |
| Business driver | Risk, incident, audit, NIST gap, BCDR gap, or operational need |
| Systems affected | Systems, integrations, data flows, and user groups |
| Owners | Security, IT, application, business, vendor, and communications owners |
| Proposed time | Date, start, end, timezone, and freeze constraints |
| Expected impact | User, customer, data, reporting, service desk, and vendor impact |
| Change plan | Steps, validation, rollback, and evidence |
| Risk of action | What could break or degrade |
| Risk of inaction | What remains unsafe or unvalidated if deferred |
| Communications | Who must be notified before, during, and after |
| Success criteria | How completion will be proven |

## Execution Rules

- No material change without named owner, plan, rollback, and validation.
- Use approved change/ticket systems for operational execution.
- Record sanitized status, decisions, and evidence references in GitHub or Threat Hound.
- Notify service desk before user-visible maintenance.
- Confirm backup/export status before high-risk changes when applicable.
- Stop and rollback when impact exceeds approved tolerance.
- Close the window only after validation and evidence capture.

## Deferral And Risk Acceptance

If a requested maintenance window is denied, deferred, shortened, or blocked, record:

- decision owner
- reason
- affected systems and business services
- NIST categories and control families affected
- risk of delay
- compensating controls
- expiration date for acceptance
- next review date

Unowned deferrals are not acceptable. If no one accepts the risk, the issue remains open and escalated.

## Reporting

Monthly leadership reporting should include:

| Metric | Meaning |
| --- | --- |
| Requested windows | Demand for controlled security work |
| Approved windows | Work leadership allowed to proceed |
| Completed windows | Work completed and validated |
| Deferred windows | Risk deliberately delayed |
| Emergency windows | Urgent work outside normal cadence |
| Failed/rolled-back windows | Change quality or dependency issue |
| Open validation gaps | Work done but not yet proven |
| Risk acceptances expiring | Decisions requiring leadership review |

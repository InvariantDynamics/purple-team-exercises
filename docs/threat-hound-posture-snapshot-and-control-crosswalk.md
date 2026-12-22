# Threat Hound Posture Snapshot and Control Crosswalk

This runbook defines how to use Threat Hound to produce a fresh posture snapshot and map observed system state back to the Organization's policies, standards, NIST CSF 2.0 outcomes, SP 800-53 control families, BCDR readiness, and incident response gaps.

The goal is not to create another unowned report. The goal is to convert live-source evidence into a control-backed gap register with owners, evidence confidence, maintenance-window needs, risk acceptance, and validation steps.

## Operating Boundary

Threat Hound posture snapshots are read-only unless a separate signed change, emergency maintenance, incident authorization, or approved remediation workflow exists.

Allowed in this workflow:

- Azure inventory discovery
- Azure security posture collection
- secure score and finding collection
- cost and ownership/tagging analysis
- diagnostic-settings coverage review
- remediation proposal export
- Okta application inventory export
- OpenTofu export/readiness analysis where approved
- sanitized evidence summaries in GitHub

Not allowed by this workflow:

- executing remediation
- changing cloud/SaaS configuration
- changing identity access
- storing raw sensitive exports in GitHub
- exposing subscription IDs, secrets, customer data, mailbox content, endpoint exports, or privileged screenshots in this repo

## Threat Hound Source Capabilities

| Capability | Threat Hound path | Evidence produced | Policy/control use |
| --- | --- | --- | --- |
| Local Azure audit | `npm run audit:local` | Inventory report, JSON summary, security findings, secure score, cost rollup, diagnostic settings, tag coverage | NIST, BCDR, Azure baseline, maintenance windows, risk register |
| Remediation export | `npm run remediation:export` or audit-created bundle | Remediation CSV/JSON and per-item playbooks | Maintenance planning, risk acceptance, action proposals |
| Okta inventory | `npm run okta:inventory` | Applications review CSV/JSON, assignment/user-count enrichment where available | Tool review, critical service register, identity/access review, vendor dependency review |
| OpenTofu export | `npm run tofu:export` | Resource-group IaC export bundles, import commands, manual-review items | BCDR reproducibility, change control, GitHub/IaC governance |
| GitHub scaffold | `npm run github:scaffold` | Repo/control-plane scaffolding from export bundle | GitHub governance, code ownership, migration planning |
| Web/API review | `npm run serve:local` | UI/API posture review and report exports | Leadership review and evidence triage |

## Snapshot Preconditions

Before running a fresh snapshot:

| Check | Requirement |
| --- | --- |
| Authorization | Read-only collection approved for target tenant/subscriptions/apps |
| Scope | Target subscriptions, resource groups, SaaS sources, and exclusions are listed |
| Account context | Azure CLI or service principal context is confirmed |
| Local DB | Threat Hound Postgres is running and migrations are current |
| Evidence boundary | Raw outputs remain in `audit-output/` or approved evidence systems |
| Sensitive fields | Subscription IDs and raw resource IDs are sanitized before leadership docs |
| Owner model | Findings can be mapped to business/technical/security owners or marked owner-unknown |
| Compliance handoff | Compliance receives sanitized summaries plus raw evidence location, not uncontrolled copies |

## Suggested Run Sequence

Use the current Threat Hound repository.

```bash
cd <threat-hound-checkout>
npm run stack:up
npm run audit:local
npm run remediation:export
npm run okta:inventory
```

Optional when the goal is BCDR/IaC readiness:

```bash
npm run tofu:export
npm run github:scaffold
```

Optional when leadership needs a local visual review:

```bash
npm run serve:local
```

## Snapshot Output Register

Create one snapshot record per run.

| Field | Requirement |
| --- | --- |
| Snapshot ID | Stable name such as `threat-hound-snapshot-YYYY-MM-DD` |
| Run date | Date/time and timezone |
| Operator | Person running snapshot |
| Scope | Tenant/subscriptions/resource groups/SaaS sources |
| Commands run | Exact commands |
| Output paths | Local paths or approved evidence-system references |
| Raw evidence boundary | Where raw data lives and who may access it |
| Sanitized summary path | GitHub doc or leadership packet |
| Total resources | From audit JSON/report |
| Resource groups | From audit JSON/report |
| Security findings | Total and high/critical count |
| Secure score | When available |
| Diagnostic coverage | From audit/report/SRE analysis |
| Tag/owner coverage | From audit/report |
| Remediation bundle | Path/reference |
| Okta apps | Total active/inactive/unknown |
| OpenTofu export | Exported/partial/failed/manual-review counts |
| Control gaps created | Linked risk/control IDs |

## Evidence-To-Control Crosswalk Fields

Each audit finding or posture signal should be mapped through this structure.

| Field | Requirement |
| --- | --- |
| Evidence ID | Sanitized finding/signal ID |
| Source | Threat Hound audit, Advisor, Okta inventory, OpenTofu export, source PDF, manual owner input |
| Evidence confidence | Source-derived, tool-observed, tested, exercised |
| Affected service | Critical service register entry or `owner-unknown` |
| Affected system/resource | Sanitized name/type/category |
| Business owner | Known or `TBD` |
| Technical owner | Known or `TBD` |
| Security owner | Known or `TBD` |
| Policy/standard mapping | Internal doc affected |
| NIST CSF 2.0 mapping | Function/category |
| SP 800-53 mapping | Family/control where useful |
| BCDR impact | RTO/RPO, restore, dependency, degraded-mode, communication, vendor |
| IRP impact | Detection, severity, evidence, containment, communications, recovery |
| Maintenance need | Standard, emergency, app-specific, BCDR validation, none |
| Risk action | Remediate, mitigate, transfer, accept, avoid |
| Validation step | What proves closure |

## Policy And Standard Backward Mapping

Use the snapshot to test whether each policy is real in the environment.

| Policy/standard | Snapshot questions |
| --- | --- |
| Security Governance Charter | Are owners, review cadence, exceptions, and leadership decisions visible? |
| NIST Control Implementation Register | Which controls have tool-observed evidence versus draft-only status? |
| Cyber Risk Register and Risk Acceptance Standard | Which findings are open, accepted, overdue, or unowned? |
| Critical Service Register | Can each resource/app/finding be mapped to a business service? |
| Incident Management Policy | Do logs, owners, and severity triggers exist for findings? |
| Incident Communications Plan | Are business owners, vendor paths, and communications owners known? |
| Security Evidence Handling Standard | Are raw outputs separated from sanitized GitHub summaries? |
| Identity and Access Control Standard | Do identity findings, Okta apps, admins, stale access, and service principals have owners? |
| Logging, Monitoring, and Alerting Standard | What percentage of critical resources has diagnostic/logging coverage? |
| Vulnerability and Patch Management Standard | Which findings require patch/update remediation and by when? |
| Azure Security Baseline and Hardening Standard | Which Azure baseline requirements are violated? |
| Secure Change and Configuration Management Standard | Which resources are outside IaC or require manual-review exceptions? |
| Backup, Restore, and Recovery Validation Standard | Which critical services lack backup or restore evidence? |
| Third-Party Dependency and Vendor Risk Standard | Which SaaS/apps/vendors lack owner, SLA, data class, or outage path? |
| Data Classification and Handling Standard | Which systems have unknown data class or regulated data exposure concerns? |
| Secure SDLC and Integration Security Standard | Which apps/integrations use tokens, web apps, APIs, CI/CD, or unmanaged deployment paths? |
| Security Maintenance Window Governance | Which findings need approved windows and which are blocked? |
| Security Exception Standard | Which gaps need temporary exceptions with expiration? |
| Security Metrics and Leadership Reporting Standard | Which metrics can be populated from the snapshot? |

## Gap Classification

Classify every gap into one or more categories.

| Gap class | Meaning |
| --- | --- |
| Policy gap | No approved policy/standard exists |
| Ownership gap | No accountable business/technical/security owner |
| Evidence gap | Control may exist but cannot be proven |
| Control gap | Tool-observed state violates policy or NIST expectation |
| BCDR gap | Recovery, backup, restore, dependency, or degraded-mode uncertainty |
| IRP gap | Logging, severity, communications, containment, or evidence workflow weakness |
| Maintenance gap | Remediation requires a window that is not approved |
| Compliance gap | Compliance requirement exists but evidence/book alignment is missing |
| Exception gap | Known deviation lacks approved exception or risk acceptance |

## Fresh Snapshot Deliverables

After a run, produce:

1. Sanitized executive summary.
2. Control gap register update.
3. Critical service register update.
4. Risk register update.
5. Maintenance-window candidate list.
6. BCDR recovery-evidence gap list.
7. Incident response evidence/logging gap list.
8. Tool review updates for Azure, Okta, and critical SaaS.
9. Compliance handoff packet with evidence boundary and request for their control book.

## Compliance Handoff Position

Give compliance a clean package:

- here is the sanitized posture snapshot
- here are the source evidence references
- here are the NIST and internal policy mappings
- here are the known gaps and open owners
- here is what requires their control book, policy library, or formal compliance interpretation

Ask for their current control book and map it into this structure rather than letting separate documentation universes drift apart.


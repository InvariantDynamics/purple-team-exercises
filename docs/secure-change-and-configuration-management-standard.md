# Secure Change and Configuration Management Standard

This standard defines how the Organization should control infrastructure, application, security, and configuration changes.

## Objectives

- reduce unmanaged drift
- make changes reviewable and reversible
- support deterministic recovery
- protect production stability
- connect changes to maintenance windows, evidence, and NIST controls

## Requirements

| Area | Standard |
| --- | --- |
| Source of truth | Infrastructure and policy changes should be managed through governed repositories where feasible |
| Pull requests | Material changes require review and approval before merge |
| CODEOWNERS | Critical docs, IaC, app, and security changes require owner review |
| Change record | Production changes require ticket, PR, maintenance window, incident record, or risk acceptance reference |
| Plan/review | IaC changes require plan output and review before apply where feasible |
| Rollback | Material changes require rollback or mitigation plan |
| Break-glass | Emergency portal/manual changes must be documented and reconciled |
| Drift | Drift must be detected, recorded, and remediated or accepted |
| Evidence | Change evidence must be retained through approved systems and sanitized references |
| Segregation | Privileged change execution should be separate from approval where feasible |

## Change Types

| Type | Examples | Required path |
| --- | --- | --- |
| Standard | Routine approved maintenance, patch, logging change | Standard maintenance/change process |
| Normal | Planned production change with business impact | PR/ticket, owner review, maintenance window |
| Emergency | Incident mitigation, active exposure, critical vulnerability | Incident commander/security owner approval, emergency window, after-action reconciliation |
| Break-glass | Direct portal/manual change due to urgent constraint | Document reason, owner, evidence, rollback, and reconciliation |
| Documentation | Policy, NIST, BCDR, IRP, tabletop docs | PR review and CODEOWNERS where configured |

## Configuration Baselines

Critical systems should have documented baseline expectations for:

- identity and access
- logging and monitoring
- backup/recovery
- network exposure
- encryption
- patching
- tags/ownership
- vendor/support path
- alert routing
- maintenance cadence

## NIST Alignment

| NIST CSF 2.0 | Purpose |
| --- | --- |
| GV.PO | Policy |
| GV.OV | Oversight |
| PR.PS | Platform security |
| PR.IR | Infrastructure resilience |
| RS.MI | Mitigation through controlled change |
| ID.IM | Improvement |

Selected SP 800-53 Rev. 5 controls/families: CM-1, CM-2, CM-3, CM-4, CM-6, CM-8, MA-2, SA, SI-2, CA-7.


# Identity and Access Control Standard

This standard defines minimum identity and access controls for the Organization's systems, SaaS platforms, cloud resources, endpoints, applications, and administrative workflows.

## Objectives

- reduce unauthorized access
- enforce least privilege
- protect privileged roles
- standardize account lifecycle
- support incident response and BCDR
- create evidence for NIST control implementation

## Minimum Requirements

| Area | Standard |
| --- | --- |
| Central identity | Critical systems should use approved central identity provider where feasible |
| MFA | MFA required for workforce access, privileged access, remote access, and critical SaaS/admin access |
| Privileged access | Admin roles must be separate from daily-use accounts where feasible |
| JIT/PIM | Privileged access should use just-in-time or privileged identity management where supported |
| Least privilege | Access must be role-based and limited to business need |
| Access reviews | Critical systems and privileged groups require periodic review |
| Joiner/mover/leaver | Account lifecycle changes must be timely, ticketed, and reviewable |
| Disabled accounts | Disabled accounts with access to cloud/SaaS resources must be removed or justified |
| Break-glass | Break-glass accounts must be documented, protected, monitored, and tested |
| Service accounts | Service accounts/API principals must have owner, purpose, scope, rotation, and monitoring |
| Local accounts | Local accounts must be minimized, justified, and monitored |
| Vendor access | Vendor access must be time-bound, approved, and reviewed |

## Access Review Cadence

| Access type | Minimum cadence |
| --- | --- |
| Global/cloud/admin roles | Monthly or after major personnel/system change |
| Critical SaaS administrators | Quarterly |
| High-risk application roles | Quarterly |
| Service accounts/API principals | Quarterly |
| Standard user access | Semiannual or role-change driven |
| Break-glass accounts | Quarterly test and monthly monitoring review |

## Evidence Requirements

- access review record
- privileged role export or screenshot reference
- PIM/JIT activation evidence where available
- MFA enforcement evidence
- disabled-account cleanup evidence
- service account inventory
- break-glass test record
- exception/risk acceptance record

## Incident Response Linkage

Identity incidents must support:

- session revocation
- credential reset
- MFA method review
- mailbox rule review
- privileged role review
- service principal/token review
- access timeline reconstruction
- legal/privacy review when sensitive data may be affected

## NIST Alignment

| NIST CSF 2.0 | Purpose |
| --- | --- |
| PR.AA | Identity management, authentication, and access control |
| GV.RR | Roles and authorities |
| DE.CM | Monitoring identity activity |
| RS.MI | Access containment and mitigation |

Selected SP 800-53 Rev. 5 controls/families: AC-1, AC-2, AC-3, AC-5, AC-6, AC-17, IA-2, IA-4, IA-5, IA-8, PS, AU.


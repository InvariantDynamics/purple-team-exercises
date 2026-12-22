# Critical Service Register

This register is the starting structure for mapping the Organization's business services to systems, owners, dependencies, data, recovery objectives, incident severity, maintenance windows, and NIST controls.

Do not store raw credentials, customer records, regulated data, private contact trees, or vendor contact lists in this file. Use sanitized references and approved restricted systems for sensitive details.

## Register Fields

| Field | Requirement |
| --- | --- |
| Service name | Business-recognizable service name |
| Business owner | Person accountable for business impact and risk acceptance |
| Technical owner | Person accountable for operation and recovery |
| Security owner | Person accountable for security controls and evidence |
| Data owner | Person accountable for data classification and integrity |
| Criticality | Critical, high, medium, low |
| Data class | Public, internal, confidential, regulated, privileged |
| Primary systems | Applications, SaaS, cloud resources, endpoints, or infrastructure |
| Upstream dependencies | Identity, network, vendor, data source, integration, support dependency |
| Downstream dependencies | Reports, customers, users, systems, integrations affected |
| RTO | Target recovery time |
| RPO | Target recovery point |
| Minimum viable operating mode | Manual or degraded mode |
| Backup/export path | Backup, export, replica, or restore source |
| Last restore/failover test | Date, result, evidence reference |
| Incident severity floor | Minimum severity if unavailable or compromised |
| Maintenance window needs | Standard, emergency, app-specific, BCDR validation |
| Vendor/support path | Sanitized support category and owner |
| Open risks | Linked risk IDs |
| NIST mapping | Key CSF categories |

## Initial Service Candidates

These entries are candidates based on current evidence and should be validated with business and technical owners.

| Service | Likely criticality | Primary evidence source | Initial rationale | Next validation |
| --- | --- | --- | --- | --- |
| Identity and access | Critical | BCDR policy, Azure risk assessment, Advisor evidence | Identity controls affect every incident and recovery path | Confirm IdP, privileged access, break-glass, PIM/JIT, access reviews |
| Email and collaboration | Critical | BCDR policy, incident response scope | Communications are required for continuity and incident response | Confirm O365/Exchange/Teams dependencies, recovery, legal hold, comms owners |
| Service desk and user support | High | Stakeholder roster, BCDR policy | User recovery, identity reset, endpoint support, and communications intake | Confirm ticketing, escalation, after-hours, identity verification |
| Salesforce / MuleSoft / CRM integrations | Critical / high | Stakeholder roster, source evidence, current workstreams | Customer/business workflow and integration dependency | Confirm owners, RTO/RPO, data flows, backup/export, vendor path |
| Epic / Benefit Point / AMS data workflows | Critical / high | Stakeholder roster, BCDR source policy | Business and data processing dependency | Confirm systems, reports, data owners, recovery objectives |
| Azure cloud platform | Critical | Advisor evidence, Azure risk assessment, transformation plan | Platform supports workloads, identity, networking, storage, backup, observability | Confirm resource groups, subscriptions, owners, IaC coverage, Advisor risk |
| RingCentral / telephony | High | Stakeholder roster, BCDR policy | Business communications and outage handling | Confirm owner, vendor path, failover, user-impact thresholds |
| Data lake / reporting | High | Stakeholder roster, transformation plan | Reporting, analytics, business requirements, financial/QC reports | Confirm data sources, RTO/RPO, integrity checks, recovery path |
| IMS / custom applications | High | Stakeholder roster, transformation plan | Custom app operations and integration dependencies | Confirm app inventory, owners, hosting, logging, backup, restore |
| Backup and recovery platform | Critical | Advisor evidence, BCDR policy | Recovery credibility depends on backup, restore, vault durability, and tests | Confirm Recovery Services Vaults, Veeam, backup scope, restore tests |

## Service Review Workflow

1. Confirm business owner and technical owner.
2. Confirm criticality and data classification.
3. Map dependencies and vendors.
4. Assign RTO/RPO and degraded-mode expectations.
5. Validate backup/export and restore/failover evidence.
6. Map incident severity floor.
7. Map NIST categories and open risks.
8. Identify maintenance windows required to close gaps.
9. Review with leadership monthly until complete.


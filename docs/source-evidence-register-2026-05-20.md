# Source Evidence Register - 2026-05-20

This register summarizes additional source documents provided for the Organization's foundation-first security program. It is designed to support leadership discussion, NIST CSF 2.0 alignment, BCDR planning, incident response readiness, maintenance-window governance, and Azure transformation planning.

Raw PDFs remain outside this repository. This register stores sanitized source summaries, evidence themes, and planning implications only. Do not commit raw internal-use PDFs, confidential PDFs, vendor contact lists, email addresses, phone numbers, raw resource exports, regulated data, secrets, or privileged screenshots to this repository.

## Source Documents

| Source | Date / version | Sensitivity marking | How to use |
| --- | --- | --- | --- |
| `Critical Risk Assessment - Azure Environment Reliability & Security Posture.pdf` | March 2026 | Memorandum to CIO and security leadership | Use as leadership risk framing and historic/current assessment input; validate current technical state against live tools |
| `Business Continuity and Disaster Recovery Policy v1.1.0.pdf` | Effective and last reviewed January 16, 2025; version 1.1 | Internal Use Only | Use as approved BCDR policy baseline; do not copy raw contacts or vendor lists |
| `Azure_Cloud_Transformation_Executive_Summary_and_Full_Plan.pdf` | March 2026 | Confidential client share copy | Use as target-state operating model and transformation roadmap input |
| `Advisor_2026-05-20T18_06_37.328Z.csv` and category-specific Advisor exports | May 20, 2026 | Exported cloud recommendation data | Use as current Azure Advisor evidence summary after sanitization |

## Evidence Boundary

| Evidence type | Allowed in GitHub docs | Keep out of GitHub |
| --- | --- | --- |
| Policy and planning claims | Sanitized summaries, section references, version/date, control implications | Full internal PDFs unless explicitly approved |
| Vendor and third-party data | Vendor dependency categories and role expectations | Contact names, emails, phone numbers, full vendor lists |
| Azure technical evidence | Aggregated Advisor counts, recommendation themes, NIST mappings | Raw subscription IDs, raw exports, sensitive resource metadata |
| BCDR evidence | Gaps, RTO/RPO requirements, system/service mapping needs, test requirements | Internal contact trees and raw recovery artifacts |
| Transformation evidence | Target operating model, phased roadmap, control-plane recommendations | Confidential implementation detail not needed for governance |

## Consolidated Evidence Themes

| Theme | Source support | Program implication |
| --- | --- | --- |
| Foundation-first sequencing is justified | CIO feedback, risk assessment, BCDR policy, transformation plan, Azure Advisor evidence | Proceed with ownership, NIST, IRP, BCDR, tool review, and maintenance governance before live exercises |
| GitHub should be the governed control plane | Risk assessment calls for enterprise-grade version control; transformation plan recommends GitHub Enterprise and pull-request-based IaC changes | Use GitHub for versioned policy, sanitized evidence, decision logs, CODEOWNERS, PR review, issues, and action tracking |
| Infrastructure reproducibility is a BCDR prerequisite | Risk assessment identifies absence of IaC as a non-recoverable system-state risk; transformation plan targets OpenTofu/Terraform | BCDR cannot be treated as reliable until critical infrastructure can be rebuilt deterministically or exceptions are documented |
| Public exposure and weak network controls drive security risk | Risk assessment and transformation plan cite public exposure, broad NSGs, legacy TLS, and identity anomalies; Advisor reports private link, VNet rule, NSG, storage, SQL, and Key Vault recommendations | Controlled maintenance windows are required for hardening, private networking, TLS/storage remediation, and validation |
| Existing BCDR policy needs service-level operationalization | BCDR policy defines SBDs, backups, RTO/RPO planning, operational assessments, critical systems, and third-party dependencies; extracted text includes placeholders for mission-critical systems and per-system response plans | Complete the mission-critical service register, RTO/RPO, recovery runbooks, communication tree, vendor path, and tabletop scenarios |
| IRP must match operational reality | Risk assessment identifies an IRP-versus-reality gap; BCDR policy expects incident response and contingency planning; NIST SP 800-61 Rev. 3 aligns IR with CSF 2.0 | Severity model, incident command, logging coverage, evidence handling, and after-action workflow are required before pressure testing |
| Maintenance windows are a risk-control mechanism | Advisor findings and transformation plan require phased rollout, approvals, change windows, observability, and rollback; BCDR policy requires testing and updates | Denied or deferred maintenance windows should become explicit risk acceptances |
| Tool review and observability are foundational | Transformation plan calls for centralized telemetry, SLOs, Azure Monitor/Log Analytics, and SRE practices; Advisor reports logging and monitoring recommendations | Tool review should map observability, owner, alerting, evidence, retention, and incident usefulness |

## BCDR Policy Baseline

The existing BCDR policy provides useful policy authority but requires operational completion.

| Policy element | Useful baseline | Gap to close |
| --- | --- | --- |
| Purpose and scope | Applies broadly to the Organization's agencies, employees, affiliates, contractors, consultants, advisors, service providers, and systems connected to the network | Map scope to the Organization's concrete systems, SaaS platforms, cloud resources, integrations, and business services |
| Significant Business Disruption model | Distinguishes internal and external disruptions, including cyberattacks, IT failures, supply-chain interruptions, and loss of key personnel | Convert disruption categories into tabletop scenarios and incident severity triggers |
| CMT approval authority | Crisis Management Team is responsible for plan approval and annual review | Confirm current CMT members, alternates, decision authority, and GitHub review workflow |
| Plan location | Policy states electronic plan location should be maintained | Replace placeholder/static storage with governed GitHub documentation for sanitized policy/action records, while restricted evidence remains in approved systems |
| Data backup and recovery | Assigns responsibility for maintenance, recovery, and backup of most of the Organization's data and electronic records | Validate backup scope, restore tests, RPO/RTO, ownership, and evidence by business service |
| Mission-critical systems | Policy requires mission-critical system identification and continuity/response plans | Extracted PDF text includes placeholder mission-critical-system sections; complete service-specific entries |
| Third-party dependencies | Policy expects critical business constituent and third-party continuity planning | Keep raw contacts outside GitHub; record vendor category, owner, SLA path, dependency, and escalation evidence |
| IT responsibilities | Requires IT risk assessment, IT continuity/DR components, RTO/RPO, backups, cybersecurity controls, redundancy/failover, remote access, testing/drills, and documentation | Convert each requirement into NIST-aligned gap, owner, maintenance-window candidate, or tabletop inject |
| Incident response and contingency planning | Policy expects incident response team, stakeholder communications, regular testing, backups, DR plans, and critical system/personnel availability | Align with the new severity model, incident command roles, communication thresholds, and after-action workflow |

## Azure Risk Assessment Themes

| Assessment claim | Planning implication | Validation needed |
| --- | --- | --- |
| Infrastructure is heavily manual / clickOps | BCDR recovery cannot rely on ad hoc portal reconstruction | Confirm IaC coverage, resource criticality, export/import status, drift, and manual exceptions |
| No unified source of truth for code or infrastructure | Leadership-visible GitHub governance is not optional; it is part of the control environment | Confirm authoritative repo, branch protection, CODEOWNERS, issue/project workflow, and exception path |
| Public exposure exists across SQL, Key Vault, storage, web apps, and NSGs | Attack-surface reduction requires controlled maintenance windows and owner-backed remediation | Validate current exposure with Azure Advisor, Defender, Azure Resource Graph, and network review |
| Business continuity is weakened by non-deterministic infrastructure and inconsistent pipelines | BCDR planning must include rebuild/reconciliation ability, not only communication procedures | Validate critical service rebuild plans and restore paths |
| Legacy TLS and weak cryptographic controls are present | Security maintenance should include TLS/storage/secret/config hardening | Validate current storage and service TLS posture |
| IRP is procedurally sound but operationally unsupported | IRP must be tied to logging, ownership, reproducibility, severity, and response evidence | Validate log coverage, incident case workflow, commander roster, and evidence routing |

## Azure Transformation Plan Themes

| Target-state theme | Planning implication |
| --- | --- |
| OpenTofu/Terraform as infrastructure baseline | Use IaC coverage as a BCDR readiness criterion |
| GitHub Enterprise as control plane | Use GitHub PRs, CODEOWNERS, issues, and projects for governed security-office execution |
| Zero Trust security enforcement | Prioritize private-first networking, least privilege, identity hardening, and public exposure reduction |
| Centralized observability and SRE practices | Define SLOs, alert routing, log retention, dashboards, and incident evidence requirements |
| Policy-driven governance | Use Azure Policy and documentation governance for tagging, ownership, TLS, network exposure, and configuration standards |
| Crawl / Walk / Run execution | Sequence foundation work into 0-30 day stabilization, 30-90 day enforcement, and 90-180+ day resilience maturity |
| Change windows and rollback discipline | Treat maintenance windows as the safe execution path for security and reliability hardening |
| 100% IaC and zero undocumented exceptions objective | Track unmanaged resources and exceptions as explicit risks |

## Crosswalk To Current Docs

| Existing doc | How these sources strengthen it |
| --- | --- |
| [Foundation-First Security Program Response](cio-foundation-first-security-program-response.md) | Adds policy baseline, cloud-risk assessment, transformation target state, and Advisor evidence to show the foundation-first ask is evidence-driven |
| [NIST CSF 2.0 Assessment and Alignment](nist-csf-2-assessment-and-alignment.md) | Adds evidence for GV, ID, PR, DE, RS, and RC categories, plus SP 800-53 CP, IR, MA, CM, AC, AU, RA, SI, and SR families |
| [BCDR Tabletop and Software Review Program](bcdr-tabletop-and-software-review-program.md) | Provides the current BCDR policy baseline and concrete gaps for mission-critical-system mapping, RTO/RPO, restore testing, vendors, and communication trees |
| [Incident Response Protocols and Severity Model](incident-response-protocols-and-severity-model.md) | Supports severity/incident-command work by showing IRP must be operationally executable, not just procedurally documented |
| [Security Maintenance Window Governance](security-maintenance-window-governance.md) | Adds transformation-plan support for approvals, change windows, observability, rollback, and phased remediation |
| [Security Tool Review Register](security-tool-review-register.md) | Adds observability, ownership, and tool/control evidence requirements |
| [Consequence-Based BCDR Tabletop Program](consequence-based-bcdr-tabletop-program.md) | Adds policy-backed disruption scenarios and transformation-risk consequence themes |

## Leadership Use

The combined evidence supports this leadership posture:

- The CIO's sequencing concern is valid and should be converted into a governed foundation-first program.
- The foundation is not paperwork. It is the operational control plane for NIST, IRP, BCDR, maintenance, tool review, and risk acceptance.
- Maintenance windows are part of the foundation because hardening, telemetry, backups, restore validation, and remediation cannot be proven without controlled execution time.
- GitHub is the correct place for the sanitized, versioned, reviewable record of policy, owners, decisions, NIST mappings, action items, and after-action work.
- Raw sensitive evidence belongs in approved restricted systems and should be referenced from GitHub by sanitized IDs or evidence summaries.

## Immediate Follow-Up Actions

| Priority | Action | Output |
| --- | --- | --- |
| 1 | Complete mission-critical service register from BCDR policy placeholders | Service, owner, RTO/RPO, dependencies, backup, restore, workaround |
| 2 | Map Azure Advisor themes and PDF risk themes to NIST CSF 2.0 | Gap register entries with owner and evidence confidence |
| 3 | Identify maintenance-window candidates from Advisor and transformation plan | Window requests with cost of action and inaction |
| 4 | Create GitHub governance model | CODEOWNERS, branch protection expectations, review roles, issue labels, project board |
| 5 | Build BCDR tabletop scenario 1 from actual source evidence | Scenario package with injects, decision ledger, consequence model, and after-action template |
| 6 | Build leadership rollup | One-page decision brief with approved, blocked, accepted-risk, and next-window sections |


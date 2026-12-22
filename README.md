# Purple Team Exercises

This repository is the Organization's workspace for purple-team planning, user durability testing, tabletop exercises, and authorized security validation work.

Threat Hound remains the tool and evidence platform. This repository is the collaboration surface for the exercise doctrine, scenario backlog, rules of engagement, safety controls, and after-action work that security engineering, IT, leadership, and approved assessors can review together.

## Operating Boundary

All work in this repo is planning, governance, simulation design, evidence handling, and defensive validation. Live activity requires a signed rules of engagement document, named exercise controller, approved scope, stop conditions, and explicit authorization from the Organization's leadership.

Do not place secrets, credentials, production exports, mailbox contents, endpoint artifacts, or raw regulated data in this repository. Use synthetic artifacts, sanitized evidence references, and Threat Hound case IDs instead.

## Current Documents

- [User Durability and Red-Team Validation Program](docs/user-durability-red-team-program.md)
- [Threat Procedure Library](docs/threat-procedure-library.md)
- [High-Assurance Documentation Standard](docs/high-assurance-documentation-standard.md)
- [Security Office Operating Doctrine](docs/security-office-operating-doctrine.md)
- [Distributed Leadership and Participant Empowerment Standard](docs/distributed-leadership-and-participant-empowerment-standard.md)
- [Document Control Index](docs/document-control-index.md)
- [BCDR Tabletop and Software Review Program](docs/bcdr-tabletop-and-software-review-program.md)
- [BCDR Planning and Response-Game Stakeholder Roster](docs/bcdr-planning-stakeholder-roster.md)
- [Foundation-First Security Program Response](docs/cio-foundation-first-security-program-response.md)
- [CIO Security Readiness Book - 2026-05-21](docs/cio-security-readiness-book-2026-05-21.md)
- [CIO Security Status Email Draft - 2026-05-21](docs/cio-security-status-email-draft-2026-05-21.md)
- [NIST CSF 2.0 Assessment and Alignment](docs/nist-csf-2-assessment-and-alignment.md)
- [NIST Control Implementation Register](docs/nist-control-implementation-register.md)
- [Security Documentation Gap Assessment](docs/security-documentation-gap-assessment.md)
- [Incident Management Policy](docs/incident-management-policy.md)
- [Cyber Risk Register and Risk Acceptance Standard](docs/cyber-risk-register-and-acceptance-standard.md)
- [Critical Service Register](docs/critical-service-register.md)
- [Backup, Restore, and Recovery Validation Standard](docs/backup-restore-recovery-validation-standard.md)
- [Security Evidence Handling Standard](docs/security-evidence-handling-standard.md)
- [Security Governance Charter](docs/security-governance-charter.md)
- [Identity and Access Control Standard](docs/identity-and-access-control-standard.md)
- [Logging, Monitoring, and Alerting Standard](docs/logging-monitoring-alerting-standard.md)
- [Vulnerability and Patch Management Standard](docs/vulnerability-and-patch-management-standard.md)
- [Azure Security Baseline and Hardening Standard](docs/azure-security-baseline-and-hardening-standard.md)
- [Secure Change and Configuration Management Standard](docs/secure-change-and-configuration-management-standard.md)
- [Incident Communications Plan](docs/incident-communications-plan.md)
- [Third-Party Dependency and Vendor Risk Standard](docs/third-party-dependency-and-vendor-risk-standard.md)
- [Data Classification and Handling Standard](docs/data-classification-and-handling-standard.md)
- [Secure SDLC and Integration Security Standard](docs/secure-sdlc-and-integration-security-standard.md)
- [After-Action and Corrective Action Standard](docs/after-action-and-corrective-action-standard.md)
- [Security Metrics and Leadership Reporting Standard](docs/security-metrics-and-leadership-reporting-standard.md)
- [Security Exception Standard](docs/security-exception-standard.md)
- [Security Training and Role-Based Exercise Plan](docs/security-training-and-role-based-exercise-plan.md)
- [Incident Response Protocols and Severity Model](docs/incident-response-protocols-and-severity-model.md)
- [Consequence-Based BCDR Tabletop Program](docs/consequence-based-bcdr-tabletop-program.md)
- [Security Maintenance Window Governance](docs/security-maintenance-window-governance.md)
- [Security Tool Review Register](docs/security-tool-review-register.md)
- [Azure Advisor Evidence Summary - 2026-05-20](docs/azure-advisor-evidence-2026-05-20.md)
- [Source Evidence Register - 2026-05-20](docs/source-evidence-register-2026-05-20.md)
- [Threat Hound Posture Snapshot and Control Crosswalk](docs/threat-hound-posture-snapshot-and-control-crosswalk.md)
- [Threat Hound Snapshot Gap Register Template](docs/threat-hound-snapshot-gap-register-template.md)
- [Compliance Control Book Intake Request](docs/compliance-control-book-intake-request.md)
- [Rules of Engagement Template](docs/rules-of-engagement-template.md)
- [Scenario Backlog](docs/scenario-backlog.md)
- [Exercise Intake Template](docs/exercise-intake-template.md)

## Documentation Quality Bar

This repo uses a high-assurance documentation model. That means GitHub is the sanitized control plane for policy, standards, evidence summaries, NIST mapping, decision records, and after-action work, while raw sensitive evidence remains in approved restricted systems.

Major documents should be evidence-bound, owner-backed, compartment-aware, mapped to control objectives, and usable under incident or BCDR pressure. Drafts must not be represented as approved policy until the accountable owners approve them.

The participation model is distributed leadership: every person brought into a tabletop, incident bridge, BCDR session, or control review should have a clear seat, authority lane, decision instrument, escalation path, and after-action ownership.

## Collaboration Model

| Role | Responsibility |
| --- | --- |
| Sponsor | Approves scope, risk acceptance, and business timing |
| White cell | Controls safety, legal/HR/privacy review, deconfliction, and stop/go decisions |
| Red cell | Designs authorized simulations and tests hypotheses within scope |
| Blue cell | Detects, triages, contains, and records response actions |
| Purple cell | Maps lessons learned to detections, workflow changes, and control improvements |
| Threat Hound operators | Create cases, collect approved evidence, track action proposals, and export reports |

## Repo Rules

- Keep scenarios non-destructive and explicitly authorized.
- Prefer canaries, test accounts, synthetic payloads, vendor simulation tooling, and read-only telemetry.
- Do not publish offensive payloads, credential-harvesting flows, malware, exploit chains, persistence instructions, or evasion procedures.
- Track every scenario to a business risk, control objective, expected telemetry, and after-action owner.
- Store live evidence in approved systems only; use sanitized references in Markdown.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution rules and the safety boundary. Community expectations are covered by the [Code of Conduct](CODE_OF_CONDUCT.md). Report security issues privately per [SECURITY.md](SECURITY.md).

## License

Documentation in this repository is licensed under MIT with an additional No-Claude use restriction; see [LICENSE](LICENSE). This is a source-available license, not an OSI-approved open-source license. Contributions are accepted under the same terms.


# BCDR Planning and Response-Game Stakeholder Roster

This roster is the starting point for the Organization's BCDR planning, cyber tabletop exercises, and response-game participation. It should be validated before scheduling live workshops because titles, authority, contact details, and delegates may change.

Evidence boundary: this document is based on a provided planning roster. It does not include email addresses, phone numbers, private contact data, privileged account names, raw system exports, or regulated data.

## Participation Model

| Group | Purpose | Initial involvement |
| --- | --- | --- |
| Executive and decision cell | Approve scope, business timing, risk acceptance, communications posture, and recovery tradeoffs | Required for kickoff and executive tabletop |
| White cell / exercise control | Facilitate the exercise, manage injects, track stop conditions, capture decisions, and keep the scenario bounded | Required for every tabletop and response game |
| Security operations and engineering | Triage security signals, define containment options, preserve evidence boundaries, and convert findings into action proposals | Required for all cyber scenarios |
| IT infrastructure and service desk | Handle endpoint, identity, access, telephony, virtual desktop, and user-impact decisions | Required for identity, ransomware, outage, and recovery scenarios |
| Application and integration owners | Explain system dependencies, recovery constraints, vendor paths, and degraded-mode operations | Required by scenario |
| Data, reporting, and development owners | Confirm data flows, migration dependencies, backup/export expectations, reporting impact, and custom application recovery | Required by scenario |
| PMO and transformation leads | Coordinate schedules, business stakeholder attendance, action tracking, and cross-project impacts | Required for planning cadence and after-action follow-through |

## Core Planning Invite

Use this smaller group to confirm scope, systems, decision authority, and the first tabletop sequence.

| Area | Participants | Reason to include |
| --- | --- | --- |
| Executive sponsorship | Executive Sponsor, Business Unit Sponsor | Scope approval, business prioritization, escalation, and recovery decision authority for CRM- and integration-heavy scenarios |
| Engagement and PMO | Engagement Lead, PMO Lead, Program Manager, Transformation PM | Cross-project coordination, scheduling, action tracking, and transformation-program impact |
| Security operations | Security Operations Lead, Security Analyst | Exercise design, security triage model, response-game control, evidence capture, and after-action findings |
| Security engineering | Security Engineer, Security Architect | Defensive architecture, containment options, logging, identity, and validation of remediation actions |
| IT infrastructure | IT Infrastructure Lead, Systems Administrator, Azure Engineer, Endpoint Engineer | Cloud platform, endpoint, identity, telephony, and recovery-path ownership |
| Service desk | Service Desk Lead, Service Desk Analyst | User-impact triage, identity reset flows, outage handling, communications intake, and degraded-mode support |
| CRM and integration platform | CRM Platform Lead, Integration Developer, QA Lead, Data Migration Lead | CRM, integration, QA, migration, and development recovery paths |
| Data and reporting | Data Platform Lead, Data Analyst, Reporting Analyst, Integration Developer | Data platform, benefits/EHR data, reports, onboarding/offboarding, and restore/export expectations |
| Custom applications | Application Architect, Application Developer | Custom application resilience, dependency mapping, and recovery strategy |

## Scenario-Specific Participant Map

| Scenario | Required participants | Optional or on-call participants |
| --- | --- | --- |
| CRM platform / integration platform outage or compromise | Executive Sponsor, Business Unit Sponsor, Engagement Lead, CRM Platform Lead, Integration Developer, QA Lead, Data Migration Lead, Security Operations Lead, Security Engineering Lead | CRM Developer, Pipeline Developer, CRM QA Analyst |
| Identity compromise and service desk pressure | Service Desk Lead, Service Desk Analyst, IT Infrastructure Lead, Azure Engineer, Security Operations Lead, Security Engineering Lead | Identity Administrator, open Service Desk role |
| Ransomware affecting endpoints, file access, and backups | IT Infrastructure Lead, Systems Administrator, Azure Engineer, Endpoint Engineer, Backup Administrator, Service Desk, Security Operations, Security Engineering | Transformation PMO, application owners for affected systems |
| Telephony platform outage during business-critical activity | Telephony Engineer, Telephony Business Analyst, IT Infrastructure Lead, Service Desk, Transformation PM, Security Operations | Telephony Vendor Contact, Project Manager, Communications Lead |
| Secondary CRM platform discovery and support continuity | CRM Support Analyst, Project Manager, Technical Architect, Implementation Specialist, Service Desk, Security Operations | Integration leads if cross-CRM dependencies are confirmed |
| Benefits/EHR platform and telephony transformation disruption | Transformation PM, Program Manager, Business Analyst, Benefits Platform Lead, Data Platform Lead, Service Desk | Business process owners for affected transformation efforts |
| Benefits/EHR platform, reporting, and data platform impact | Benefits/EHR Business Analyst, Data Platform Lead, Data Analyst, Reporting Analyst, Integration Developer, Security Operations | Benefits/EHR platform PM once assigned |
| Custom application suite outage | Application Architect, Application Developer, Security Operations, Security Engineering | Data and reporting owners if downstream reports or integrations are affected |
| AI initiatives, campaign platform, customer service platform, business-unit and partner integrations | Assigned PMs once confirmed, Business Unit Sponsor, PMO, Security Operations | Relevant application and business owners after workstream ownership is confirmed |

## Role Roster

Use this table to record the planning roster. Each row is a role pattern rather than a specific person; roles may repeat across work areas, and every placeholder should be resolved before the first workshop.

| Lead / reporting line | Participant | Role | Workstream | Status | Organization |
| --- | --- | --- | --- | --- | --- |
| Executive Sponsor | Executive Sponsor | Scope, prioritization, and recovery decisions | CRM platform program | Vendor | Vendor |
| Engagement Lead | Engagement Lead | Scheduling, action tracking, and stakeholder coordination | CRM platform program | Vendor | Vendor |
| Engagement Lead | User Story Development Lead | Requirements and user-story backlog | CRM platform program | Vendor | Vendor |
| Engagement Lead | Business Analyst | Business requirements and process mapping | CRM platform program | Vendor | Vendor |
| Engagement Lead | CRM Platform Lead | CRM configuration and platform ownership | CRM platform | Vendor | Vendor |
| Engagement Lead | Integration Developer | Integration build and interface support | Integration platform | Vendor | Vendor |
| Engagement Lead | Data Integration and Migration Analyst | Data migration and cutover support | Integration platform | Vendor | Vendor |
| Engagement Lead | Technical Design Lead | Solution design and dependency mapping | CRM platform program | Vendor | Vendor |
| Engagement Lead | CRM Development Lead | Development standards and code review | CRM platform | Vendor | Vendor |
| Engagement Lead | CRM QA Lead | Test strategy and release validation | CRM platform | Vendor | Vendor |
| Engagement Lead | CRM Developer | CRM customization and defect repair | CRM platform | Vendor | Vendor |
| Engagement Lead | Pipeline Developer | Data pipeline build and operation | Data platform | Vendor | Vendor |
| Service Desk Lead | Telephony Business Analyst | Telephony requirements and vendor coordination | Telephony platform | Vendor | Vendor |
| Service Desk Lead | Service Desk Analyst | Tier 1 triage, identity resets, and user communications | Service desk | Staff | the Organization |
| Service Desk Lead | Benefits/EHR Business Analyst | Benefits and clinical data requirements | Benefits/EHR platform | Vendor | Vendor |
| Service Desk Lead | CRM Support Analyst | Support queue and incident routing | Secondary CRM platform | Vendor | Vendor |
| Service Desk Lead | Project Manager | Discovery planning and status reporting | Secondary CRM platform | Vendor | Vendor |
| Service Desk Lead | Technical Architect | Platform assessment and target architecture | Secondary CRM platform | Vendor | Vendor |
| Service Desk Lead | Implementation Specialist | Configuration and rollout support | Secondary CRM platform | Vendor | Vendor |
| IT Infrastructure Lead | IT Engineer | Server, endpoint, and access administration | Infrastructure and telephony | Staff | the Organization |
| IT Infrastructure Lead | Associate Engineer | Project delivery support | Cloud platform projects | Staff | the Organization |
| IT Infrastructure Lead | Associate IT Engineer | Endpoint and user environment support | Cloud platform projects | Staff | the Organization |
| IT Infrastructure Lead | Azure Engineer | Cloud identity, networking, and virtual desktop support | Cloud platform projects | Staff | the Organization |
| IT Infrastructure Lead | Windows Systems Administrator | Windows server administration and patching | Windows server administration | Vendor | Vendor |
| IT Infrastructure Lead | Deployment Engineer | Rebrand and endpoint deployment | Rebrand program | Vendor | Vendor |
| IT Infrastructure Lead | Telephony Engineer | Telephony platform administration | Telephony platform | Vendor | Vendor |
| Transformation PMO Lead | Project Manager | Transformation workstream coordination | Benefits/EHR and telephony program | Vendor | Vendor |
| Transformation PMO Lead | Senior Project Manager | Program tracking and cross-project dependencies | Benefits/EHR and telephony program | Staff | the Organization |
| Security Operations Lead | Security Analyst | Detection triage and evidence capture | Security operations | Staff | the Organization |
| Security Operations Lead | Security Engineer | Containment design and remediation validation | Security engineering | Staff | the Organization |
| Data Governance Lead | Data Standards Analyst | Data standards and quality controls | Data standards | Vendor | Vendor |
| Service Desk Lead | Senior Service Desk Analyst | Escalation handling and shift leadership | Service desk | Staff | the Organization |
| Service Desk Lead | IT Business Analyst | Service desk metrics and process improvement | Service desk | Staff | the Organization |
| Data Platform Lead | Application Support Analyst | Benefits/EHR database support | Benefits/EHR platform | Staff | the Organization |
| Data Platform Lead | Associate Integration Engineer | Onboarding and offboarding integrations | Identity and data integration | Staff | the Organization |
| Data Platform Lead | Research and Development Manager | CRM and data platform architecture | Data platform | Staff | the Organization |
| Data Platform Lead | Data Analyst | Financial and quality-control reporting | Reporting | Staff | the Organization |
| Data Platform Lead | Developer | CRM, integration, and benefits platform development | Data platform | Staff | the Organization |
| Data Platform Lead | Associate Developer | Benefits platform integration and data platform setup | Data platform | Staff | the Organization |
| Application Development Lead | Senior Software Architect | Custom application design and resilience | Custom application suite | Staff | the Organization |
| Application Development Lead | Junior Software Developer | Custom application development and support | Custom application suite | Staff | the Organization |
| CRM Platform Lead | Junior Software Developer | CRM development and support | CRM platform | Staff | the Organization |

## Open Items To Confirm

- Confirm which participants hold decision authority versus observer or subject-matter-expert roles.
- Fill every open or placeholder role before the first workshop and confirm an alternate for each critical participant.
- Add contact paths, alternates, after-hours expectations, and escalation order in an approved non-public system.
- Add Legal, HR, Compliance/Privacy, Communications, Finance, Vendor Management, Cyber Insurance, and business-unit owners if they are not represented elsewhere.
- Confirm system ownership for backups, restore testing, export procedures, logging, vendor support, and RTO/RPO approvals.
- Confirm which systems require scenario-specific vendor participation or support escalation during exercises.
- Confirm data classification, retention, and privacy review requirements before roster details are shared outside the planning group.

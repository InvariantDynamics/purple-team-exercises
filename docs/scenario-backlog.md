# Purple-Team Scenario Backlog

This backlog tracks safe, authorized scenarios for the Organization's defensive validation. Each scenario should become a Threat Hound case or exercise packet before execution.

| Scenario | Threat area | Primary question | Simulation method | Required approvals |
| --- | --- | --- | --- | --- |
| Suspicious email reporting drill | BEC / email security | Do users report suspicious messages, and does triage route correctly? | Approved benign simulation message with tracking metadata only | Sponsor, security, communications |
| Vendor payment change tabletop | External fraud | Can the Organization detect and stop payment redirection attempts through workflow controls? | Tabletop injects and synthetic vendor records | Sponsor, finance, legal |
| Privileged access review drill | Insider threat | Are privileged accounts, stale roles, and unusual access paths visible? | Read-only identity and SaaS telemetry review | Security, IT, HR/privacy |
| DLP canary validation | DLP | Do DLP controls route synthetic sensitive files correctly? | Approved canary files and synthetic labels | Security, legal/privacy |
| Malware alert response game | Malware execution | Can the Organization triage, contain, and communicate around a confirmed endpoint alert? | Vendor test alert or tabletop inject, no malware | Security, IT, MSP/EDR vendor |
| OAuth app review | SaaS exposure | Are risky apps, broad scopes, and stale integrations visible? | Read-only Okta/SaaS inventory and approval workflow review | Security, IT |
| Help desk identity reset drill | Internal fraud / account compromise | Can the help desk resist unauthorized reset or access requests? | Scripted tabletop calls or ticket injects, no live credential resets | Sponsor, help desk, HR/legal |

## Status Fields

For each scenario packet, track:

- owner
- target date window
- status
- Threat Hound case ID
- data sources
- stop conditions
- expected telemetry
- findings owner
- retest date

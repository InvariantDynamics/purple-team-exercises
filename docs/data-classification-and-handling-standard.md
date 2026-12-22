# Data Classification and Handling Standard

This standard defines the initial data classification and handling model for security, BCDR, incident response, evidence handling, and system review.

## Data Classes

| Class | Description | Handling expectation |
| --- | --- | --- |
| Public | Approved for public release | Normal public handling |
| Internal | Business information not intended for public release | Store in approved business systems; avoid public sharing |
| Confidential | Sensitive business, customer, financial, HR, legal, or operational information | Access limited by business need; encrypt and monitor where feasible |
| Regulated | ePHI, privacy-regulated, contractual, or legally protected information | Legal/privacy controls, restricted access, special retention/notification handling |
| Privileged | Secrets, credentials, admin data, security tool data, privileged logs, incident raw evidence | Restricted systems only; never store in GitHub |

## Minimum Requirements

| Area | Standard |
| --- | --- |
| Ownership | Critical data sets need data owner and business owner |
| Classification | Systems and services must identify highest data class processed |
| Storage | Data must be stored in approved systems for its class |
| Transfer | Transfer methods must match data sensitivity |
| Evidence | Raw regulated, confidential, and privileged evidence must not be stored in GitHub |
| Retention | Retention must follow legal, privacy, business, and incident needs |
| Incident response | Data class influences severity and notification review |
| BCDR | Data class influences RTO/RPO, backup, restore, and reconciliation |

## NIST Alignment

| NIST CSF 2.0 | Purpose |
| --- | --- |
| PR.DS | Data security |
| GV.RM | Risk management |
| RS.AN | Data impact analysis |
| RS.CO | Communication and notification support |

Selected SP 800-53 Rev. 5 families: AC, MP, PT, SC, AU, IR.


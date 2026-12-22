# Secure SDLC and Integration Security Standard

This standard defines minimum security expectations for the Organization's custom applications, integration workflows, APIs, CI/CD, and software delivery.

## Objectives

- reduce application and integration risk
- protect secrets and tokens
- standardize code review and deployment controls
- support incident response and BCDR
- align custom development with NIST and enterprise governance

## Minimum Requirements

| Area | Standard |
| --- | --- |
| Source control | Code and IaC should live in governed repositories |
| Pull requests | Material changes require review |
| Branch protection | Production branches require protection and review |
| Secrets | Secrets must not be committed; use approved secret stores |
| Dependency review | Dependencies should be reviewed for known vulnerabilities |
| CI/CD | Pipelines should validate tests, linting, security checks, and deployment plans where feasible |
| API tokens | Tokens require owner, scope, rotation, monitoring, and revocation path |
| Logging | Apps and integrations must produce useful audit and incident logs |
| Data handling | Apps must identify data classes and retention expectations |
| BCDR | Critical apps need backup/export/redeploy/recovery path |
| Change control | Production deployment follows change/maintenance governance |

## Integration Review Questions

- What systems exchange data?
- What data class moves through the integration?
- Which identity, token, or service principal is used?
- Who owns the token or secret?
- How is failure detected?
- How is the integration disabled safely?
- What is the replay/reconciliation process?
- What logs exist for incident response?

## NIST Alignment

| NIST CSF 2.0 | Purpose |
| --- | --- |
| PR.PS | Platform security |
| PR.DS | Data security |
| GV.SC | Supply chain and software dependency risk |
| DE.CM | Monitoring |
| RS.MI | Integration containment |

Selected SP 800-53 Rev. 5 families: SA, SI, SC, AC, IA, AU, CM, SR.


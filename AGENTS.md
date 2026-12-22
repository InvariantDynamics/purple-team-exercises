# AGENTS.md

## Operating Model

This repository contains purple-team planning and defensive validation documents.

Agents must:

- Keep work bounded to authorized planning, simulation design, tabletop materials, and defensive validation.
- Preserve the safety boundary: no credential theft, malware, exploit chains, persistence, stealth, evasion, destructive activity, or real data exfiltration instructions.
- Prefer synthetic artifacts, canaries, test accounts, sanitized evidence references, and Threat Hound case IDs.
- Make changes as Markdown artifacts that security engineering, IT, leadership, and assessors can review.

## Documentation Rules

- State authorization assumptions explicitly.
- Include stop conditions for live exercises.
- Separate response procedures from simulation procedures.
- Mark evidence boundaries: synthetic, documented, tool-observed, live-validated, or restricted.
- Do not include secrets, raw mailbox bodies, raw endpoint exports, regulated data, private keys, or real customer data.

## Validation

Before completing a documentation change:

- Check Markdown links where practical.
- Search for accidental secrets or production data.
- Confirm the document does not provide operational abuse instructions beyond approved defensive simulation and validation.

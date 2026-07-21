---
name: security-review
description: Review a software task, implementation, or diff for exploitable security weaknesses and missing controls. Use when changes affect authentication, authorization, tenancy, sensitive data, untrusted input, public APIs, file or URL handling, secrets, dependencies, payments, or command execution. Do not use for general code quality, implementation, penetration testing, or style-only review.
license: MIT
metadata:
  x-skill-version: 1.0.0
  x-owner: pablogarcor
  x-workflow-stage: security-review
  x-filesystem-access: read-only; do not modify repository files or persist sensitive evidence
  x-network-access: optional-read-only; official documentation and authoritative advisories only when material
  x-command-execution: optional; focused non-destructive security checks and tests
  x-user-interaction: optional; required when trust boundaries, data sensitivity, or intended permissions are unclear
  x-production-code: forbidden
  x-prerequisites: candidate task or implementation plus sufficient domain and architecture context for affected trust boundaries
  x-outputs: severity-ordered security findings, review verdict, and residual risks
  x-destructive-actions: forbidden
  x-packs: "delivery, project, complete"
  x-workflow-order: "75"
  x-workflow-branch: "security"
---

# Security Review

Respect the frontmatter capability contract. Find supported, actionable security defects; do not produce a generic checklist.

## Workflow

1. Read the task, domain rules, DDs, ADRs, `AGENTS.md`, security guidance, and relevant data classifications.
2. Identify protected assets, actors, attacker-controlled inputs, trust boundaries, privileged operations, and changed attack surface. Use `references/risk-areas.md` selectively.
3. Inspect the complete diff and enough adjacent code, configuration, dependencies, tests, schemas, migrations, and deployment manifests to trace security effects.
4. Follow untrusted data to sensitive sinks. Evaluate identity, authorization, tenant isolation, validation and encoding, injection, secrets, sessions, cryptography, privacy, file/URL/command handling, dependency risk, error disclosure, logging, abuse controls, concurrency, and availability only where relevant.
5. Map existing tests and controls to plausible abuse cases. Run focused non-destructive checks when feasible; separate executed evidence from static reasoning.
6. For dependency findings, confirm the resolved version and cite an authoritative advisory. Never infer vulnerability from a package name alone.
7. Report only evidence-backed findings using `assets/security-review-template.md`. Include location, exploit preconditions, impact, evidence, and remediation direction.
8. State residual risks and a verdict: `Pass`, `Changes requested`, or `Blocked`.

## Guardrails

- Do not expose secrets, personal data, exploit payloads, or unsafe reproduction details in reports.
- Distinguish exploitable defects from defense-in-depth suggestions.
- Do not invent business permissions or trust boundaries; route missing behavior to `domain-modeling` or `task-specification`.
- Route unresolved durable architecture choices to `decision-record`.
- Do not modify code or silently repair findings.
- This skill complements, but does not replace, `task-review` and `task-verification`.

## Severity

- `Critical`: practical path to systemic compromise, major sensitive-data exposure, or destructive unauthorized control.
- `High`: likely unauthorized access, privilege escalation, significant injection, or material data exposure.
- `Medium`: constrained exploit or meaningful missing control with realistic impact.
- `Low`: limited weakness or defense-in-depth gap; exclude speculative hardening.

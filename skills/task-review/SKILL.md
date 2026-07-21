---
name: task-review
description: Review a software implementation or diff against its Ready task, domain model, decisions, repository rules, and test obligations. Use for code review, pull-request review, or pre-merge risk assessment. Do not use to implement the task, redefine product behavior, or provide a style-only review.
license: MIT
metadata:
  x-skill-version: 1.2.0
  x-owner: pablogarcor
  x-workflow-stage: review
  x-filesystem-access: read-only; do not modify repository files
  x-network-access: optional-read-only; authoritative references only when material
  x-command-execution: optional; focused checks and static inspection
  x-user-interaction: optional; required only for missing requirements or evidence
  x-production-code: forbidden
  x-prerequisites: candidate implementation plus task or stated review contract
  x-outputs: severity-ordered findings and review verdict
  x-destructive-actions: forbidden
  x-packs: "delivery, project, complete"
  x-workflow-order: "70"
  x-workflow-branch: "review"
---


# Task Review

Respect the frontmatter capability contract; do not exceed its declared access or side effects.

Find actionable defects and missing evidence. Review behavior before style.

## Workflow

1. Read the task, referenced domain documents, DDs, ADRs, `AGENTS.md`, and repository rules.
2. Inspect the complete diff plus enough surrounding code, tests, schemas, and interfaces to understand its effects.
3. Derive a review checklist from acceptance criteria, invariants, non-goals, and compatibility requirements.
4. Evaluate correctness, error paths, permissions, data integrity, concurrency/idempotency, integrations, security, operability, and maintainability where relevant.
5. Map tests to acceptance criteria. Identify false-positive tests, missing regression coverage, brittle assertions, and untested boundaries.
6. Run focused checks when feasible; distinguish executed evidence from static reasoning.
7. Report only supported findings using `assets/review-template.md`, ordered by severity. Include exact location, impact, evidence, and a concrete remediation direction.
8. State remaining questions and a verdict: `Approve`, `Changes requested`, or `Blocked`.

## Guardrails

- Do not invent requirements or treat personal style preferences as defects.
- Do not approve solely because tests pass.
- Do not assume unchanged files are harmless when the diff changes their contracts.
- Do not modify code unless the user explicitly requests fixes after the review.
- If the task or domain is insufficient, mark the review blocked and route to the appropriate specification skill.

## Severity

- `Critical`: severe security, data-loss, or system-wide failure risk.
- `High`: acceptance criteria fail or a likely production regression exists.
- `Medium`: meaningful edge-case, reliability, or maintainability defect.
- `Low`: limited issue worth fixing; exclude cosmetic preferences.

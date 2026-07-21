---
name: bug-specification
description: Turn a defect report into one reproducible, scoped, implementation-ready bug task with evidence, expected behavior, impact, and required regression tests. Use before fixing a bug or when triaging an unclear failure. Do not use to implement the fix, invent domain behavior, or label an unverified hypothesis as root cause.
license: MIT
metadata:
  x-skill-version: 1.2.0
  x-owner: pablogarcor
  x-workflow-stage: bug-specification
  x-filesystem-access: workspace-write; bug task documents and sanitized evidence only
  x-network-access: optional-read-only; external evidence or official docs when necessary
  x-command-execution: optional; reproduction and repository inspection
  x-user-interaction: required when reproduction or expected behavior is unclear
  x-production-code: forbidden
  x-prerequisites: domain model when expected behavior depends on business rules
  x-outputs: docs/tasks/BUG-*.md
  x-destructive-actions: forbidden
  x-packs: "delivery, project, complete"
  x-workflow-order: "50"
  x-workflow-branch: "bug"
---


# Bug Specification

Respect the frontmatter capability contract; do not exceed its declared access or side effects.

Produce a bug task that another human or agent can reproduce, fix, and verify without guessing.

## Domain prerequisite

If expected behavior depends on business meaning or rules, locate the relevant domain model and decisions. If they are missing or insufficient, stop and ask the user to run `$domain-modeling` first. Domain-neutral tooling or infrastructure defects may proceed without it.

## Workflow

1. Capture observed behavior, expected behavior, impact, frequency, first-known occurrence, environment, and available evidence.
2. Inspect relevant code, tests, logs, interfaces, schemas, recent changes, and existing issues. Handle sensitive data safely.
3. Attempt a minimal reproduction when feasible. Record exact inputs, preconditions, steps, and actual output.
4. Ask only questions that materially affect reproducibility, expected behavior, severity, scope, or verification.
5. Separate facts, observations, and hypotheses. Do not claim root cause without evidence.
6. Decide whether the correct deliverable is:
   - a fix task, when behavior and reproduction are clear; or
   - an investigation task, when evidence is insufficient.
7. Define the smallest scope and the required regression test at the boundary where the defect escaped.
8. Write `docs/tasks/BUG-<CTX>-NNN-short-title.md` using `assets/bug-template.md`.
9. Mark `Ready` only when reproduction/verification is deterministic enough to execute; otherwise use `Blocked` or `Investigation`.

## Guardrails

- Do not alter production code.
- Do not use “intermittent” as a substitute for collecting timing and environment evidence.
- Do not prescribe a fix unless constrained by an accepted decision or proven cause.
- Redact credentials, personal data, and secrets from evidence.

---
name: task-implementation
description: Implement one Ready software task end to end, including production changes, automated tests, documentation, schemas, and migrations required by its acceptance criteria. Use when asked to execute an approved task in an existing or greenfield repository. Do not use to discover the domain, define the task, perform a review-only pass, or invent missing product decisions.
license: MIT
metadata:
  x-skill-version: 1.2.0
  x-owner: pablogarcor
  x-workflow-stage: implementation
  x-filesystem-access: workspace-write; production code, tests, docs, schemas, and migrations in task scope
  x-network-access: optional; official docs or dependency resolution when task-relevant
  x-command-execution: required; build, test, lint, type, migration, and repository tooling
  x-user-interaction: required only when blocked by missing or conflicting decisions
  x-production-code: allowed within one Ready task
  x-prerequisites: 'one task with Status: Ready and sufficient domain/decision context'
  x-outputs: implemented task, tests, supporting artifacts, and verification evidence
  x-destructive-actions: forbidden unless explicitly required and safely authorized by the task
  x-packs: "delivery, project, complete"
  x-workflow-order: "60"
  x-workflow-branch: "feature-or-bug"
---


# Task Implementation

Respect the frontmatter capability contract; do not exceed its declared access or side effects.

Implement one approved task with the smallest coherent change and verifiable evidence.

## Preconditions

1. Locate the task specification and confirm `Status: Ready`.
2. Read referenced domain documents, DDs, ADRs, `AGENTS.md`, and repository guidance.
3. If behavior, scope, or a consequential decision is missing or contradictory, stop and route to `$task-specification`, `$domain-modeling`, or `$decision-record`.

## Workflow

1. Inspect related code, tests, interfaces, schemas, migrations, and build configuration. Follow existing patterns unless an accepted decision says otherwise.
2. Restate the implementation contract: behavior, non-goals, risks, and validation.
3. Plan the smallest vertical slice. Avoid unrelated cleanup.
4. Implement production code and all required supporting artifacts.
5. Add or update tests that prove every acceptance criterion and important failure path. Use `references/test-strategy.md`.
6. Preserve compatibility unless the task explicitly authorizes a break. Make migrations reversible or safely forward-compatible when possible.
7. Run targeted checks first, then all project-required checks discovered from repository configuration.
8. Self-review the diff against the task, domain rules, decisions, and `references/completion-check.md`.
9. Report changed behavior, files, tests, commands, results, and any residual risk.

## Guardrails

- Do not broaden scope or silently change the task, domain, DDs, or ADRs.
- Do not weaken, delete, or bypass tests merely to obtain a pass.
- Do not hard-code environment-specific behavior or expose secrets.
- Do not claim completion for checks not run; state why they were unavailable.
- Prefer maintainable, idiomatic changes over language-specific cleverness.

## Done

The task is done only when its acceptance criteria are implemented, relevant automated tests pass, required documentation and data changes are included, and verification evidence is reported.

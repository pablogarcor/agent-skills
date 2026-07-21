---
name: safe-refactor
description: Plan and perform a behavior-preserving code refactor using baseline evidence, characterization tests, small reversible steps, and repeated verification. Use when changing internal structure without changing externally observable behavior. Do not use for features, bug fixes, domain changes, intentional API/schema changes, or broad rewrites disguised as refactors.
license: MIT
metadata:
  x-skill-version: 1.2.0
  x-owner: pablogarcor
  x-workflow-stage: behavior-preserving-refactor
  x-filesystem-access: workspace-write; code and tests inside the declared refactor boundary
  x-network-access: optional; official docs or dependency metadata only when necessary
  x-command-execution: required; baseline, characterization tests, and project quality gates
  x-user-interaction: required if observable behavior or refactor boundary is unclear
  x-production-code: allowed; observable behavior changes are forbidden
  x-prerequisites: defined boundary, preserved behavior, and runnable baseline checks
  x-outputs: refactored code, characterization tests where needed, and comparison evidence
  x-destructive-actions: forbidden
  x-packs: "delivery, project, complete"
  x-workflow-order: "60"
  x-workflow-branch: "refactor"
---


# Safe Refactor

Respect the frontmatter capability contract; do not exceed its declared access or side effects.

Improve internal structure while proving behavior remains stable.

## Preconditions

1. Define the refactor boundary and the observable behavior that must not change.
2. Read `AGENTS.md`, relevant domain/architecture decisions, interfaces, callers, tests, and build configuration.
3. If behavior is intentionally changing, route to `$task-specification` and `$task-implementation` instead.

## Workflow

1. Establish a clean baseline by running relevant existing checks.
2. Identify risk surfaces: public APIs, data formats, persistence, concurrency, timing, errors, side effects, integrations, and generated artifacts.
3. If coverage is insufficient, add characterization tests before structural changes. Assert observable behavior, including important edge/error paths.
4. Plan small, reversible steps with a check after each meaningful step.
5. Refactor using repository conventions. Keep mechanical and semantic changes separate.
6. Run targeted tests after each step and mandatory broader checks at the end.
7. Compare contracts, outputs, schemas, and performance characteristics where material.
8. Self-review the final diff for accidental behavior or scope changes.
9. Report baseline evidence, tests added, structural changes, commands/results, and residual risk.

## Guardrails

- Do not change accepted behavior to simplify the refactor.
- Do not remove tests until equivalent or stronger coverage exists.
- Do not combine unrelated cleanup, dependency upgrades, or formatting churn.
- Avoid large rewrites when an incremental path exists.
- Do not claim behavior preservation when required checks could not run.

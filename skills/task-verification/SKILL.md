---
name: task-verification
description: Independently verify a completed software task by executing repository-defined checks and acceptance scenarios, then produce auditable pass, fail, or blocked evidence. Use after implementation or review and before merge or release. Do not use to implement features, redefine requirements, or substitute static review for execution.
license: MIT
metadata:
  x-skill-version: 1.2.0
  x-owner: pablogarcor
  x-workflow-stage: verification
  x-filesystem-access: read-only for source; temporary build/test artifacts permitted
  x-network-access: optional; only when repository-defined verification requires it
  x-command-execution: required; acceptance scenarios and repository quality gates
  x-user-interaction: optional; required only for environment or requirement blockers
  x-production-code: forbidden
  x-prerequisites: task specification and candidate implementation
  x-outputs: auditable Passed, Failed, or Blocked verification evidence
  x-destructive-actions: forbidden
  x-packs: "delivery, project, complete"
  x-workflow-order: "80"
  x-workflow-branch: "verification"
---


# Task Verification

Respect the frontmatter capability contract; do not exceed its declared access or side effects.

Verify outcomes independently and report evidence without repairing production code.

## Preconditions

- A task specification and candidate implementation exist.
- If expected behavior is undocumented or contradictory, stop and route to `$task-specification` or `$domain-modeling`.

## Workflow

1. Read the task, domain rules, decisions, review findings, `AGENTS.md`, and repository configuration.
2. Build a verification matrix mapping every acceptance criterion and material risk to an automated test, command, inspection, or manual scenario.
3. Discover actual setup and validation commands from project files; never guess commands from language alone.
4. Establish the environment and record relevant versions/configuration without exposing secrets.
5. Run the smallest relevant checks, then mandatory broader checks: tests, lint/static analysis, type checks, build/package, migrations, generated artifacts, or contract checks as applicable.
6. Execute acceptance and regression scenarios at the correct system boundary. Check failure paths, permissions, data effects, and compatibility where relevant.
7. Re-run suspicious failures to distinguish deterministic failures from flakiness; never hide flaky results.
8. Produce `assets/verification-template.md`. Mark `Passed` only when all required evidence passes.

## Guardrails

- Do not change production code or weaken tests during verification.
- Temporary probes must not remain in the repository.
- A missing test for a critical criterion is a failed or blocked verification, not an assumed pass.
- Do not claim a command passed unless its successful result was observed.
- Separate environment/tooling blockers from product failures.

---
name: project-guidelines
description: Create or update concise AGENTS.md guidance for coding agents from verified repository commands, conventions, architecture boundaries, testing rules, and safety constraints. Use when onboarding agents or standardizing repository-specific execution. Do not use to document the business domain, replace human README content, or invent project policies.
license: MIT
metadata:
  x-skill-version: 1.2.0
  x-owner: pablogarcor
  x-workflow-stage: repository-guidance
  x-filesystem-access: workspace-write; AGENTS.md files only
  x-network-access: none by default
  x-command-execution: required; inspect and validate repository commands
  x-user-interaction: optional; required for policies not derivable from evidence
  x-production-code: forbidden
  x-prerequisites: repository read access
  x-outputs: root or scoped AGENTS.md
  x-destructive-actions: forbidden
  x-packs: "delivery, project, complete"
  x-workflow-order: "20"
  x-workflow-branch: "setup"
---


# Project Guidelines

Respect the frontmatter capability contract; do not exceed its declared access or side effects.

Create practical agent instructions grounded in the repository.

## Workflow

1. Find all existing `AGENTS.md` files and determine their scopes. Preserve valid instructions and resolve conflicts explicitly.
2. Inspect README/contribution docs, manifests, build configuration, CI, test configuration, architecture/domain docs, generated files, and security guidance.
3. Extract verified setup, run, test, lint, type, build, migration, formatting, and generation commands with their actual working directories.
4. Identify repository structure, ownership boundaries, accepted patterns, protected/generated areas, compatibility policy, and definition of done.
5. Ask only for policies that cannot be derived safely, such as required review gates or prohibited operations.
6. Create or update the root `AGENTS.md` using `assets/agents-template.md`. Add nested files only where a subtree has genuinely different instructions.
7. Remove duplication, vague advice, stale commands, and language-generic platitudes.
8. Validate every path and command referenced. Keep the document short enough to load on every relevant agent run.

## Guardrails

- Do not place domain rules in `AGENTS.md`; link to `docs/domain`.
- Do not include secrets, credentials, personal machine paths, or transient state.
- Do not prescribe a tool or convention unsupported by repository evidence or explicit user policy.
- Do not duplicate large sections of README or architecture documents.
- Prefer imperative, testable instructions over aspirational prose.

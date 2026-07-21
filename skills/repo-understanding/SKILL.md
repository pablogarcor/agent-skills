---
name: repo-understanding
description: Inspect a software repository and create or update a concise, evidence-based technical map of its structure, runtime paths, interfaces, data, tests, tooling, and operational commands. Use for onboarding, planning, or reducing repeated repository discovery. Do not use to redesign architecture, infer business truth from code, or implement changes.
license: MIT
metadata:
  x-skill-version: 1.2.1
  x-owner: pablogarcor
  x-workflow-stage: repository-discovery
  x-filesystem-access: workspace-write; repository map documentation only
  x-network-access: none by default
  x-command-execution: required; read-only repository inspection
  x-user-interaction: optional; ask only for unresolved repository facts
  x-production-code: forbidden
  x-prerequisites: repository read access
  x-outputs: docs/engineering/repository-map.md
  x-destructive-actions: forbidden
  x-packs: "delivery, project, complete"
  x-workflow-order: "10"
  x-workflow-branch: "setup"
---


# Repository Understanding

Respect the frontmatter capability contract; do not exceed its declared access or side effects.

Document how the repository currently works, not how it should work.

## Workflow

1. Read existing `AGENTS.md`, README files, domain/architecture docs, manifests, build files, CI, deployment configuration, and repository layout.
2. Identify actual setup, run, test, lint, type, build, migration, and generation commands from configuration. Do not infer them from language alone.
3. Trace primary entry points and representative runtime flows through modules, interfaces, persistence, messaging, and external integrations.
4. Map test locations and levels, generated code, schemas, migrations, configuration, secrets boundaries, and ownership conventions.
5. Distinguish observed facts from inferences and unresolved questions. Cite file paths and symbols as evidence.
6. Relate technical modules to documented bounded contexts only when explicit domain documentation supports the mapping.
7. Create or update `docs/engineering/repository-map.md` using `assets/repository-map-template.md`. Keep it navigational and concise.
8. Validate links, paths, and commands against the repository before finishing.

## Guardrails

- Do not treat directory, service, table, or class boundaries as bounded contexts by default.
- Do not propose refactors or architecture changes unless separately requested.
- Do not copy large code blocks or restate the README.
- Do not publish secrets or sensitive configuration values.
- Mark stale or conflicting documentation instead of silently choosing one source.

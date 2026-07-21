---
name: decision-record
description: Create, review, accept, reject, or supersede durable Domain Decision Records and Architecture Decision Records. Use when a consequential business or technical choice has viable alternatives, broad impact, or long-lived consequences. Do not use for routine implementation details, temporary notes, or decisions already fixed by an accepted record.
license: MIT
metadata:
  x-skill-version: 1.2.1
  x-owner: pablogarcor
  x-workflow-stage: decision-management
  x-filesystem-access: workspace-write; DD/ADR records and focused indexes only
  x-network-access: optional-read-only; evidence and official documentation only
  x-command-execution: optional; repository and history inspection only
  x-user-interaction: required for acceptance or rejection
  x-production-code: forbidden
  x-prerequisites: decision context, viable alternatives, and responsible authority
  x-outputs: docs/domain/decisions/DD-*.md or docs/architecture/decisions/ADR-*.md
  x-destructive-actions: forbidden; supersede instead of rewriting history
  x-packs: "ddd, delivery, project, complete"
  x-workflow-order: "40"
  x-workflow-branch: "cross-cutting"
---


# Decision Record

Respect the frontmatter capability contract; do not exceed its declared access or side effects.

Preserve why a consequential choice was made without turning every choice into a record.

## Classify

- Use `DD` for business meaning, rules, ownership, lifecycle, or bounded-context boundaries.
- Use `ADR` for technical structure, technology, persistence, integration, deployment, or cross-cutting engineering policy.
- If both are involved, record the domain decision first, then an ADR that implements it.

## Workflow

1. Search existing domain and architecture decisions for duplicates, conflicts, or superseded records.
2. Gather the context, decision drivers, constraints, affected scope, and authoritative sources.
3. Describe viable alternatives, including maintaining the status quo. Compare consequences and reversibility without manufacturing false options.
4. Ask the responsible user/stakeholder to choose when authority is required. You may recommend an option with reasons.
5. Create a `Proposed` record from the matching template. Mark `Accepted` only after explicit approval.
6. Link affected rules, contexts, tasks, interfaces, and prior decisions.
7. When changing an accepted decision, create a new record and mark the old one `Superseded`; never rewrite history silently.
8. Update indexes or related documents with focused links, not duplicated prose.

## Storage

- Domain: `docs/domain/decisions/DD-NNN-short-title.md`
- Architecture: `docs/architecture/decisions/ADR-NNN-short-title.md`

## Guardrails

- Do not use an ADR to decide business truth.
- Do not mark unresolved brainstorming as accepted.
- Do not record trivial, local, easily reversible implementation details.
- State unknowns and dissent explicitly.

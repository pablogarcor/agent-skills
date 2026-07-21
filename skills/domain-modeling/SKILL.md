---
name: domain-modeling
description: Discover, validate, and document a software product domain with DDD using stakeholder questions, existing documents, and optional code. Use for greenfield domain discovery or for reviewing/updating domain documentation. Do not use to specify implementation tasks or write production code.
license: MIT
metadata:
  x-skill-version: 1.2.2
  x-owner: pablogarcor
  x-workflow-stage: domain-discovery
  x-filesystem-access: workspace-write; docs/domain and domain decision records only
  x-network-access: optional-read-only; authoritative external sources only when useful
  x-command-execution: optional; repository inspection only
  x-user-interaction: required for question pass and material ambiguities
  x-production-code: forbidden
  x-prerequisites: none; code is optional
  x-outputs: docs/domain/*.md and docs/domain/decisions/DD-*.md
  x-destructive-actions: forbidden
  x-packs: "ddd, project, complete"
  x-workflow-order: "30"
  x-workflow-branch: "domain"
---


# Domain Modeling

Respect the frontmatter capability contract; do not exceed its declared access or side effects.

Create or update a concise, evidence-based domain model. Code is optional; stakeholder questions are part of modeling, not a second-pass activity.

## Workflow

1. Inspect existing `docs/domain`, decision records, documentation, and—if present—relevant code, schemas, APIs, events, and tests.
2. State the sources found, whether this is greenfield or an existing system, and what each source can and cannot prove.
3. Build a provisional understanding; extract assumptions, conflicts, missing rules, and choices that need stakeholder confirmation. Never treat code or stale docs as complete business truth.
4. Run a question pass before writing normative domain docs. Ask the smallest useful set of concrete questions needed to confirm meaning, rules, exceptions, ownership, boundaries, integrations, and conflicts.
5. Prioritize blockers, but include important non-blocking uncertainties that would otherwise become `inferred` or `proposed` claims. If no material questions remain, say so explicitly and cite the confirming sources.
6. Cover: purpose and scope, actors, capabilities and flows, ubiquitous language, rules/invariants/exceptions, lifecycle/events, ownership and boundaries, integrations, and unresolved conflicts.
7. Classify claims as `confirmed`, `observed`, `inferred`, `proposed`, or `unresolved`. Confirm inferred/proposed claims before making them normative.
8. Model strategic DDD first. Add tactical patterns only when supported and useful; do not force aggregates, services, or events.
9. Write/update the artifacts defined in `assets/domain-documents.md`. Preserve valid content and make focused edits.
10. Record durable business choices as Domain Decision Records. Use `references/decisions.md`.
11. Finish only when critical ambiguities are resolved or explicitly listed in `open-questions.md`.

## Interview behavior

- If no code or documents exist, begin with the product purpose, users, and main business outcome.
- If code or documents exist, use them to form better questions; do not skip the question pass because evidence is available.
- Do not defer known questions to a later invocation. Ask them before finalizing the model, or record unanswered ones in `open-questions.md`.
- Group questions by topic and mark which are blocking for `confirmed` domain rules.
- Prefer questions tied to a concrete scenario or ambiguity.
- Ask about exceptions and forbidden transitions, not only the happy path.
- When stakeholder statements conflict with code or documentation, show the conflict and ask which source is authoritative.
- Do not invent answers to keep the workflow moving.

## Guardrails

- Do not infer bounded contexts from folders, services, or database tables alone.
- Do not merge terms that differ by context.
- Do not create implementation tasks or modify production code.
- Do not silently change an accepted decision; create a superseding record.
- Keep documents concise and link to detailed sources instead of copying them.

## Output

Create the smallest useful set under `docs/domain/`. Always produce overview, language, model, and open questions. Add decisions only when a real choice exists. Do not hide unresolved questions outside `open-questions.md`.

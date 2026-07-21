---
name: task-specification
description: Define one implementation-ready, testable software task from a requested product change using the repository's documented domain model, decisions, and optional existing code. Use to clarify and document work before implementation. Do not use when relevant domain documentation is missing, for broad domain discovery, or to implement the task.
license: MIT
metadata:
  x-skill-version: 1.2.1
  x-owner: pablogarcor
  x-workflow-stage: task-specification
  x-filesystem-access: workspace-write; task documents and proposed decision records only
  x-network-access: optional-read-only; authoritative technical sources when necessary
  x-command-execution: optional; repository inspection only
  x-user-interaction: required when behavior, scope, or validation is ambiguous
  x-production-code: forbidden
  x-prerequisites: sufficient relevant domain model; accepted decisions where required
  x-outputs: docs/tasks/TASK-*.md
  x-destructive-actions: forbidden
  x-packs: "ddd, project, complete"
  x-workflow-order: "50"
  x-workflow-branch: "feature"
---


# Task Specification

Respect the frontmatter capability contract; do not exceed its declared access or side effects.

Produce one focused task grounded in an existing domain model. Do not implement it.

## Hard prerequisite

1. Locate relevant files under `docs/domain/`, including the language, model/rules, boundaries, open questions, and Domain Decisions.
2. Verify they describe the requested capability and affected bounded context well enough to determine correct behavior.
3. If the relevant model is absent, contradictory, or too incomplete, stop. Do not draft the task or guess acceptance criteria. Tell the user to run `$domain-modeling` first and give a focused prompt, for example:

```text
Use $domain-modeling to model {capability/context}, resolving {missing facts}, before specifying this task.
```

For purely technical, domain-neutral maintenance, use a technical planning skill instead.

## Workflow

1. Read the request and relevant domain documents, DDs, ADRs, existing tasks, and—if code exists—related code, tests, APIs, schemas, and events.
2. Identify the bounded context, capability, rules, terms, decisions, and current behavior involved.
3. Detect conflicts or missing behavior. Ask only concrete questions that materially affect scope, behavior, validation, permissions, errors, data, integrations, or compatibility.
4. If the request changes domain meaning, rules, or boundaries, stop and require `$domain-modeling` to update/approve the model first.
5. If a consequential technical choice is unresolved, compare viable options and create a `Proposed` ADR only after the user chooses; keep the task blocked until the decision is accepted.
6. Define the smallest independently valuable and verifiable slice. If the request is too large, propose slices and specify only the selected one.
7. Write `docs/tasks/TASK-{CTX}-NNN-short-title.md` using `assets/task-template.md`.
8. Run the checks in `references/quality-check.md`. Mark `Ready` only when none fail.

## Guardrails

- Domain documents and accepted decisions override implementation guesses.
- Code describes current behavior, not necessarily desired behavior.
- Do not silently alter domain docs, DDs, or ADRs.
- Keep implementation guidance optional and non-binding unless constrained by an accepted ADR.
- Do not use vague acceptance criteria such as “works correctly”.
- Do not modify production code.

## Output

Create one task file. Use `Draft` while clarifying, `Blocked` for unresolved decisions/dependencies, and `Ready` only when a human or agent can execute and verify it without inventing product behavior.

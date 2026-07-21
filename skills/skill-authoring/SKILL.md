---
name: skill-authoring
description: Create one new Agent Skill for a concrete recurring workflow, including concise instructions, capability metadata, routing evals, validation, catalog updates, and optional packaging. Use when explicitly asked to add a new reusable skill. Do not use to edit an existing skill, perform the target workflow, or create overlapping skills.
license: MIT
metadata:
  x-skill-version: 1.0.1
  x-owner: pablogarcor
  x-packs: "skill-development, complete"
  x-workflow-stage: skill-authoring
  x-workflow-order: "10"
  x-workflow-branch: meta
  x-filesystem-access: "workspace-write; one new skill plus related catalog, eval, manifest, and package files"
  x-network-access: "optional-read-only; current official Agent Skills or client documentation when material"
  x-command-execution: "required; validation, eval, and packaging commands only"
  x-user-interaction: "required when triggers, outputs, side effects, or examples are missing"
  x-production-code: forbidden
  x-prerequisites: "a concrete recurring workflow, two positive examples, and one adjacent non-trigger"
  x-outputs: "one self-contained skill, routing evals, validation evidence, and catalog updates"
  x-destructive-actions: forbidden
---

# Skill Authoring

Respect the frontmatter capability contract. Create exactly one focused skill.

## Preconditions

- Inspect repository standards and existing skills first.
- Require a concrete recurring workflow, two realistic positive prompts, and one adjacent prompt that must not trigger. Ask only for missing material facts.
- If an existing skill already owns the job, stop and recommend `$skill-maintenance` or reuse.

## Workflow

1. Define the contract: single job, triggers, non-triggers, inputs, outputs, side effects, blockers, and required capabilities.
2. Prefer instruction-only. Add `references/` for detailed knowledge, `assets/` for reusable output templates, and `scripts/` only when deterministic execution or external tooling is necessary.
3. Create a kebab-case directory and concise `SKILL.md`. Front-load the use case and boundaries in `description`; write imperative steps with explicit inputs and outputs.
4. Add the repository capability metadata. Do not add runtime-specific tool names unless the target client and schema are confirmed.
5. Add `agents/openai.yaml` only when invocation policy, UI metadata, or declared dependencies add value.
6. Add routing evals for explicit, implicit, contextual, and negative invocation. Add deterministic outcome checks when files or commands are expected.
7. Validate frontmatter, directory/name agreement, referenced paths, size, side effects, eval coverage, and package contents using `references/authoring-checklist.md`.
8. Update the catalog, packs, manifest, and changelog. Package only when requested.

## Guardrails

- Do not edit an existing skill; route to `$skill-maintenance`.
- Do not combine unrelated workflows or create multiple skills unless explicitly requested.
- Do not duplicate instructions across `SKILL.md` and references.
- Do not create scripts merely to appear deterministic.
- Do not modify this skill itself unless it is the explicit target of `$skill-maintenance`.

Use `assets/skill-template.md` as a starting point, not as mandatory prose.

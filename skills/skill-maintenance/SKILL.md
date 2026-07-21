---
name: skill-maintenance
description: Audit and update one existing Agent Skill from a concrete defect, feedback item, standard change, or measured efficiency problem while preserving routing and compatibility. Use when explicitly asked to revise, fix, version, or evaluate an existing skill. Do not use to create a new skill or perform the skill's target workflow.
license: MIT
metadata:
  x-skill-version: 1.0.0
  x-owner: pablogarcor
  x-packs: "skill-development, complete"
  x-workflow-stage: skill-maintenance
  x-workflow-order: "20"
  x-workflow-branch: meta
  x-filesystem-access: "workspace-write; one target skill plus related eval, catalog, manifest, changelog, and package files"
  x-network-access: "optional-read-only; current official standards or dependency documentation when material"
  x-command-execution: "required; baseline, validation, eval, diff, and packaging commands"
  x-user-interaction: "required for contract-breaking changes or unclear intended behavior"
  x-production-code: forbidden
  x-prerequisites: "one existing skill and a concrete reason for change"
  x-outputs: "minimal versioned skill update, regression evals, evidence, and changelog entry"
  x-destructive-actions: "forbidden; preserve history and compatibility unless explicitly approved"
---

# Skill Maintenance

Respect the frontmatter capability contract. Update one target skill with the smallest justified change.

## Preconditions

- Identify the exact target skill and concrete reason: routing miss/false positive, behavior defect, user feedback, standard change, compatibility need, or measured token/latency issue.
- If the requested workflow does not yet exist, stop and route to `$skill-authoring`.

## Workflow

1. Read the target `SKILL.md`, resources, metadata, evals, pack membership, manifest, and relevant history.
2. Reproduce or describe the current behavior. Add a regression eval before editing when feasible.
3. State the contract affected: trigger, boundary, input, output, side effect, dependency, or internal instruction.
4. Classify the version change using `references/versioning.md`; obtain explicit approval before a breaking major change.
5. Apply the minimum coherent diff. Preserve unrelated wording, routing scope, outputs, and compatibility.
6. Update references, assets, scripts, metadata, evals, manifests, packs, and docs only where the change requires it.
7. Run routing and behavior evals plus deterministic validation. Compare before/after behavior and token footprint when optimization is claimed.
8. Update version and changelog only after successful validation. Repackage affected artifacts and report evidence with `assets/change-report.md`.

## Guardrails

- Do not rewrite a skill without an observable reason.
- Do not modify unrelated skills unless an explicitly approved shared-standard migration requires it.
- Do not weaken evals or broaden routing merely to make one prompt pass.
- Do not silently change required outputs, side effects, permissions, or invocation policy.
- Do not modify this skill itself unless explicitly named as the target.

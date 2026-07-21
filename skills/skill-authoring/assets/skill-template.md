---
name: "{kebab-case-name}"
description: "{Front-loaded use case}. Use when {triggers}. Do not use when {boundaries}."
license: MIT
metadata:
  x-skill-version: 1.0.0
  x-owner: pablogarcor
  x-packs: "{pack names}"
  x-workflow-stage: "{stage}"
  x-workflow-order: "{number}"
  x-workflow-branch: "{branch}"
  x-filesystem-access: "{scope}"
  x-network-access: "{scope}"
  x-command-execution: "{scope}"
  x-user-interaction: "{when required}"
  x-production-code: "{allowed or forbidden}"
  x-prerequisites: "{required inputs}"
  x-outputs: "{artifacts or evidence}"
  x-destructive-actions: "{policy}"
---

# {Title}

{One-sentence outcome.}

## Preconditions

- {Required facts or artifacts.}

## Workflow

1. {Imperative step with input/output.}

## Guardrails

- {Boundary or prohibited behavior.}

## Done

{Observable completion conditions.}

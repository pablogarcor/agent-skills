# Changelog

## 1.4.0 - 2026-07-25

- Added `clean-code` as an agent-facing, implicitly eligible cross-cutting guardrail whenever agents generate or modify code; explicit invocation remains available.
- Added clean-code behavior and routing evals and updated the `delivery`, `project`, and `complete` packs, capabilities, catalog, and manifests.

## 1.3.2 - 2026-07-21

- Updated `domain-modeling` so stakeholder questions are an explicit first-pass modeling step even when code and docs already exist.
- Added a domain-modeling question-pass behavior eval and routing regression.

## 1.3.1 - 2026-07-21

- Replaced raw angle-bracket placeholders in Markdown templates with brace placeholders so analyzers do not treat them as HTML tags.
- Bumped affected template-owning skills with PATCH versions and updated the root manifest.

## 1.3.0 - 2026-07-21

- Added `security-review` for evidence-based review of risk-bearing changes.
- Added security review at workflow order `75`, after functional review and before verification.
- Updated `delivery`, `project`, and `complete` packs, routing evals, capabilities, and manifests.

## 1.2.0 - 2026-07-21

- Added `skill-authoring` and `skill-maintenance`.
- Added `ddd`, `delivery`, `project`, `skill-development`, and `complete` packs.
- Added project workflow order and branches to README and skill metadata.
- Added routing eval catalog and repository standards.
- Existing project-lifecycle skills updated from 1.1.1 to 1.2.0.

## 1.1.1 - 2026-07-20

- Added MIT license and `x-owner: pablogarcor`.

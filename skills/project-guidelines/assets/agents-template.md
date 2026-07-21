# AGENTS.md

## Scope

{what this file governs; link nested guidance if any}

## Repository map

- `{path}` — {responsibility}
- Domain: `{docs/domain path}`
- Architecture decisions: `{ADR path}`
- Tasks: `{task path}`

## Setup and commands

- Install: `{verified command}`
- Run: `{verified command}`
- Targeted tests: `{verified command/pattern}`
- Full tests: `{verified command}`
- Lint/static analysis: `{verified command}`
- Type/build/package: `{verified command}`
- Migrations/generation: `{verified command or not applicable}`

## Change rules

- {architecture and ownership boundaries}
- {compatibility/data/migration policy}
- {generated or protected files}
- {security and secret-handling rules}

## Testing

- {required levels and locations}
- Every behavior change needs tests; every bug fix needs a regression test.
- Do not weaken tests to make a change pass.

## Definition of done

- {required commands and evidence}
- Update docs, schemas, migrations, and generated artifacts when affected.
- Report unrun checks and residual risks.

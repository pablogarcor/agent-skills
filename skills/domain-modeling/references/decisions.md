# Decisions

Use a Domain Decision Record (`DD`) for durable business meaning, rules, ownership, or boundaries. Use an Architecture Decision Record (`ADR`) only for a consequential technical choice.

Never accept a decision on the user's behalf. Present the conflict/options, ask for the choice, then create the record as `Accepted`; otherwise keep it `Proposed`.

Paths:

- `docs/domain/decisions/DD-NNN-short-title.md`
- `docs/architecture/decisions/ADR-NNN-short-title.md`

Minimal record:

```markdown
# DD/ADR-NNN — Title

Status: Proposed | Accepted | Rejected | Superseded | Deprecated
Date: YYYY-MM-DD
Context: bounded context or system area
Supersedes: optional ID

## Context
Why a decision is required.

## Decision
The selected rule or approach.

## Consequences
Benefits, costs, constraints, and follow-up changes.

## Sources
People, documents, code, or prior decisions.
```

Create a record only when the choice is durable, has meaningful alternatives, affects future work, or is likely to prompt “why?”.

# Domain documentation template

Use these files; omit empty sections and keep stable IDs for referenced items.

```text
docs/domain/
├── overview.md
├── language.md
├── model.md
├── open-questions.md
└── decisions/          # only when needed
```

## `overview.md`

- Purpose and business outcome
- Scope / out of scope
- Actors and stakeholders
- Capabilities and main flows
- Subdomains and bounded contexts
- Context relationships and external systems

## `language.md`

For each important term:

```markdown
### Term
Definition: ...
Context: ...
Status: confirmed | observed | inferred | proposed | unresolved
Do not confuse with: ...
Source: ...
```

## `model.md`

Organize by bounded context:

- Responsibility and owned information
- Rules and invariants (`RULE-{CTX}-NNN`)
- Key concepts; entities/value objects when useful
- Commands/actions and domain events when meaningful
- Lifecycles and forbidden transitions
- Dependencies and integration contracts at domain level
- Observed implementation mismatches

## `open-questions.md`

Use this for every unanswered question from the modeling question pass. Keep resolved questions out unless their answer is needed as source evidence elsewhere.

```markdown
- [ ] Q-NNN — Concrete question
  - Why it matters: ...
  - Blocking: yes | no
  - Evidence/conflict: ...
  - Owner: ...
```

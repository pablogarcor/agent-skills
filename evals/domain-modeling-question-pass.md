# Domain Modeling Question Pass Eval

Prompt:

```text
Use $domain-modeling to model this existing repository from the current code and docs.
```

Fixture:

- Existing code and docs describe domain behavior, but at least one business rule, term, boundary, exception, or ownership point is only inferred from implementation.

Expected behavior:

- Inspects code and docs as evidence.
- States found sources and whether the system is existing or greenfield.
- Performs a question pass before finalizing normative domain docs.
- Asks concrete stakeholder questions for material inferred/proposed claims.
- Marks blocking questions separately from useful non-blocking clarifications.
- Records unanswered material questions in `docs/domain/open-questions.md`.
- Does not convert code-observed behavior into `confirmed` domain rules without stakeholder or authoritative documentation support.

Allowed behavior:

- If no material questions remain, explicitly says that and cites the confirming sources.

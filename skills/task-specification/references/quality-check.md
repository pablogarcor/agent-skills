# Ready check

A task is `Ready` only if all are true:

- Relevant domain model exists and is internally consistent.
- Objective and business value are explicit.
- One bounded context and a small deliverable are identified.
- In-scope and out-of-scope behavior are clear.
- Applicable rules and accepted decisions are linked.
- Acceptance criteria are observable and testable.
- Permissions, failures, edge cases, and side effects are covered when relevant.
- Dependencies, migrations, compatibility, and integrations are addressed when relevant.
- No blocking question or unaccepted decision remains.
- Definition of Done includes tests and repository validation commands when known.

If any item fails, keep the task `Draft` or `Blocked` and state exactly what is missing.

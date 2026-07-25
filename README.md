# Agent Skills

Fourteen focused, language-agnostic Agent Skills for domain discovery, task delivery, and skill development. Skills use concise `SKILL.md` instructions with progressive disclosure through `references/` and `assets/`.

## Recommended project workflow

The order is guidance, not automatic chaining. Invoke only the skills needed for the current work.

| Order | Skill | When to use |
|---:|---|---|
| 10 | `repo-understanding` | Existing repository: map structure, commands, interfaces, data, and tests. Skip for a code-free greenfield project. |
| 20 | `project-guidelines` | Existing repository: create verified `AGENTS.md` guidance. Run after repository understanding or once the initial repository exists. |
| 30 | `domain-modeling` | Model business meaning from stakeholder questions, documents, and optional code. Required before domain-bearing task specifications. |
| 40 | `decision-record` | Cross-cutting: record consequential domain or architecture choices whenever they arise. |
| 50 | `task-specification` | Feature/change path: produce one `Ready` task from the domain model. |
| 50 | `bug-specification` | Bug path: produce one reproducible bug or investigation task. |
| 60 | `clean-code` | Cross-cutting companion: apply clean-code guardrails whenever an agent generates or modifies code. |
| 60 | `task-implementation` | Implement one `Ready` feature or bug task with appropriate tests and supporting artifacts. |
| 60 | `safe-refactor` | Alternative refactor path: change structure while preserving observable behavior. |
| 70 | `task-review` | Review the candidate implementation against the task, domain, decisions, and tests. |
| 75 | `security-review` | For risk-bearing changes, review exploitable weaknesses and missing security controls. |
| 80 | `task-verification` | Independently execute acceptance scenarios and repository quality gates. |

### Greenfield without code

```text
domain-modeling (interview)
→ decision-record when needed
→ task-specification
→ task-implementation (creates code and tests)
→ repo-understanding + project-guidelines once the repository is established
→ task-review
→ security-review when risk-bearing
→ task-verification
```

### Existing product feature

```text
repo-understanding → project-guidelines → domain-modeling
→ decision-record when needed → task-specification
→ task-implementation → task-review → security-review when risk-bearing → task-verification
```

### Bug or refactor

```text
bug-specification → task-implementation → task-review → security-review when risk-bearing → task-verification
safe-refactor → task-review → security-review when risk-bearing → task-verification
```

If business behavior is missing or contradictory, return to `domain-modeling`. If a durable choice is unresolved, use `decision-record` before continuing.

`clean-code` is configured for implicit selection alongside authorized code-writing workflows; it is not a separate user-facing lifecycle step and grants no additional scope. Native invocation policy makes it eligible rather than enforcing mandatory chaining, and explicit `$clean-code` invocation remains available.

Security review is risk-based rather than mandatory for every trivial change. Use it for identity, permissions, multitenancy, sensitive data, untrusted input, public interfaces, files or URLs, secrets, dependencies, payments, or command execution. It complements rather than replaces `task-review`.

## Packs

- **`ddd`**: `domain-modeling`, `decision-record`, `task-specification`.
- **`delivery`**: repository setup, bug delivery, implementation and refactoring with clean-code guidance, functional review, security review, and verification; includes `decision-record` for technical choices.
- **`project`**: all twelve project-lifecycle skills, excluding the meta-skills.
- **`skill-development`**: `skill-authoring`, `skill-maintenance`.
- **`complete`**: all fourteen skills.

Pack definitions live in `packs/*.json`. Install only the packs needed; Codex initially considers skill names and descriptions under a bounded context budget, so smaller installed sets improve discoverability.

## Skill development

Use `$skill-authoring` explicitly to create one new skill. Use `$skill-maintenance` explicitly to update one existing skill. Both disable implicit invocation to reduce accidental repository-wide changes.

## Metadata

Custom string metadata documents pack membership, workflow order, branch, capabilities, prerequisites, and outputs. It helps catalogs and orchestrators but is not a security boundary and does not replace the native `name`/`description` routing contract.

## Repository layout

```text
skills/<skill-name>/SKILL.md
packs/*.json
evals/routing.csv
standards/*.md
```

## License

MIT © 2026 [pablogarcor](https://github.com/pablogarcor)

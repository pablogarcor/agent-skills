# Nested Guidance

Use a nested `AGENTS.md` only when a subtree has materially different commands, language/tooling, ownership, generated-code rules, or safety constraints.

- The nearest applicable file should contain only the differences plus any critical local rules.
- Avoid repeating root instructions.
- State scope explicitly.
- Validate that agents can discover the nested file from the repository layout.

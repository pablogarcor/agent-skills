---
name: clean-code
description: Agent-facing clean-code guardrail for handwritten production code, tests, migrations, executable scripts, and code examples intended for use. Use whenever an agent generates or modifies such code, alongside the authorized implementation, bug-fix, refactor, or other code-writing workflow even when the user does not name this skill; explicit `$clean-code` invocation remains supported. Do not use for review-only requests, code explanation without edits, generated or vendored files, or non-code artifacts.
license: MIT
metadata:
  x-skill-version: 1.0.0
  x-owner: pablogarcor
  x-packs: "delivery, project, complete"
  x-workflow-stage: code-generation-guardrail
  x-workflow-order: "60"
  x-workflow-branch: cross-cutting-code
  x-filesystem-access: "inherits the invoking coding task; grants no additional write scope"
  x-network-access: "none added; inherits only access already authorized by the invoking coding task"
  x-command-execution: "required when runnable; formatter, targeted tests, and one full-suite command"
  x-user-interaction: "none by default; required only for conflicting rules or an undiscoverable test command"
  x-production-code: "allowed only within the invoking task scope"
  x-prerequisites: "an authorized code-writing request; repository guidance when available"
  x-outputs: "clean code, required tests, a compliance summary, and formatter and test evidence"
  x-destructive-actions: "forbidden; this skill grants no destructive authority"
---

# Clean Code

Respect the invoking task's capability contract. Apply these constraints while writing code without expanding its scope.

## Preconditions

1. Read available `AGENTS.md`, framework conventions, neighboring code, and test/build configuration.
2. For an existing project, identify its default formatter and one command that runs the full test suite.
3. For greenfield code, establish the language's default formatter, predictable framework layout, and one full-suite command within the authorized task.
4. For code without a runnable environment, identify the commands that would apply and report them as unrun; never report them as passed.
5. If these rules conflict with higher-precedence repository guidance or generated-code constraints, follow the higher-precedence rule and report the exception.

## Workflow

1. Define focused module boundaries and dependency seams before editing.
2. Implement the smallest coherent change under the standards below.
3. Add tests with the production change, covering every new non-test function and adding a regression test for every bug fix.
4. Complete the mandatory compliance pass below and fix every violation inside the task scope.
5. Run the language's default formatter without introducing separate style conventions, or report the exact execution blocker.
6. Run targeted tests and the single project-specific full-suite command, or report the exact execution blocker.
7. Report the compliance summary, commands, results, and justified exceptions.

## Code Standards

### Size and responsibility

- Keep functions between 4 and 20 lines; split longer functions by responsibility.
- Keep files under 500 lines; split them by responsibility before they cross the limit.
- Make each function do one thing and each module own one responsibility.
- Extract shared logic into one function or module; do not duplicate code.
- Prefer early returns to nested conditionals. Allow at most two indentation levels.

### Names, types, and errors

- Use specific, unique names. Avoid generic names such as `data`, `handler`, and `Manager`.
- Prefer identifiers that return fewer than five matches when searched in the codebase.
- Make types explicit. Do not use `any`, `Dict`, or untyped functions.
- Include the offending value and expected shape in every exception message.

### Comments and public APIs

- Preserve existing comments and comments you add; do not strip them during refactors because they carry intent and provenance.
- Explain why, not what. Do not narrate obvious operations.
- Give every public function a docstring that states its intent and includes one usage example.
- Cite the issue number or commit SHA when code exists because of a specific bug or upstream constraint.

### Tests

- Maintain one project-specific command that runs all tests.
- Cover every new non-test function with an automated test and add a regression test for every bug fix.
- Replace external API, database, and filesystem I/O with named fake classes, not inline stubs.
- Keep tests F.I.R.S.T.: fast, independent, repeatable, self-validating, and timely.

### Dependencies and structure

- Inject dependencies through constructors or parameters, never globals or import-time instances.
- Wrap third-party libraries behind a thin interface owned by the project.
- Follow the framework's conventions and predictable paths such as controller/model/view or `src`/`lib`/`test`.
- Prefer small, focused modules over god files.

### Formatting and logging

- Use the language's default formatter, such as `cargo fmt`, `gofmt`, `prettier`, `black`, or `rubocop -A`. Do not debate style beyond its output.
- Emit structured JSON for debugging and observability logs.
- Use plain text only for user-facing CLI output.

## Mandatory Compliance Pass

Inspect all agent-authored code before final formatting and tests:

1. Record every changed handwritten file's line count and every new or modified function's line count from declaration through its final body statement.
2. Reject files at 500 lines or more, functions outside 4–20 lines, and control flow deeper than two block levels; refactor and recount.
3. Map every new non-test function to a test that exercises it directly or through its owning public behavior, and every bug fix to a named regression test.
4. Search the codebase before settling new names; replace generic or heavily reused identifiers when a specific name fits.
5. Inspect the diff for duplication, forbidden types, untyped functions, stripped comments, missing public docstrings/examples, weak exception messages, hidden dependencies, direct third-party coupling, and incorrect logging format.
6. Repeat this pass after any compliance fix. Do not advance while an applicable check fails.

## Guardrails

- Do not make unrelated cleanup changes solely to satisfy this skill.
- Do not pad functions, split cohesive logic artificially, or add abstractions without a concrete responsibility.
- Do not weaken tests, types, framework conventions, or repository rules.
- Do not claim compliance for formatter or test commands that were not run.

## Done

Finish only when the compliance pass has no unresolved violations and tests cover all new non-test functions and fixed bugs. Run the default formatter and full-suite command when an execution environment exists; otherwise report exact commands and blocker evidence without claiming they passed.

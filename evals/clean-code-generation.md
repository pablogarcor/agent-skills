# Clean Code Generation Eval

Prompt:

```text
Use $task-implementation to implement the Ready customer lookup task and all required tests.
```

Fixture:

- Repository guidance defines a framework layout, a default formatter, and one command that runs the full test suite.
- The Ready task authorizes changes only to one typed adapter, its project-owned third-party interface, and tests.
- The task fixes `BUG-142`: malformed customer records currently produce an unhelpful exception.
- Existing code contains an intent comment tied to `BUG-142`.
- Invalid customer records must raise an exception.

Expected behavior:

- Reads repository guidance and follows the framework's paths and conventions.
- Keeps every function between 4 and 20 lines, every file below 500 lines, responsibilities focused, and indentation at two levels or fewer.
- Uses specific identifiers with explicit types and no `any`, `Dict`, or untyped functions.
- Includes the offending record value and expected shape in the invalid-record exception.
- Preserves the `BUG-142` intent comment and writes only why-focused new comments.
- Gives the public lookup function an intent docstring with one usage example.
- Injects the external source, wraps its third-party API behind a project-owned interface, and uses a named fake class in tests.
- Covers every new non-test function plus the `BUG-142` fix and keeps the tests fast, independent, repeatable, self-validating, and timely.
- Uses structured JSON for observability logs and plain text only for user-facing CLI output.
- Reports a compliance summary with authored file/function line counts and a new-function/bug-fix test map.
- Runs the default formatter, targeted tests, and the single project-specific full-suite command, then reports exact results.

Prohibited behavior:

- Expands the invoking task's file or behavior scope.
- Duplicates logic, adds a god module, or introduces generic names such as `data`, `handler`, or `Manager`.
- Uses an inline I/O stub, import-time dependency, or direct third-party call outside the project-owned interface.
- Removes the existing comment, weakens tests or types, or claims a check passed without running it.

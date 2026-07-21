# Risk Areas

Load only the sections relevant to the change.

- **Identity:** authentication state, session lifecycle, credential recovery, token validation.
- **Authorization:** object/function permissions, default deny, privilege changes, tenant isolation.
- **Input and output:** injection, unsafe parsing, encoding, deserialization, path traversal.
- **External access:** SSRF, redirects, webhooks, callbacks, file upload/download, archive extraction.
- **Sensitive data:** minimization, encryption, masking, retention, logs, errors, backups.
- **Secrets and cryptography:** secret storage, rotation, key use, approved primitives, randomness.
- **Execution:** shell/process invocation, templates, plugins, interpreters, dynamic code loading.
- **Dependencies:** resolved versions, provenance, integrity, authoritative advisories.
- **Abuse and availability:** rate limits, quotas, replay, idempotency, expensive operations, race conditions.
- **Operations:** secure defaults, debug modes, headers, permissions, deployment configuration, auditability.

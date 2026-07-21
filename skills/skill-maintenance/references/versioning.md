# Versioning

Use semantic versioning for the skill contract:

- **PATCH**: wording, metadata, validation, or bug fix that preserves triggers, required inputs, outputs, and side effects.
- **MINOR**: backward-compatible capability, optional output, supported case, or stronger validation.
- **MAJOR**: incompatible trigger, responsibility, required input/output, side effect, invocation policy, or removed behavior.

Do not bump until the change and regression evals pass. Record why the selected level is correct.

# Characterization Tests

Use when current behavior is insufficiently protected.

- Capture behavior at stable public or component boundaries.
- Include representative success, error, edge, and side-effect cases.
- Freeze only behavior that is intended to remain; document known defects rather than accidentally blessing them.
- Prefer deterministic fixtures and observable outputs over private state.
- For data or protocol changes, compare serialized forms and compatibility.
- For risky concurrency or timing behavior, use controlled synchronization rather than sleeps.
- Keep characterization tests after the refactor when they protect valuable contracts.

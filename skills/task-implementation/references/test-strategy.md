# Test Strategy

Choose tests by behavior and risk, not by framework.

- Map each acceptance criterion to at least one test or explicit manual check.
- Prefer the lowest-cost test that proves the behavior at the correct boundary.
- Use unit tests for isolated rules and edge cases.
- Use integration tests for persistence, messaging, external adapters, transactions, and component contracts.
- Use end-to-end tests only for critical cross-system journeys not proven below.
- Add regression tests for fixed defects and characterization tests before risky changes.
- Cover success, rejection/error paths, permissions, boundaries, and idempotency/concurrency when relevant.
- Keep tests deterministic, independent, readable, and aligned with existing repository conventions.
- Test observable behavior; avoid coupling to private implementation details.

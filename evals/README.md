# Routing Evals

`routing.csv` contains explicit, implicit, contextual, and negative controls. Meta-skills intentionally use explicit-only invocation, so their implicit rows are negative controls. Add a regression row for every routing defect.

Cross-cutting companions such as `clean-code` may co-trigger with a workflow skill. In those rows, `expected_skill` names the companion under evaluation rather than asserting exclusive routing.

Behavior evals should additionally verify expected files, commands, side effects, and prohibited actions for the affected skill.

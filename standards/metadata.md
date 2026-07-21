# Metadata Standard

Required frontmatter: `name`, `description`, `license`.

Repository metadata values are strings:

- `x-skill-version`, `x-owner`
- `x-packs`, `x-workflow-stage`, `x-workflow-order`, `x-workflow-branch`
- `x-filesystem-access`, `x-network-access`, `x-command-execution`
- `x-user-interaction`, `x-production-code`, `x-prerequisites`
- `x-outputs`, `x-destructive-actions`

`x-*` fields are descriptive contracts for humans and tooling, not enforced permissions. Native routing depends primarily on `name` and `description`.

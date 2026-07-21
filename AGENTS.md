# Repository Guidance

- Keep each skill under `skills/<kebab-case-name>/SKILL.md`; do not nest skill directories.
- Keep one responsibility per skill and front-load trigger boundaries in `description`.
- Prefer instructions; add scripts only for deterministic or external operations.
- Keep every skill self-contained for standalone packaging.
- On any skill change, update its version, routing evals, affected pack manifests, root manifest, and changelog.
- Use `skill-authoring` for new skills and `skill-maintenance` for existing ones.
- Do not add client-specific tool names or permissions unless the target runtime is confirmed.
- Validate package roots contain exactly one skill directory for individual ZIPs.

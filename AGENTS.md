# Agents Policy — specialty-coffee-atlas-skills

Skills for curating city specialty-coffee atlases. Each skill lives in `skills/<name>/` with a `SKILL.md` (YAML frontmatter `name` + `description`) and optional `references/`.

- Keep `SKILL.md` under ~500 lines; push detail into `references/` and point to it from `SKILL.md` with when-to-read guidance.
- City-specific facts belong in `references/cities/<city>.md`, never in `SKILL.md`. Mark unverified profiles as "starter".
- Rules must stay general: no app-specific file paths in `SKILL.md`; project specifics go in the project's own city profile.
- Explain the reason behind each rule; avoid bare MUST/NEVER.
- Validate before committing: the frontmatter must parse and the `description` must say both what the skill does and when to use it.

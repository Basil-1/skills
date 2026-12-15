# Skills

Portable [Agent Skills](https://agentskills.io) that work across harnesses (Copilot, Claude Code, Codex, Cursor, and others that read `SKILL.md`).

## Layout

```
skills/
  <skill-name>/
    SKILL.md          # required: frontmatter (name, description) + instructions
    references/       # optional: extra docs loaded on demand
    scripts/          # optional: executables
    assets/           # optional: templates, static files
```

Rules for every skill:

- The directory name equals the `name` in frontmatter (lowercase letters, digits, hyphens; max 64 characters).
- Frontmatter uses only the portable fields `name` and `description` (description max 1024 characters, says what the skill does and when to use it). Add harness-specific fields only when truly needed.
- Keep `SKILL.md` short; move detail into `references/` and link to it by relative path.

To install, copy or symlink a skill directory into your harness's skills location (for example `.github/skills/`, `.claude/skills/`, or `.agents/skills/`).

## Skills

| Skill | Purpose |
| --- | --- |
| [presentation-storyboard](skills/presentation-storyboard/SKILL.md) | Define a presentation by its audience effect in a tool-independent markdown file. |

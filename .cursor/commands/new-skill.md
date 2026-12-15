---
description: Author a new skill under both .cursor/skills/<name>/SKILL.md and .claude/skills/<name>/SKILL.md, and index it in AGENTS.md and .claude/CLAUDE.md.
argument-hint: <skill_name> [one-line description]
---

`<command-arguments>` is the text typed after `/new-skill`.

Add a new skill to both the Cursor / Grok Build config and the Claude
Code config.

Argument handling (`<command-arguments>`, the text typed after the slash command):
1. `<skill_name>` — `snake_case` or `kebab-case` (required). It becomes
   the directory name and the frontmatter `name`.
2. `[description]` — one-line, trigger-oriented summary. If missing, ask.

If anything is unclear (does it pair with a command or agent? which
rules?), ask before writing.

Process:
1. Read `.cursor/skills/extending_cursor_config/SKILL.md`.
2. Verify neither `.cursor/skills/<skill_name>/` nor
   `.claude/skills/<skill_name>/` already exists.
3. Create both `SKILL.md` files:
   * YAML frontmatter `name:` (the folder name) and `description:` (what
     it does and when to trigger).
   * Body: intro, pointers to the relevant rules and any reference repo
     under `~/nav2_ws/src/`, a "first decision" section when there are
     variants, step-by-step instructions, and a "Common pitfalls" list.
   * Match the tone of a sibling such as `ros2_controller_creation`.
   * Cursor body links rules as `.cursor/rules/<name>.mdc`. Claude body
     links rules as `.claude/rules/<name>.md`.
4. Index it:
   * add a row to the **Skills index** in `AGENTS.md` (correct subsection)
     and, when it is the entry point for a task, a **Where things live** row.
   * add the matching row to `.claude/CLAUDE.md`.
   * mention it in the root `README.md` when that file lists skills.
5. If it is a scaffolding skill, offer the matching `/new-*` command
   (`/new-command`) and, when it warrants review, a reviewer agent
   (`/new-agent`).
6. Print the files created and the index rows added.

A skill without `name` and `description` is not discoverable. Update
both indexes in the same change.

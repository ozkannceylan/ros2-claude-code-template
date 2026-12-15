---
description: Author a new slash command under both .cursor/commands/<name>.md and .claude/commands/<name>.md, and index it in AGENTS.md and .claude/CLAUDE.md.
argument-hint: <command_name> [paired_skill] [one-line description]
---

`<command-arguments>` is the text typed after `/new-command`.

Add a new slash command to both agent configs.

Argument handling (`<command-arguments>`, the text typed after the slash command):
1. `<command_name>` — `kebab-case` (required). It becomes the file name
   and the `/command` name.
2. `[paired_skill]` — the skill this command drives. Most commands read
   a skill, then act. If missing, ask.
3. `[description]` — one-line imperative summary.

If anything is unclear, ask before writing.

Process:
1. Read `.cursor/skills/extending_cursor_config/SKILL.md`.
2. Verify neither `.cursor/commands/<command_name>.md` nor
   `.claude/commands/<command_name>.md` already exists.
3. Create the Cursor command with `description`, optional
   `argument-hint`, and a body that:
   * states that `<command-arguments>` is the text typed after the
     slash command,
   * has an **Argument handling** section,
   * asks before acting when something is missing,
   * has a numbered **Process** that reads the paired skill, does the
     work, and prints a summary (files created, next command).
   * matches a sibling such as `new-node.md` or `new-controller.md`.
4. Create the Claude Code twin with the same steps, using
   `allowed-tools` (usually `["Bash", "Read", "Write", "Edit"]`) and
   `$ARGUMENTS` instead of `<command-arguments>`. Point its skill and
   rule paths at `.claude/`.
5. Index it: add a row to the **Slash commands** table in `AGENTS.md`
   and in `.claude/CLAUDE.md`, and to the command list in the root
   `README.md` and `.claude/README.md`.
6. Print the files created and the index rows added.

A command defers the real "how" to a skill and stays an orchestration
recipe. Update both indexes in the same change.

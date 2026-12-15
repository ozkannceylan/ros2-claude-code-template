---
description: Author a new subagent under both .cursor/agents/<name>.md and .claude/agents/<name>.md, and index it in AGENTS.md and .claude/CLAUDE.md.
argument-hint: <agent_name> [reviewer|architect] [domain]
---

`<command-arguments>` is the text typed after `/new-agent`.

Add a new subagent to both agent configs.

Argument handling (`<command-arguments>`, the text typed after the slash command):
1. `<agent_name>` — `kebab-case` (required). It becomes the file name
   and the delegation name.
2. `[role]` — `reviewer` (pre-PR diff auditor) or `architect` (design
   advisor). Default `reviewer`.
3. `[domain]` — what it covers (for example "ros2_control controllers").
   If missing, ask.

If anything is unclear (which rules it reviews against), ask first.

Process:
1. Read `.cursor/skills/extending_cursor_config/SKILL.md` and skim a
   sibling of the same role (`ros2-style-reviewer` or `vda5050-reviewer`
   for reviewers, `clean-arch-architect` or `ecs-architect` for
   architects).
2. Verify neither `.cursor/agents/<agent_name>.md` nor
   `.claude/agents/<agent_name>.md` already exists.
3. Create the Cursor file with `name`, `description` (reviewers start
   with "Use proactively before …" and end with "Returns a punch list
   with file:line anchors, not a rewrite."), `model: inherit`, and
   `readonly: true`.
   * Reviewer body: role statement naming the rules it grounds on, a
     **Process** (identify diff → cluster → checklist → report), a
     **Checklist** by concern, and an **Output format** (`Must fix` /
     `Should fix` / `Nice to have`, each
     `file:line — observation — suggestion`).
   * Architect body: trade-off framing, decision questions, and a
     recommendation with trade-offs rather than an implementation.
4. Create the Claude Code twin with `tools: ["Bash", "Read", "Grep", "Glob"]`
   and `model: sonnet`, and with `.claude/` paths in the checklist.
   Claude Code delegates to it as `subagent_type: "<agent_name>"`.
5. Index it: add a row to the **Sub-agents** table in `AGENTS.md` and
   `.claude/CLAUDE.md`, and to the agents list in the root `README.md`
   and `.claude/README.md`.
6. Print the files created and the index rows added.

Ground every reviewer checklist item in an actual rule or skill. Update
both indexes in the same change.

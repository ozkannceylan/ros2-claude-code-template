---
name: extending_cursor_config
description: Author a new rule, skill, slash command, or subagent for this template and keep the Cursor / Grok Build tree (.cursor/, AGENTS.md) and the Claude Code tree (.claude/) in sync. Trigger when the user wants to add or extend a command, skill, agent, or rule.
---

# Extending the agent config

This template is self-extensible on two surfaces. Rules, skills, slash
commands, and subagents are Markdown files. Add an asset in both trees,
with each tree's frontmatter, then index it. Paths inside a Cursor file
point at `.cursor/`. Paths inside a Claude Code file point at `.claude/`.

`.claude/settings.json` (permissions, env) is Claude Code only. Record
environment expectations in the **Environment** section of `AGENTS.md`
when they change. There is no Cursor permissions file in this template.

## The four asset types

| Asset | Cursor / Grok Build | Claude Code | Purpose |
|-------|---------------------|-------------|---------|
| **rule** | `.cursor/rules/<name>.mdc` | `.claude/rules/<name>.md` | Constraints and reference material |
| **skill** | `.cursor/skills/<name>/SKILL.md` | `.claude/skills/<name>/SKILL.md` | How-to / scaffolding recipe |
| **command** | `.cursor/commands/<name>.md` | `.claude/commands/<name>.md` | `/slash-command` |
| **agent** | `.cursor/agents/<name>.md` | `.claude/agents/<name>.md` | Reviewer or design advisor |

## Conventions

- **Tone:** concise, imperative, concrete. Tables over prose. When the
  asset documents a library, cite the real source path
  (`~/nav2_ws/src/...`) and version.
- **Cross-link:** a skill points at its rule(s); a command points at its
  skill; an agent points at the rules it reviews against. Use real file
  names. Cursor rule links end in `.mdc`.
- **Pairing:** a scaffolding skill usually gets a matching slash command
  and, where useful, a reviewer agent (for example
  `ros2_controller_creation` ↔ `/new-controller` ↔
  `ros2-controllers-reviewer`).
- **Index every addition** or it stays invisible. See Wiring below.

## Templates

### Rule

Cursor file `.cursor/rules/<name>.mdc`. All three frontmatter fields are
required. Plain `.md` in `.cursor/rules/` is ignored by Cursor agents.

```markdown
---
description: <when this applies, one sentence the agent can match>
globs: <comma-separated patterns, expanded, no brace groups>
alwaysApply: false
---

# <Title> Reference

<one-line purpose>. Source: `~/nav2_ws/src/<repo>/` (version …).

## 1. <Concept>
```

* `alwaysApply: true` — included every session. Use for constraints that
  every ROS 2 edit must obey. `globs` is still required by this template
  even though an always-on rule does not need a file match.
* `alwaysApply: false` — the agent pulls the rule in from `description`,
  and Cursor also attaches it when a file matches `globs`. Use this for
  Nav 2, ros2_control, BehaviorTree, and VDA 5050 catalogs.

Claude Code twin `.claude/rules/<name>.md`: same body, links rewritten to
`.claude/rules/<other>.md` or the bare filename used by sibling Claude
rules. No `.mdc` frontmatter. Optional one-line `description` frontmatter
matches the older Claude rules (`clean_architecture.md` and similar).

### Skill — `skills/<name>/SKILL.md`

`name` is the directory name (`snake_case` or `kebab-case`). `description`
says what the skill does and when to trigger.

```markdown
---
name: <folder_name>
description: <what it does and when to trigger, one sentence>
---

# <Title>

<intro + pointers to rules and any reference repo>

## First decision: <pick the variant>
## <step-by-step>
## Common pitfalls
```

Write the same body to both trees, with rule links adjusted per tree.

### Command — `commands/<name>.md`

Cursor:

```markdown
---
description: <one-line, imperative>
argument-hint: "<arg1> <arg2> [optional]"
---

`<command-arguments>` is the text typed after `/<name>`.

<what it does>

Argument handling (`<command-arguments>`, the text typed after the slash command):
1. …
If anything is missing, ask before acting.

Process:
1. Read the `<skill>` skill.
2. …
N. Print a summary (files created, next command to run).
```

Claude Code twin keeps `allowed-tools` and uses `$ARGUMENTS` (Claude
expands that token):

```markdown
---
description: <one-line, imperative>
argument-hint: "<arg1> <arg2> [optional]"
allowed-tools: ["Bash", "Read", "Write", "Edit"]
---

Argument handling (`$ARGUMENTS`):
1. …
```

Cursor slash commands have no tool allowlist. The body says which shell
commands to run. Map Claude tool names only in the Claude file:
`Bash` stays the shell, `Edit` is Claude's edit tool.

### Agent — `agents/<name>.md`

Cursor. Reviewers and architects stay read-only. `model: inherit` uses
the parent session's model. There is no `tools` list and no `model: sonnet`
(that id is Claude Code's).

```markdown
---
name: <kebab-name>
description: Use proactively before <X>. Reviews a diff against <conventions>. Returns a punch list with file:line anchors, not a rewrite.
model: inherit
readonly: true
---

You are a Cursor / Grok Build project subagent (`.cursor/agents/<name>.md`).
The parent delegates to you by the name `<kebab-name>`. Stay read-only:
inspect with git diff, git status, and file reads, then report findings.

You are the <domain> reviewer …
## Process
## Checklist
## Output format
```

Output format for reviewers: `Must fix` / `Should fix` / `Nice to have`,
each `file:line — observation — suggestion`. End with the instruction to
stay short and to report findings rather than rewriting the patch.

Claude Code twin:

```markdown
---
name: <kebab-name>
description: <same description>
tools: ["Bash", "Read", "Grep", "Glob"]
model: sonnet
---
```

Same checklist, with `.claude/` paths. Claude discovers it as
`subagent_type: "<kebab-name>"`.

## Wiring

After creating the files, index them:

1. **`AGENTS.md`**
   - rule → **Rules** table and, when it is the entry point, **Where things live**.
   - skill → **Skills index** (the right subsection).
   - command → **Slash commands** table.
   - agent → **Sub-agents** table.
2. **`.claude/CLAUDE.md`** — the same rows, with `.claude/` paths.
3. **`README.md`** (repository root) — the command or agent list, when
   that list is how humans find the asset.
4. **`.claude/README.md`** — the `rules/` or `agents/` tree, or the
   command list under "How to use".
5. If the asset documents an external repo, note the clone path and
   version, the way the VDA 5050, ros2_control, and BehaviorTree entries do.

## Checklist before finishing

- [ ] Cursor frontmatter is valid (`description`, `globs`, `alwaysApply` on rules; `name` matches the skill folder; agents set `model: inherit` and `readonly: true`).
- [ ] Claude twin exists, with `$ARGUMENTS` / `allowed-tools` / `tools` / `model: sonnet` where that format applies.
- [ ] Cross-links use real files in the same tree.
- [ ] Indexed in `AGENTS.md` and `.claude/CLAUDE.md`.
- [ ] Tone matches a sibling asset of the same type.
- [ ] A scaffolding skill has a matching command, and a reviewer agent when the change is worth a pre-PR pass.

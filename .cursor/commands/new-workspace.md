---
description: Bootstrap a complete ROS 2 colcon workspace from scratch — dir layout, .gitignore, README, AGENTS.md, .cursor/, .claude/, and seed interfaces/core/bringup packages.
argument-hint: <workspace_path> [project_prefix]
---

`<command-arguments>` is the text typed after `/new-workspace`.

Create a brand-new, ready-to-build ROS 2 workspace that works in Cursor,
Grok Build, and Claude Code.

Argument handling (`<command-arguments>`, the text typed after the slash command):
1. `<workspace_path>` — where to create it (for example `~/my_robot_ws`)
   (required).
2. `[project_prefix]` — package name prefix (for example `acme`). If
   missing, derive it from the workspace folder name or ask.

If anything is unclear (path already exists, prefix), ask before acting.

Process:
1. Read `.cursor/skills/new_ros2_workspace/SKILL.md` end to end.
2. Verify `<workspace_path>` does not already contain a `src/`.
3. Create the layout: `<ws>/src`, `.gitignore` (`build/`, `install/`,
   `log/`), and a top-level `README.md` with the build, source, and test
   commands. Run `git init` only after asking.
4. Copy this template's agent config into the new workspace root (skip
   if creating inside the template repo):
   * `.claude/`
   * `.cursor/`
   * `AGENTS.md`
5. Seed packages in dependency order, delegating to the
   `new_ros2_package` skill / `/new-package`:
   * `<prefix>_interfaces` (`ament_cmake`) — only if custom messages are
     needed.
   * `<prefix>_core` (Clean Architecture, language per user).
   * `<prefix>_bringup` (`ament_python`) — top-level launch and config.
6. Print:
   * the tree that was created,
   * `cd <ws> && colcon build --symlink-install && source install/setup.bash`,
   * the follow-up commands for the project's domain
     (`/new-vda5050-connector`, `/new-controller`, `/new-bt-node`, …).

Print the build command for the user to run. Confirm the workspace path
and project prefix before scaffolding.

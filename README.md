# ROS 2 + Gazebo Clean Architecture Environment

## Project Purpose

This project establishes a standardized, robust, and maintainable environment for developing **two adjacent worlds** that robotics teams cross between every day:

1. **ROS 2 (Robot Operating System 2)** applications — designed to strictly adhere to **Clean Architecture** principles so business logic is decoupled from `rclpy` / `rclcpp`.
2. **Gazebo Sim (`gz-sim`)** plugins and ECS systems — designed around the canonical **Entity-Component-System** model used by Gazebo.

The same guidance is available to **Claude Code** and to **Cursor / Grok Build**. The two configs live side by side. Nothing under `.claude/` was removed.

| Concern | ROS 2 side | gz-sim side |
|---------|------------|-------------|
| Build / Test / Lint | `/build` `/test` `/lint` (colcon, ament) | `/gz-build` `/gz-test` `/gz-lint` (cmake, ninja, bazel) |
| Scaffold | `/new-package` `/new-node` `/new-nav2-plugin` | `/gz-new-component` `/gz-new-system` |
| Review agent | `ros2-style-reviewer` | `gz-style-reviewer` |
| Architecture agent | `clean-arch-architect` | `ecs-architect` |

The primary goal is to provide a comprehensive set of rules, templates, and guidelines that enable developers to build scalable robotic software with consistent patterns in both **Python** and **C++** — across the ROS 2 application layer **and** the Gazebo simulation layer.

## Where each config lives

| Piece | Claude Code | Cursor / Grok Build |
|-------|-------------|---------------------|
| Session context | `.claude/CLAUDE.md` | `AGENTS.md` (repository root) |
| Index for humans | `.claude/README.md` | this file, plus `AGENTS.md` for the agent |
| Rules | `.claude/rules/*.md` | `.cursor/rules/*.mdc` |
| Skills | `.claude/skills/<name>/SKILL.md` | `.cursor/skills/<name>/SKILL.md` |
| Slash commands | `.claude/commands/*.md` | `.cursor/commands/*.md` |
| Subagents | `.claude/agents/*.md` | `.cursor/agents/*.md` |
| Permissions and env | `.claude/settings.json` | recorded in `AGENTS.md` (see below) |
| How to add an asset | `.claude/skills/extending_claude_config/SKILL.md` | `.cursor/skills/extending_cursor_config/SKILL.md` |

Cursor project rules are `.mdc` files with `description`, `globs`, and `alwaysApply`. A plain `.md` file in `.cursor/rules/` is ignored by Cursor agents.

Six rules are always applied: Clean Architecture, ROS 2 general conventions, nodes, communication, testing, and robot-specific overrides. Nav 2, ros2_control, BehaviorTree, and VDA 5050 rules attach when their description matches the task or a file matches their globs. `AGENTS.md` tells the agent to read the matching rule before editing in those domains. Gazebo guidance is in the `gz-*`, `new-component`, and `new-system` skills; this template has no separate Gazebo rule file.

### Claude Code only

`.claude/settings.json` is the Claude Code permission allow / ask / deny list and the env block (`ROS_DISTRO=humble`, `RMW_IMPLEMENTATION=rmw_fastrtps_cpp`, `GZ_VERSION=harmonic`). Cursor has no equivalent project permissions file. The expected environment and the same out-of-bounds commands are written in `AGENTS.md` so a Cursor session still sees them. Personal Claude overrides stay in `.claude/settings.local.json` (gitignored).

Claude command files use `allowed-tools` and `$ARGUMENTS`. Cursor commands use `description` plus `argument-hint`, and call the text after the slash command `<command-arguments>`. Claude subagents list `tools` and `model: sonnet`. Cursor subagents set `model: inherit` and `readonly: true`.

## Key Features

### 1. Clean Architecture Implementation

The project enforces a clear separation of concerns:

- **Domain Layer**: Core business logic and entities (Framework-agnostic).
- **Application Layer**: Use cases and application-specific logic.
- **Infrastructure Layer**: ROS 2 adapters, hardware interfaces, and repositories.
- **Presentation Layer**: CLI tools, GUIs, and external APIs.

A package from `/new-package` looks like:

```
src/<pkg>/<pkg>/
├── domain/           # entities, value objects, ports (no ROS deps)
├── application/      # use cases (depends only on domain)
├── infrastructure/   # rclpy / rclcpp nodes, TF, repositories
└── presentation/     # CLI, launch entrypoints
```

### 2. Bilingual Support (Python & C++)

- **Standardized Nodes**: Templates for standard Nodes, Lifecycle Nodes, and Managed Nodes.
- **Communication patterns**: Publishers, Subscribers, Services, and Actions.
- **Build Systems**: `setup.py` (Python) and `CMakeLists.txt` (C++).

### 3. Rule Set

Rules cover architecture, node development, communication, testing, Nav 2, ros2_control, BehaviorTree.CPP / BehaviorTree.ROS2, and VDA 5050 v3.0.0. `robot_specific` is the per-project override (URDF, frames, footprint).

### 4. Skills

Skills are how-to recipes the agent consults for node creation, lifecycle, messaging, services and actions, launch, TF2, diagnostics, bags, tests, Nav 2 plugins, ros2_control controllers and hardware, behavior-tree leaves, VDA 5050 connectors, workspace bootstrap, and Gazebo build / test / ECS scaffolding.

Nav 2 reference skills that were body-only under `.claude/skills/` (`nav2_behavior_tree`, `nav2_controllers`, `nav2_core_interfaces`, `nav2_costmap`, `nav2_localization`, `nav2_planners`, `nav2_servers`) keep that shape for Claude Code. The Cursor copies add `name` and `description` frontmatter so the skill loader can select them. The technical body is the same.

### 5. Slash Commands

The same command names exist in both `.claude/commands/` and `.cursor/commands/`.

| Command | Purpose |
|---------|---------|
| `/build [pkg]` | `colcon build`, symlink install, `RelWithDebInfo`. |
| `/test [pkg] [filter]` | `colcon test` plus a result summary. |
| `/lint [--all\|files]` | `pre-commit` and ament linters. |
| `/new-workspace <path> [prefix]` | Bootstrap a colcon workspace, including both agent configs. |
| `/new-package <name> <py\|cpp>` | Scaffold a Clean Architecture package. |
| `/new-node <pkg> <name> <kind> <lang>` | Scaffold a node (standard / lifecycle / component). |
| `/new-launch <pkg> <name>` | Scaffold a modular launch file. |
| `/new-nav2-plugin <kind> <Class>` | Scaffold a Nav 2 plugin. |
| `/new-controller <pkg> <Class> <plain\|chainable\|broadcaster>` | Scaffold a ros2_control controller or broadcaster. |
| `/new-hardware <pkg> <Class> <system\|actuator\|sensor>` | Scaffold a hardware component, URDF, and bringup. |
| `/new-bt-node <pkg> <Class> <kind>` | Scaffold a BehaviorTree.CPP or BehaviorTree.ROS2 leaf. |
| `/new-vda5050-connector <pkg> [py\|cpp] [fleet\|robot]` | Scaffold a VDA 5050 connector. |
| `/new-skill` `/new-command` `/new-agent` | Extend the template. Cursor commands write both trees. |
| `/changelog [base] [pkg]` | `CHANGELOG.rst` block from commits. |
| `/ros2` `/nav2` | Command cheatsheets. |
| `/gz-build` `/gz-test` `/gz-lint` | cmake / ninja build, ctest, pre-commit for gz-sim. |
| `/gz-new-component` `/gz-new-system` | ECS component and system plugin scaffolds. |
| `/gz-changelog [base]` | `Changelog.md` block (gz-sim style). |

### 6. Subagents

Delegate by name. Cursor uses the Task tool; Grok Build uses the project subagent. Claude Code uses `subagent_type`.

| Agent | When to use |
|-------|-------------|
| `ros2-style-reviewer` | ROS 2 / Nav 2 PR review: Clean Architecture, lifecycle, QoS, pluginlib, tests, manifests. |
| `clean-arch-architect` | Where a ROS 2 behaviour belongs: node vs use case, topic vs service vs action. |
| `ros2-controllers-reviewer` | ros2_control controller, broadcaster, or hardware-component review. |
| `behaviortree-reviewer` | BehaviorTree.CPP / BehaviorTree.ROS2 review. |
| `vda5050-reviewer` | VDA 5050 protocol compliance and bridge layering. |
| `gz-style-reviewer` | gz-sim PR review: ECS, `GZ_ADD_PLUGIN`, CMake/Bazel, changelog drift. |
| `ecs-architect` | Which component holds state, and which system phase runs it. |

Cursor copies are read-only (`readonly: true`, `model: inherit`). Claude copies keep their `tools` list and `model: sonnet`.

## Getting Started

**Cursor or Grok Build**

1. Open the repository. The agent reads `AGENTS.md`.
2. Rules under `.cursor/rules/` apply as described above.
3. Run a slash command such as `/build` or `/new-package my_pkg python`.
4. For a procedure, the agent loads the matching skill under `.cursor/skills/`. You can also name the skill directly.

**Claude Code**

1. Skim `.claude/README.md` for the Claude-specific index.
2. Claude Code reads `.claude/CLAUDE.md`, `.claude/rules/`, `.claude/skills/`, `.claude/commands/`, and `.claude/agents/`.
3. Try `/build`, `/test`, or `/new-package my_pkg python`.

## Adopting the template in a new workspace

```bash
cd ~/your_ws
cp -a /path/to/ros2-claude-code-template/.claude .
cp -a /path/to/ros2-claude-code-template/.cursor .
cp -a /path/to/ros2-claude-code-template/AGENTS.md .
cp /path/to/ros2-claude-code-template/.gitignore .gitignore.template  # merge with yours
```

Or run `/new-workspace <path> [prefix]` from a Cursor session. That command copies `.claude/`, `.cursor/`, and `AGENTS.md`.

Open the workspace in Cursor / Grok Build, or in Claude Code. Each agent reads its own tree.

When you add a rule, skill, command, or agent later, update both trees and both indexes (`AGENTS.md` and `.claude/CLAUDE.md`). `/new-skill`, `/new-command`, and `/new-agent` in Cursor do that. The recipe is `extending_cursor_config`.

## License

This project is open-source and available under the Apache 2.0 License.

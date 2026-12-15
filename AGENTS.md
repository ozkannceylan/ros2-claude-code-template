# ROS 2 + Gazebo Clean Architecture Project — Agent Context

This file is the persistent orientation note Cursor and Grok Build read
on every session from `AGENTS.md` at the repository root. Keep it short;
deep content lives in `.cursor/skills/`, `.cursor/rules/`, and
`.cursor/agents/`. Claude Code still reads the parallel tree under
`.claude/` (`CLAUDE.md`, rules, skills, commands, agents). When you add
an asset, update both trees so the two setups stay equivalent.

## What this template is

A reusable agent configuration for **two adjacent worlds** that
robotics teams routinely cross between:

1. **ROS 2 / Nav 2** workspaces (Python + C++) that follow **Clean
   Architecture** — colcon, ament, pluginlib.
2. **Gazebo Sim (`gz-sim`)** source trees (C++) that follow the
   **Entity-Component-System** model — cmake / ninja / bazel, plugin
   registration via `GZ_ADD_PLUGIN`.

Both sides ship as **prefix-disambiguated** skills, slash commands and
sub-agents. Cursor and Grok Build load the copies under `.cursor/`.
Claude Code loads the copies under `.claude/`. When you start a session,
pick the prefix that matches the project you're touching:

| Concern                          | ROS 2 side                | gz-sim side               |
|----------------------------------|---------------------------|---------------------------|
| Build                            | `/build`                  | `/gz-build`               |
| Test                             | `/test`                   | `/gz-test`                |
| Lint                             | `/lint`                   | `/gz-lint`                |
| Scaffold a unit                  | `/new-package` / `/new-node` | `/gz-new-component` / `/gz-new-system` |
| Changelog                        | `/changelog`              | `/gz-changelog`           |
| Pre-PR review agent              | `ros2-style-reviewer`     | `gz-style-reviewer`       |
| Architectural advisor            | `clean-arch-architect`    | `ecs-architect`           |
| Architecture rule of thumb       | "domain has no ROS deps"  | "data in components, behaviour in systems" |

## Project layout

A package generated through `/new-package` follows:

```
src/<pkg>/<pkg>/
├── domain/           # entities, value objects, ports (no ROS deps)
├── application/      # use cases (depends only on domain)
├── infrastructure/   # rclpy / rclcpp nodes, TF, repositories
└── presentation/     # CLI, launch entrypoints
```

For C++ the same separation lives under `include/<pkg>/<layer>/` and
`src/<layer>/`.

## Where things live

| You need to … | Look at |
|---------------|---------|
| Understand layer boundaries           | `.cursor/rules/clean_architecture.mdc` |
| Bootstrap a whole workspace from zero | `.cursor/commands/new-workspace.md` + `.cursor/skills/new_ros2_workspace/SKILL.md` |
| Add a new package                     | `.cursor/commands/new-package.md` + `.cursor/skills/new_ros2_package/SKILL.md` |
| Add a node                            | `.cursor/commands/new-node.md` + `.cursor/skills/ros2_node_creation/SKILL.md` |
| Add a lifecycle node                  | `.cursor/skills/ros2_lifecycle/SKILL.md` |
| Add a launch file                     | `.cursor/commands/new-launch.md` + `.cursor/skills/ros2_launch_config/SKILL.md` |
| Add a Nav 2 plugin                    | `.cursor/commands/new-nav2-plugin.md` + `.cursor/skills/new_nav2_plugin/SKILL.md` |
| Pick QoS / topic naming               | `.cursor/rules/ros2_communication.mdc` |
| Write tests                           | `.cursor/rules/testing.mdc` + `.cursor/skills/ros2_testing/SKILL.md` |
| Write a ros2_control controller       | `.cursor/rules/ros2_control_architecture.mdc` + `.cursor/skills/ros2_controller_creation/SKILL.md` |
| Look up a ros2_controllers package    | `.cursor/rules/ros2_controllers_reference.mdc` (full catalog) |
| Write a ros2_control hardware component / bring up a robot | `.cursor/skills/ros2_control_hardware_interface/SKILL.md` + `.cursor/rules/ros2_control_demos.mdc` |
| Find a runnable ros2_control example   | `.cursor/rules/ros2_control_demos.mdc` (17-example map) |
| Write a behavior-tree node (BT.CPP / ROS 2) | `.cursor/rules/behaviortree_cpp.mdc` + `.cursor/rules/behaviortree_ros2.mdc` + `.cursor/skills/behaviortree_node_creation/SKILL.md` |
| Bridge a VDA 5050 fleet interface     | `.cursor/rules/vda5050_protocol.mdc` + `.cursor/skills/vda5050_integration/SKILL.md` |
| Look up any VDA 5050 message/field    | `.cursor/rules/vda5050_messages.mdc` (complete spec) |
| Generate VDA 5050 code (which format?) | `.cursor/rules/vda5050_implementation_formats.mdc` (pydantic / ROS msg / C++ idioms + v2→v3 diffs) |
| Design something — which layer?       | Agent `clean-arch-architect` |
| Review a diff before PR               | Agent `ros2-style-reviewer` |
| Add a new command / skill / agent / rule | `.cursor/skills/extending_cursor_config/SKILL.md` + `/new-command` `/new-skill` `/new-agent` |

## Slash commands

| Command | Purpose |
|---------|---------|
| `/build [pkg]`            | `colcon build` wrapper, `--symlink-install`, `RelWithDebInfo`. |
| `/test [pkg] [filter]`    | `colcon test` + `test-result --all` with a clean summary. |
| `/lint [--all|files]`     | `pre-commit` + ament linters on changed files. |
| `/new-workspace <path> [prefix]` | Bootstrap a complete colcon workspace from zero. |
| `/new-package <name> <py|cpp>` | Scaffold a Clean Architecture package. |
| `/new-node <pkg> <name> <kind> <lang>` | Scaffold a node. |
| `/new-launch <pkg> <name>`      | Scaffold a modular launch file. |
| `/new-nav2-plugin <kind> <Class>` | Scaffold a Nav 2 plugin. |
| `/new-controller <pkg> <Class> <plain\|chainable\|broadcaster>` | Scaffold a ros2_control controller / broadcaster. |
| `/new-hardware <pkg> <Class> <system\|actuator\|sensor>` | Scaffold a ros2_control hardware component + URDF + bringup. |
| `/new-bt-node <pkg> <Class> <kind>` | Scaffold a BehaviorTree.CPP / BehaviorTree.ROS2 leaf node. |
| `/new-vda5050-connector <pkg> [py\|cpp] [fleet\|robot]` | Scaffold a Clean-Architecture VDA 5050 connector. |
| `/new-skill <name>` / `/new-command <name>` / `/new-agent <name>` | Extend both the `.cursor/` and `.claude/` configs with a new asset. |
| `/changelog [base] [pkg]` | Generate a CHANGELOG.rst block from commits. |
| `/gz-build [extra cmake args]` | `cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=RelWithDebInfo` + build. |
| `/gz-test [ctest regex]`  | `ctest --test-dir build` filtered by name. |
| `/gz-lint [--all\|files]` | `pre-commit` over changed-vs-main in a gz-* repo. |
| `/gz-new-component <Name>` | Scaffold an ECS component header. |
| `/gz-new-system <name> [Class]` | Scaffold a full gz-sim system plugin. |
| `/gz-changelog [base]`    | Generate a Changelog.md block from commits. |

`.cursor/commands/ros2.md` and `.cursor/commands/nav2.md` are reference cards.
Invoke them as `/ros2` and `/nav2`, or read the files when you need the cheatsheet.

## Sub-agents

Delegate by the agent's `name`. In Cursor that is the Task tool; in Grok
Build it is a project subagent. Definitions are `.cursor/agents/<name>.md`
(`model: inherit`, `readonly: true`). Claude Code's copies stay in
`.claude/agents/`.

| Agent | When to use |
|-------|-------------|
| `ros2-style-reviewer` | Before opening a ROS 2 PR — Clean Architecture, lifecycle, QoS, pluginlib, tests, build manifests. |
| `clean-arch-architect`| Before writing ROS 2 code — node vs use case, topic vs service vs action, compose vs split. |
| `gz-style-reviewer`   | Before opening a gz-sim PR — ECS conventions, `GZ_ADD_PLUGIN`, CMake/Bazel parity, Migration.md / Changelog.md drift. |
| `ecs-architect`       | Before writing gz-sim code — where new state lives (component vs PImpl), which system phase, threading. |
| `vda5050-reviewer`    | Before opening a VDA 5050 connector PR — protocol compliance (topics, QoS, header, base/horizon, action state machine, schemas) + bridge Clean Architecture. |
| `ros2-controllers-reviewer` | Before opening a ros2_control controller / broadcaster / hardware-component PR — lifecycle, command/state interface config, `update()`/`read()`/`write()` real-time safety, `generate_parameter_library`, pluginlib export, chainable correctness, URDF bringup, tests. |
| `behaviortree-reviewer` | Before opening a BehaviorTree.CPP / BehaviorTree.ROS2 PR — node base-class choice, non-blocking ticks, ports/blackboard typing, factory/plugin registration, XML v4, ROS 2 wrapper contract. |

## Skills index

### ROS 2 core

| Skill                  | Topic |
|------------------------|-------|
| `ros2_node_creation`   | Clean-arch compliant node (Py/C++) |
| `ros2_lifecycle`       | Managed lifecycle nodes |
| `ros2_messaging`       | Pub/Sub, thread-safe buffers, synchronization |
| `ros2_service_action`  | Service/Action server + client wrappers |
| `ros2_launch_config`   | Modular launch files |
| `ros2_transforms`      | TF2 wrappers without leaking `geometry_msgs` into domain |
| `ros2_diagnostics`     | `diagnostic_updater` integration |
| `ros2_bag`             | rosbag2 record / replay |
| `ros2_testing`         | Unit, integration, launch_testing |
| `new_ros2_package`     | Scaffold recipe for `/new-package` |
| `new_ros2_workspace`   | Bootstrap a whole colcon workspace from zero (`/new-workspace`) |

### Nav 2

| Skill                   | Topic |
|-------------------------|-------|
| `nav2_core_interfaces`  | Controller / GlobalPlanner / Smoother / GoalChecker / ProgressChecker / Behavior bases |
| `nav2_controllers`      | DWB (13 critics), MPPI (11 critics), RPP, Graceful, Rotation Shim |
| `nav2_planners`         | NavFn, SMAC (2D / Hybrid-A* / Lattice), Theta*, Route Server |
| `nav2_behavior_tree`    | 82 BT nodes, 15 default trees |
| `nav2_costmap`          | Static, Obstacle, Voxel, Inflation, Range, Denoise + filters |
| `nav2_localization`     | AMCL, Map Server |
| `nav2_servers`          | Lifecycle Manager, Velocity Smoother, Collision Monitor, Docking, Following, Python API |
| `new_nav2_plugin`       | Scaffold recipe for `/new-nav2-plugin` |

### ros2_control

| Skill                       | Topic |
|-----------------------------|-------|
| `ros2_controller_creation`  | Write/extend a ros2_control controller or broadcaster (base class, interfaces, lifecycle, RT-safe `update()`, params, pluginlib) |
| `ros2_control_hardware_interface` | Write a hardware component (System/Actuator/Sensor) + URDF `<ros2_control>` + bringup (from ros2_control_demos) |

### Behavior trees

| Skill                          | Topic |
|--------------------------------|-------|
| `behaviortree_node_creation`   | Write a BT leaf node — plain BehaviorTree.CPP (Sync/Stateful/Condition) or BehaviorTree.ROS2 wrappers (action/service/topic), ports, registration, XML v4 |

### Fleet interface

| Skill                  | Topic |
|------------------------|-------|
| `vda5050_integration`  | Bridge a VDA 5050 v3.0.0 fleet-control interface (MQTT/JSON) onto Nav 2 under Clean Architecture |

### gz-sim / Gazebo

| Skill              | Topic |
|--------------------|-------|
| `gz-build`         | cmake / ninja, colcon, bazel build recipes for gz-sim |
| `gz-test`          | ctest filters, gtest binary directly, headless / xvfb, performance |
| `gz-ecs-overview`  | The Server / SimulationRunner / ECM / System loop in 5 minutes |
| `new-component`    | Component header template (with or without custom serializer) |
| `new-system`       | Full system plugin scaffold — header, source, CMake, plugin registration, integration test |

### Meta — extending this template

| Skill                     | Topic |
|---------------------------|-------|
| `extending_cursor_config` | Author a new rule, skill, command, or agent for both the `.cursor/` and `.claude/` configs, and index it (`/new-skill`, `/new-command`, `/new-agent`) |

## Rules

| Rule file               | What it constrains |
|-------------------------|--------------------|
| `.cursor/rules/clean_architecture.mdc` | Layer dependencies; what is allowed to import what |
| `.cursor/rules/ros2_general.mdc`       | Project-wide ROS 2 prescriptions |
| `.cursor/rules/ros2_nodes.mdc`         | Node design (lifecycle, callback groups, parameters) |
| `.cursor/rules/ros2_communication.mdc` | Topic naming, QoS, custom interfaces |
| `.cursor/rules/testing.mdc`            | Unit / integration / launch coverage requirements |
| `.cursor/rules/nav2_architecture.mdc`  | Nav 2 system diagram, data flow |
| `.cursor/rules/nav2_parameters.mdc`    | Canonical Nav 2 parameter reference |
| `.cursor/rules/nav2_msgs_reference.mdc`| Nav 2 msgs / srvs / actions |
| `.cursor/rules/ros2_control_architecture.mdc` | ros2_control framework — controller_manager, lifecycle, command/state interfaces, chainable controllers, RT rules |
| `.cursor/rules/ros2_controllers_reference.mdc`| ros2_controllers package catalog (all controllers + broadcasters) |
| `.cursor/rules/ros2_control_demos.mdc` | ros2_control_demos catalog (17 examples) + hardware-component & bringup learning map |
| `.cursor/rules/behaviortree_cpp.mdc`   | BehaviorTree.CPP v4 core — node hierarchy, NodeStatus, factory, ports/blackboard, XML v4, loggers |
| `.cursor/rules/behaviortree_ros2.mdc`  | BehaviorTree.ROS2 — action/service/topic wrappers + TreeExecutionServer |
| `.cursor/rules/vda5050_protocol.mdc`   | VDA 5050 v3.0.0 fleet interface — MQTT topics, message overview, action state machine |
| `.cursor/rules/vda5050_messages.mdc`   | VDA 5050 v3.0.0 **complete** message spec (all 8 messages, every field) + communication processes |
| `.cursor/rules/vda5050_implementation_formats.mdc` | VDA 5050 code-gen format analysis — 3 reference idioms (pydantic / ROS `.msg`+bridge / C++ structs) + v2→v3 differences |
| `.cursor/rules/robot_specific.mdc`     | Robot-level overrides — replace per project |

## Conventions worth remembering

* **Domain code does not import `rclpy`, `rclcpp`, or any `*_msgs`
  package.** If it needs ROS, it is not domain.
* **Lifecycle by default** for anything owning a resource (sensor,
  actuator, costmap, hardware bridge).
* **`declare_parameter` for every parameter** — silent
  `get_parameter` on undeclared names is a bug.
* **QoS matches semantics**: sensor data = best-effort, commands =
  reliable, latched config = transient-local.
* **Tests run via `colcon test`**; never `sleep(N)` to synchronize —
  use futures, conditions, or `launch_testing.ReadyToTest`.
* **Pluginlib aliases never change** once a release is cut.

## Common commands

```bash
# Bring the workspace up
colcon build --symlink-install
source install/setup.bash

# Quick check
colcon test --packages-select <pkg>
colcon test-result --all

# Bringup
ros2 launch nav2_bringup tb3_simulation_launch.py
```

See `.cursor/commands/ros2.md` and `.cursor/commands/nav2.md` for the
full reference card.


## How rules load

Six foundational rules are always included: `clean_architecture`,
`ros2_general`, `ros2_nodes`, `ros2_communication`, `testing`, and
`robot_specific`.

Nav 2, ros2_control, BehaviorTree, and VDA 5050 rules are included when
their description matches the task or a file in context matches their
globs. Before answering or editing in those domains, read the matching
file under `.cursor/rules/` when it is not already in context. Use the
rule for constraints and the matching skill for the procedure.

Gazebo guidance lives in the `gz-ecs-overview`, `gz-build`, `gz-test`,
`new-component`, and `new-system` skills. This template has no separate
Gazebo rule file.

## Environment

Claude Code applies `.claude/settings.json` in Claude Code sessions. In
Cursor and Grok Build, use the environment below unless the user says
otherwise:

* `ROS_DISTRO=humble`
* `RMW_IMPLEMENTATION=rmw_fastrtps_cpp`
* `GZ_VERSION=harmonic`

Shell work that belongs to this template: `colcon`, `ros2`, `rosdep`,
`vcs`, `rviz2`, `rqt` and the rqt tools, `ament_*` linters, `pre-commit`,
`clang-format`, `clang-tidy`, `pytest`, `cmake`, `ninja`, `ctest`,
`bazel build` / `bazel test` / `bazel query`, `gz sim`, `gz topic`,
`gz model`, `gz log`, `gz service`, `gz param`, `cppcheck`, and
`xvfb-run`.

Ask before `git push` or before deleting `build/`, `install/`, or `log/`.
Out of bounds: `sudo`, `docker`, `git push --force`, `git reset --hard`,
`rm -rf /`, and reading `.env` or `~/.ssh`.

## Keeping both setups in sync

A new rule, skill, command, or agent is written twice: once under
`.cursor/` (this file's paths) and once under `.claude/` (Claude Code
paths and frontmatter). Index the addition in this file and in
`.claude/CLAUDE.md`. Follow `.cursor/skills/extending_cursor_config/SKILL.md`.

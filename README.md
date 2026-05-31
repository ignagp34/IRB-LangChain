<div align="center">
  <h1>Cognitive Industrial Sorting Cobot — ABB IRB-120</h1>
  <p><strong>A natural-language driven vision-action loop on ROS 2 Humble.</strong></p>
  <p>RI_26 master's final project · Ignacio González Périz</p>
</div>

> **Derivative work.** This repository is a fork of
> [IFRA-Cranfield/irb120_PoseEstimation](https://github.com/IFRA-Cranfield/irb120_PoseEstimation)
> (Apache-2.0) that adds a cognitive layer (`irb120pe_cognitive` and
> `irb120pe_cognitive_interfaces`) on top of the IFRA upstream packages. The
> original deterministic IRB-120 pick-and-place still works unchanged.
> All upstream authors and licenses are preserved — see
> [`LICENSE`](./LICENSE), [`NOTICE`](./NOTICE) and
> [Acknowledgments](#acknowledgments).

---

## Table of contents

- [What it does](#what-it-does)
- [Quickstart (TL;DR)](#quickstart-tldr)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Running the demo](#running-the-demo)
- [LLM provider configuration](#llm-provider-configuration)
- [Configuration reference](#configuration-reference)
- [Architecture](#architecture)
- [Repository layout](#repository-layout)
- [Tests](#tests)
- [Troubleshooting (runtime gotchas)](#troubleshooting-runtime-gotchas)
- [License](#license)
- [Cite](#cite)
- [Acknowledgments](#acknowledgments)

---

## What it does

A ROS 2 (Humble) sorting cell where an **LLM actually drives the behavior**.
The reasoning node takes a natural-language instruction (e.g. *"arrange the
cubes in a line by color from white to black to blue"*, *"stack the black
cube on top of the white"*, *"coloca el azul en el slot de la derecha"*),
reads YOLOv8 detections, picks per-cube target poses, and executes
pick-and-place via MoveIt 2 in Gazebo Classic. After every placement a
**closed-loop verification** step reads the cube's true pose from Gazebo
and reports honest success or failure — which is what makes stacking
reliable (no false positives when occluded). The LLM is mandatory: the
deterministic code path cannot produce those target poses on its own.

```text
natural language → reasoning (LangChain) ──(tools)──▶ perception (YOLOv8)
                                                  │
                                                  ▼
                                       action_adapter ──▶ MoveIt 2 / Gazebo
                                                  │
                                                  ▼
                                      verify (Gazebo ground-truth pose)
                                                  │
                                                  ▼
                                  honest ✅ / ❌ back to the chat
```

---

## Quickstart (TL;DR)

Assumes you already have **Ubuntu 22.04** (WSL2 is fine) with **ROS 2
Humble**, **MoveIt 2** and **Gazebo Classic** working. If not, see
[Prerequisites](#prerequisites).

```bash
# 1. Clone the workspace and its sibling IFRA dependencies
mkdir -p ~/irb120_ws/src && cd ~/irb120_ws/src
git clone --branch humble https://github.com/ignagp34/IRB.git irb120_PoseEstimation
git clone https://github.com/IFRA-Cranfield/IFRA_LinkAttacher.git
git clone https://github.com/IFRA-Cranfield/ros2_SimRealRobotControl.git

# 2. Python deps — PIN langchain<1 (the 1.x rewrite removed the agents API used here)
pip install --user \
  "langchain<1" "langchain-openai<1" "langchain-ollama<1" "langchain-huggingface<1" \
  ultralytics

# 3. Build (skip ros2srrc_execution — not needed by the cognitive demo)
cd ~/irb120_ws
source /opt/ros/humble/setup.bash
colcon build --symlink-install --packages-skip ros2srrc_execution
source install/setup.bash

# 4. (Optional) Real LLM via OpenRouter — persist the key so every terminal has it
echo 'export OPENROUTER_API_KEY="sk-or-v1-..."' >> ~/.bashrc && source ~/.bashrc

# 5. Launch the cognitive demo (Gazebo + MoveIt + perception + reasoning)
ros2 launch irb120pe_cognitive cognitive_arrangement_demo.launch.py \
  llm_provider:=openrouter llm_model:=anthropic/claude-sonnet-4.5

# 6. In another terminal: spawn the three cubes
bash $(ros2 pkg prefix irb120pe_cognitive)/share/irb120pe_cognitive/scripts/spawn_cubos.sh

# 7. In a third terminal: chat with the robot
ros2 run irb120pe_cognitive chat_client
🤖 > Coloca el cubo azul en el slot azul de la derecha
🤖 > Apila el cubo negro encima del blanco
🤖 > Ordena los cubos por color de blanco a negro a azul
```

**Tip:** install `terminator` (`sudo apt install -y terminator`) and split it
into three panes so you keep the whole demo in one window.

---

## Prerequisites

- **Ubuntu 22.04** native, or **WSL2 with WSLg** on Windows 11.
- **ROS 2 Humble** desktop install.
- **MoveIt 2** for Humble.
- **Gazebo Classic** + `gazebo_ros` packages.
- **Python ≥ 3.10**, with `pip`.

Detailed WSL setup is in
[`docs/setup_wsl_ubuntu22.md`](docs/setup_wsl_ubuntu22.md). Short version,
once you are inside Ubuntu:

```bash
sudo apt update
sudo apt install -y \
  ros-humble-desktop ros-humble-moveit ros-humble-gazebo-ros-pkgs \
  python3-colcon-common-extensions python3-rosdep python3-vcstool \
  python3-opencv python3-pip terminator
```

---

## Installation

### 1. Clone the workspace

Put everything under `~/irb120_ws/src/` — keep the workspace inside the WSL
Linux filesystem (do **not** put it under `/mnt/c/...` or OneDrive: git
objects get corrupted when the host syncs the `.git` directory mid-write).

```bash
mkdir -p ~/irb120_ws/src && cd ~/irb120_ws/src
git clone --branch humble https://github.com/ignagp34/IRB.git irb120_PoseEstimation
git clone https://github.com/IFRA-Cranfield/IFRA_LinkAttacher.git
git clone https://github.com/IFRA-Cranfield/ros2_SimRealRobotControl.git
```

### 2. Python dependencies — pin LangChain < 1

The reasoning node uses the **classic agents API**
(`langchain.agents.initialize_agent`, `AgentType`,
`langchain.tools.StructuredTool`) which **LangChain 1.x removed**. An
unpinned `pip install langchain ...` will pull 1.x and the chat will fail
at runtime with a misleading *"LangChain is not installed"*. Pin to the
last 0.x line:

```bash
pip install --user \
  "langchain<1" "langchain-openai<1" "langchain-ollama<1" "langchain-huggingface<1" \
  ultralytics
```

### 3. Build

```bash
cd ~/irb120_ws
source /opt/ros/humble/setup.bash
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install --packages-skip ros2srrc_execution
source install/setup.bash
```

### 4. Verify

```bash
colcon test --packages-select irb120pe_cognitive irb120pe_cognitive_interfaces
colcon test-result --verbose
```

Expected: **47 tests, 0 failures**. One ROS dry-run e2e
(`test_arrangement_e2e_dry_run`) is known-flaky on cold runs due to a
perception-timing race in the test harness; it passes on retry.

---

## Running the demo

Three panels in terminator. Every panel needs ROS and the workspace sourced
— to avoid retyping it, add these two lines to your `~/.bashrc`:

```bash
source /opt/ros/humble/setup.bash
source ~/irb120_ws/install/setup.bash
```

### Panel 1 — bring up the cell

```bash
ros2 launch irb120pe_cognitive cognitive_arrangement_demo.launch.py \
  llm_provider:=openrouter llm_model:=anthropic/claude-sonnet-4.5
```

Starts Gazebo, MoveIt 2, perception, planning-scene sync, the action
adapter and the LangChain reasoning node. Wait ~1–2 minutes.

### Panel 2 — spawn the cubes

```bash
bash $(ros2 pkg prefix irb120pe_cognitive)/share/irb120pe_cognitive/scripts/spawn_cubos.sh
```

Drops three cubes at canonical positions. **Use canonical names**
(`WhiteCube` / `BlackCube` / `BlueCube`): `/ATTACHLINK` asks Gazebo for the
model under that exact name; a custom `--name blue_1` will make every
grab fail.

Need a cube somewhere specific? Keep it in the reachable envelope
(`x ≈ 0.45–0.55, y ≈ 0.30–0.60, z = 0.90`):

```bash
ros2 run irb120pe_cognitive gazebo_cube_helper spawn \
  --cube BlueCube --name BlueCube --x 0.50 --y 0.35 --z 0.90 --replace
```

### Panel 3 — chat with the robot

```bash
ros2 run irb120pe_cognitive chat_client
```

The reasoning node keeps the last **6 turns** of context:

```text
🤖 > Coge el cubo azul
🤖 > Ahora ponlo en el slot de la derecha
🤖 > Apila el negro encima del blanco
🤖 > Ordena los cubos por color de blanco a negro a azul
🤖 > salir
```

Watch the LLM live: `ros2 topic echo /irb120pe/reasoning/trace`
Query perception on demand: `ros2 service call /irb120pe/perception/get_detected_objects irb120pe_cognitive_interfaces/srv/GetDetectedObjects "{}"`

---

## LLM provider configuration

Default in `cognitive.yaml` is `mock` (no API key, deterministic). Switch
at launch:

```bash
# OpenAI
export OPENAI_API_KEY=sk-...
ros2 launch irb120pe_cognitive cognitive_arrangement_demo.launch.py \
  llm_provider:=openai llm_model:=gpt-4o-mini

# OpenRouter (recommended for the live demo)
export OPENROUTER_API_KEY=sk-or-v1-...
ros2 launch irb120pe_cognitive cognitive_arrangement_demo.launch.py \
  llm_provider:=openrouter llm_model:=anthropic/claude-sonnet-4.5

# Ollama (local, no key)
ros2 launch irb120pe_cognitive cognitive_arrangement_demo.launch.py \
  llm_provider:=ollama llm_model:=llama3.1
```

Recommended models:

- `anthropic/claude-sonnet-4.5` — strongest tool-use. **The older
  `claude-3.5-sonnet` slug has been retired** by OpenRouter (HTTP 404).
- `openai/gpt-4o-mini` — cheap and reliable.
- Any Ollama-served model for free local runs.

`llm_max_tokens` (default **1500**) prevents the OpenAI-compatible client
from reserving the model's full max-output budget — without it,
OpenRouter rejects small balances with **HTTP 402**.

---

## Configuration reference

All parameters live in
[`irb120pe_cognitive/config/cognitive.yaml`](irb120pe_cognitive/config/cognitive.yaml).
Most are tunable **at runtime** with `ros2 param set`.

| Parameter | Default | What it does |
|---|---|---|
| `yolo_confidence` | `0.5` | YOLOv8 threshold. Lower accepts noise/duplicates; higher may drop borderline detections. |
| `moveit_transit_z` | `1.20` | Tool0 height while carrying a cube. Higher → better clearance over neighbours; lower → better reachability at far cubes. |
| `place_z_offset_from_object` | `0.17` | Tool0-to-cube vertical offset at place. Lower → cube released closer to the destination. |
| `place_release_clearance` | `0.005` | Tiny gap above target where the gripper opens (cube settles by gravity). Key for stable stacking. |
| `verify_placement` | `true` | Closed-loop check: after placing, read the cube's true pose from `/gazebo/get_entity_state` and confirm within `verify_position_tolerance`. Best-effort, non-fatal, solves stacking occlusion. |
| `verify_position_tolerance` | `0.05` | Tolerance (m) for the verification check. |
| `verify_settle_sec` | `0.8` | Settle time before reading the verification pose. |
| `llm_max_tokens` | `1500` | Cap on response tokens. Prevents OpenRouter HTTP 402. |
| `llm_max_iterations` | `8` | Cap on agent tool-call steps so the LLM always terminates. |
| `conversation_history_turns` | `6` | Last N turns kept as context for multi-turn references. |
| `moveit_extra_collision_object_ids` | `[sticker_1, sticker_2, sticker_3]` | Non-cube perceived objects added to the MoveIt scene as collision obstacles. |

Live tuning examples:

```bash
ros2 param set /irb120pe_action_adapter moveit_transit_z 1.15
ros2 param set /irb120pe_action_adapter verify_placement false
ros2 param set /irb120pe_cognitive_perception yolo_confidence 0.45
ros2 param set /irb120pe_langchain_reasoning llm_max_iterations 5
```

---

## Architecture

```text
perception_node ──(Detection2DArray + GetDetectedObjects)──┐
                                                           ▼
planning_scene_sync_node ─(ApplyPlanningScene)─▶ MoveIt Planning Scene
                                                           ▲
langchain_reasoning_node ──(MoveArm / PickAndPlace /       │
                            ArrangeObjects / verify)───────┘
        │
        └── ExecuteInstruction srv ──▶ action_adapter_node
                                          ├── /move_action (MoveIt 2)
                                          ├── gripper_cmd actions
                                          ├── /ATTACHLINK & /DETACHLINK   (IFRA)
                                          └── /gazebo/get_entity_state    (verify)
```

Strict module boundaries: every motion target is validated against
`workspace_limits`; the LLM cannot bypass the tool contract; the
closed-loop verification runs inside the action adapter after the motion
completes, so it can never break a working demo even when it reports a
failure.

---

## Repository layout

| Package | Purpose |
|---|---|
| `irb120pe_gazebo` | URDF/SDF, Gazebo world, cube models, ROS 2 controllers |
| `irb120pe_moveit2` | MoveIt 2 configuration and `moveit2.launch.py` |
| `irb120pe_bringup` | Real-robot bringup (not used by the cognitive demo) |
| `irb120pe_detection` | Legacy IFRA pick-and-place + YOLOv8 weights |
| `irb120pe_cognitive_interfaces` | Custom msgs/srvs (`DetectedObject`, `ExecuteInstruction`, `GetDetectedObjects`, `MoveArm`, `PickAndPlace`, `ArrangeObjects`) |
| `irb120pe_cognitive` | Perception, planning-scene sync, action adapter, arrangement planner, LangChain reasoning, **chat client**, e2e validator, **`scripts/spawn_cubos.sh`** |

---

## Tests

Three layers (a change is done only when L1 + L2 pass, and any
motion-touching change has an L3 PASS):

1. **Pure-Python unit tests** — `test_validation.py`,
   `test_arrangement_planner.py`, `test_target_pose_validation.py`.
2. **ROS dry-run e2e** — `test/test_arrangement_e2e_dry_run.py`.
3. **Live runtime e2e** — `arrangement_e2e_validator`, produces
   `summary.txt` (PASS/FAIL) + CSV trajectories.

```bash
# L1 + L2
colcon test --packages-select irb120pe_cognitive irb120pe_cognitive_interfaces
colcon test-result --verbose
# expected: 47 tests, 0 failures

# L3 against the running demo
ros2 run irb120pe_cognitive arrangement_e2e_validator --output-dir ./evidence/arrangement
cat ./evidence/arrangement/summary.txt    # must say PASS
```

---

## Troubleshooting (runtime gotchas)

- **"LangChain is not installed"** but `pip list` shows it: you have **1.x**. Pin to `<1`.
- **OpenRouter HTTP 402** with credit left: the client reserved the model's full max-output. `llm_max_tokens` (default 1500) caps it.
- **OpenRouter HTTP 404 "No endpoints found"**: model slug retired. Use `anthropic/claude-sonnet-4.5`.
- **`/ATTACHLINK` says "model not found"**: you spawned with a non-canonical `--name`. Use `BlueCube` / `BlackCube` / `WhiteCube`.
- **Cube "teleports" on grab**: order is **attach → close gripper** (not close → attach). Re-bond first, squeeze second.
- **Cubes shoot out when stacking**: raise `place_release_clearance` to `0.01–0.02`.
- **Plan rejected mid-transit (collision)**: cubes too close together or `moveit_transit_z` too low. Raise it or spread the cubes wider in `y`.
- **Far blue cube fails intermittently mid-transit**: arm reach limit at high z. Lower `moveit_transit_z` to `1.15` or move blue to `y=0.55`.
- **Verification says FAILED when it visually worked**: raise `verify_position_tolerance` (`0.07`) or disable with `ros2 param set /irb120pe_action_adapter verify_placement false`.
- **`move_group` warns "No 3D sensor plugin(s)…"**: cosmetic. Ignore.
- **Cubes "disappear right after appearing"** on re-spawn: legacy `--replace` race. `spawn_cubos.sh` deletes everything, sleeps 1.5 s, then spawns.
- **Push to GitHub from WSL fails with "could not read Username"**: no credential helper. Simplest: `git config --global credential.helper store`. Or reuse Windows GCM: `git config --global credential.helper "/mnt/c/Program\ Files/Git/mingw64/bin/git-credential-manager.exe"`.

---

## License

Apache-2.0. See [`LICENSE`](./LICENSE) and [`NOTICE`](./NOTICE).

This work is a derivative of
**[IFRA-Cranfield/irb120_PoseEstimation](https://github.com/IFRA-Cranfield/irb120_PoseEstimation)**
(Apache-2.0). All upstream copyrights, author attributions and license
notices are preserved. The cognitive layer (`irb120pe_cognitive` and
`irb120pe_cognitive_interfaces`), the verification loop, the chat client,
the helper scripts and this README were added by
**Ignacio González Périz** for the RI_26 master's final project.

## Cite

IFRA-Cranfield (2023). *Object Detection and Pose Estimation within a
Robot Cell.* URL: <https://github.com/IFRA-Cranfield/irb120_PoseEstimation>

González Périz, I. (2026). *Cognitive Industrial Sorting Cobot — ABB
IRB-120 Vision-Action Loop driven by LangChain (RI_26 final project).*

## Acknowledgments

- **IFRA Group at Cranfield University** — upstream repository and the
  deterministic IRB-120 pick-and-place implementation this work builds
  upon. Authors: Mikel Bueno Viso, Irene Bernardino Sanchez,
  Dr. Seemal Asif, Prof. Phil Webb.
- [ROS 2 Humble](https://docs.ros.org/en/humble/index.html),
  [MoveIt 2 (PickNik)](https://moveit.picknik.ai/humble/index.html),
  [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics),
  [LangChain](https://www.langchain.com/),
  [OpenRouter](https://openrouter.ai/).

<div align="center">
  <h1>Natural-Language Control of an ABB IRB 120 Industrial Robot</h1>
  <p><strong>Robot industrial ABB IRB 120 · validado en simulación (Gazebo)</strong></p>
  <p>LLM agent with tools (LangChain) + YOLOv8 perception + MoveIt 2 motion planning on ROS 2 Humble,<br>
  with closed-loop verification of every placement.</p>
  <p>
    <img alt="License: Apache-2.0" src="https://img.shields.io/badge/license-Apache--2.0-blue.svg">
    <img alt="ROS 2 Humble" src="https://img.shields.io/badge/ROS%202-Humble-22314E.svg">
    <img alt="Python 3.10+" src="https://img.shields.io/badge/python-3.10%2B-3776AB.svg">
    <img alt="Simulation: Gazebo Classic" src="https://img.shields.io/badge/validated%20in-Gazebo%20(simulation)-orange.svg">
  </p>
  <p>Ignacio González Peris · Máster Universitario en Inteligencia Artificial · Universidad Loyola Andalucía · 2026</p>
</div>

> **Resumen (ES).** Capa cognitiva propia sobre un proyecto open source de
> pick-and-place de IFRA-Cranfield: un agente LLM con herramientas recibe una
> instrucción en lenguaje natural ("ordena los cubos de blanco a negro a azul"),
> consulta las detecciones de YOLOv8, decide la posición destino de cada cubo y
> ejecuta el pick-and-place con MoveIt 2 sobre un **robot industrial ABB IRB 120**.
> Tras cada colocación, un paso de verificación en lazo cerrado comprueba la
> posición final real del cubo. Todo el trabajo está **validado en simulación
> (Gazebo)**; no se ha probado en el robot físico.

> **Derivative work.** This repository builds on
> [IFRA-Cranfield/irb120_PoseEstimation](https://github.com/IFRA-Cranfield/irb120_PoseEstimation)
> (Apache-2.0) and adds a cognitive layer (`irb120pe_cognitive` and
> `irb120pe_cognitive_interfaces`) on top of the IFRA upstream packages. The
> original deterministic IRB 120 pick-and-place still works unchanged.
> All upstream authors and licenses are preserved — see
> [`LICENSE`](./LICENSE), [`NOTICE`](./NOTICE) and
> [Acknowledgments](#acknowledgments).

---

## Table of contents

- [Problem](#problem)
- [What I built vs. the IFRA base](#what-i-built-vs-the-ifra-base)
- [How it works](#how-it-works)
- [Results](#results)
- [Demo](#demo)
- [How to run it](#how-to-run-it)
- [Limitations](#limitations)
- [From simulation to the real robot](#from-simulation-to-the-real-robot)
- [Context](#context)
- [License](#license)
- [Cite](#cite)
- [Acknowledgments](#acknowledgments)

---

## Problem

Reprogramming an industrial robot cell for a new sorting or arrangement task
usually means editing robot code or teach-pendant points, which takes an
expert and stops the cell. This project explores whether an operator could
instead give the task in plain language ("put the blue cube in the right-hand
slot", "stack the black cube on the white one") and have the cell plan and
execute it safely: the LLM proposes *what* to do, while perception, workspace
limits, motion planning and a final position check decide *whether* it was
actually done.

---

## What I built vs. the IFRA base

| | IFRA-Cranfield upstream (reused) | Added in this repository (my work) |
|---|---|---|
| Robot model and cell | IRB 120 URDF/SDF, Gazebo world, cube models, controllers (`irb120pe_gazebo`) | — |
| Motion planning | MoveIt 2 configuration (`irb120pe_moveit2`) | Action adapter that turns validated target poses into MoveIt 2 goals, gripper and attach/detach calls |
| Perception | YOLOv8 weights and the deterministic detection + pick-and-place scripts (`irb120pe_detection`) | ROS 2 perception node exposing detections as a service, and planning-scene sync so detected cubes become MoveIt collision objects |
| Decision making | Fixed, scripted pick-and-place routine | LangChain agent with typed tools (`MoveArm`, `PickAndPlace`, `ArrangeObjects`, perception query), multi-turn chat client, arrangement planner |
| Safety and verification | — | Workspace-limit validation of every motion target; closed-loop verification of the final cube pose after each placement |
| Real-robot bringup | `irb120pe_bringup` (ABB driver config) | — (not used by the cognitive layer) |
| Testing | — | 47 unit and ROS dry-run tests, live end-to-end validators and the evidence in [`docs/validation/`](docs/validation/) |

Custom messages and services live in `irb120pe_cognitive_interfaces`
(`DetectedObject`, `ExecuteInstruction`, `GetDetectedObjects`, `MoveArm`,
`PickAndPlace`, `ArrangeObjects`).

---

## How it works

A ROS 2 (Humble) sorting cell where an **LLM actually drives the behavior**.
The reasoning node takes a natural-language instruction (e.g. *"arrange the
cubes in a line by color from white to black to blue"*, *"stack the black
cube on top of the white"*, *"coloca el azul en el slot de la derecha"*),
reads YOLOv8 detections, picks per-cube target poses, and executes
pick-and-place via MoveIt 2 in Gazebo Classic. After every placement a
**closed-loop verification** step reads the cube's true pose from Gazebo
and reports honest success or failure, also when the cube is occluded
(for example, while stacking). The LLM is mandatory: the deterministic code
path cannot produce those target poses on its own.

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

ROS 2 node graph:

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

### Repository layout

| Package | Purpose |
|---|---|
| `irb120pe_gazebo` | URDF/SDF, Gazebo world, cube models, ROS 2 controllers (IFRA) |
| `irb120pe_moveit2` | MoveIt 2 configuration and `moveit2.launch.py` (IFRA) |
| `irb120pe_bringup` | Real-robot bringup (IFRA; not used by the cognitive demo) |
| `irb120pe_detection` | Legacy IFRA pick-and-place + YOLOv8 weights |
| `irb120pe_cognitive_interfaces` | Custom msgs/srvs (`DetectedObject`, `ExecuteInstruction`, `GetDetectedObjects`, `MoveArm`, `PickAndPlace`, `ArrangeObjects`) |
| `irb120pe_cognitive` | Perception, planning-scene sync, action adapter, arrangement planner, LangChain reasoning, **chat client**, e2e validators, **`scripts/spawn_cubos.sh`** |
| `docs/validation/` | Raw evidence (logs, summaries, trajectories) of the validation runs |

---

## Results

All results below come from runs in **simulation (Gazebo Classic)** and are
backed by the files in [`docs/validation/`](docs/validation/).

**Automated tests** — `colcon test` on the cognitive packages:
**47 tests, 0 failures** ([`colcon_test_result.txt`](docs/validation/2026-05-27-final-mock/colcon_test_result.txt)).

**End-to-end arrangement validator** (`arrangement_e2e_validator`) —
instruction: *"Arrange the cubes in a line by color from white to black to
blue"*. The validator spawns three cubes, checks perception and the planning
scene, sends the instruction to the reasoning node, records the end-effector
and cube trajectories and compares the final cube poses with the plan.

| Run (2026-05-27) | LLM provider | Validator checks | Final position error per cube (tolerance 0.06 m) | Evidence |
|---|---|---|---|---|
| Mock (deterministic) | `mock` | 10 / 10 PASS | 0.026 m (all three cubes) | [`final-mock/`](docs/validation/2026-05-27-final-mock/) |
| Real LLM | OpenRouter · `anthropic/claude-3.5-sonnet` | 10 / 10 PASS | 0.026 m (all three cubes) | [`final-openrouter/`](docs/validation/2026-05-27-final-openrouter/) |

In the real-LLM run the agent authored the tool-call sequence itself (one
`arrange_objects` plus three `move_object_to_pose` calls), as recorded in
[`reasoning_trace.jsonl`](docs/validation/2026-05-27-final-openrouter/reasoning_trace.jsonl).
The error is almost entirely along *z* (planned 0.900 m, settled 0.874 m);
the *x–y* deviation is about 3 mm or less.

**Single-cube live validator** (`live_cube_validator`, 2026-05-19): spawn →
detection → planning-scene update → pick-and-place → removal, 8 / 8 checks
PASS ([`summary.txt`](docs/validation/2026-05-19-gazebo-pick-place/validator/summary.txt)).

**Not yet measured:** a success rate over a batch of varied instructions and
a breakdown of failure types. The figures above are two recorded runs of one
instruction, not a statistical evaluation.

<!--
TODO (Ignacio): batch evaluation for the Results table.
  1. Pick N instructions (e.g. N = 20–30) covering: line arrangement by colour,
     single pick-and-place to a slot, stacking, Spanish and English phrasing,
     and a few ambiguous or impossible requests (e.g. a cube out of reach).
  2. For each one, run against the live demo:
       ros2 run irb120pe_cognitive arrangement_e2e_validator \
         --instruction "<instruction>" --output-dir ./evidence/batch/<id>
     (repeat each instruction 2–3 times if time allows).
  3. Report: success rate = runs with "Arrangement E2E validation: PASS" / total,
     the model and date, and a small table of failure types (perception miss,
     planning/collision failure, grasp failure, wrong plan from the LLM,
     verification failure).
  4. Copy the evidence to docs/validation/<date>-batch/ and add one figure
     (e.g. final camera frame with the cubes arranged, or tool0 trajectory plot
     from tool0_trajectory.csv).
  Do not publish a rate that is not backed by those files.
-->

---

## Demo

<!--
TODO (Ignacio): record the demo and uncomment the line below.
  ![Demo: natural-language instruction to verified arrangement in Gazebo](docs/demo.gif)

What to record (30–60 s, Gazebo + chat side by side, e.g. terminator split):
  1. (0–5 s)   Cell in Gazebo with the three cubes spawned.
  2. (5–12 s)  Type the instruction in chat_client, e.g.
               "Ordena los cubos por color de blanco a negro a azul".
  3. (12–20 s) Show the reasoning trace (ros2 topic echo /irb120pe/reasoning/trace)
               with the tool calls and the YOLOv8 detections being queried.
  4. (20–50 s) Arm executing the pick-and-place moves (speed up 2–4x if needed,
               and say so in a caption).
  5. (50–60 s) Verification result in the chat (success per cube).
Tips: add a small "Simulation (Gazebo)" caption; export as GIF under ~10 MB
(e.g. 960 px wide, 10–12 fps) to docs/demo.gif, and upload the full-quality
MP4 to YouTube/LinkedIn and link it here.
-->

A short video of the full loop (instruction → detection → planning →
placement → verification) is being prepared. Meanwhile, the
[validation evidence](#results) documents each step of a complete run.

---

## How to run it

### Quickstart (TL;DR)

Assumes you already have **Ubuntu 22.04** (WSL2 is fine) with **ROS 2
Humble**, **MoveIt 2** and **Gazebo Classic** working. If not, see
[Prerequisites](#prerequisites).

```bash
# 1. Clone this repository and its sibling IFRA dependencies
mkdir -p ~/irb120_ws/src && cd ~/irb120_ws/src
git clone https://github.com/ignagp34/IRB-LangChain.git irb120_PoseEstimation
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

### Prerequisites

- **Ubuntu 22.04** native, or **WSL2 with WSLg** on Windows 11.
- **ROS 2 Humble** desktop install.
- **MoveIt 2** for Humble.
- **Gazebo Classic** + `gazebo_ros` packages.
- **Python ≥ 3.10**, with `pip`.

Full upstream setup steps are in [`INSTALLATION.md`](INSTALLATION.md); a
helper script for WSL is in [`wsl_setup.sh`](wsl_setup.sh). Short version,
once you are inside Ubuntu:

```bash
sudo apt update
sudo apt install -y \
  ros-humble-desktop ros-humble-moveit ros-humble-gazebo-ros-pkgs \
  python3-colcon-common-extensions python3-rosdep python3-vcstool \
  python3-opencv python3-pip terminator
```

### Installation

#### 1. Clone the workspace

Put everything under `~/irb120_ws/src/` — keep the workspace inside the WSL
Linux filesystem (do **not** put it under `/mnt/c/...` or OneDrive: git
objects get corrupted when the host syncs the `.git` directory mid-write).

```bash
mkdir -p ~/irb120_ws/src && cd ~/irb120_ws/src
git clone https://github.com/ignagp34/IRB-LangChain.git irb120_PoseEstimation
git clone https://github.com/IFRA-Cranfield/IFRA_LinkAttacher.git
git clone https://github.com/IFRA-Cranfield/ros2_SimRealRobotControl.git
```

#### 2. Python dependencies — pin LangChain < 1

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

#### 3. Build

```bash
cd ~/irb120_ws
source /opt/ros/humble/setup.bash
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install --packages-skip ros2srrc_execution
source install/setup.bash
```

#### 4. Verify

```bash
colcon test --packages-select irb120pe_cognitive irb120pe_cognitive_interfaces
colcon test-result --verbose
```

Expected: **47 tests, 0 failures**. One ROS dry-run e2e
(`test_arrangement_e2e_dry_run`) is known-flaky on cold runs due to a
perception-timing race in the test harness; it passes on retry.

### Running the demo

Three panels in terminator. Every panel needs ROS and the workspace sourced
— to avoid retyping it, add these two lines to your `~/.bashrc`:

```bash
source /opt/ros/humble/setup.bash
source ~/irb120_ws/install/setup.bash
```

**Panel 1 — bring up the cell**

```bash
ros2 launch irb120pe_cognitive cognitive_arrangement_demo.launch.py \
  llm_provider:=openrouter llm_model:=anthropic/claude-sonnet-4.5
```

Starts Gazebo, MoveIt 2, perception, planning-scene sync, the action
adapter and the LangChain reasoning node. Wait ~1–2 minutes.

**Panel 2 — spawn the cubes**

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

**Panel 3 — chat with the robot**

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

### LLM provider configuration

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

### Configuration reference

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

### Tests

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

### Troubleshooting (runtime gotchas)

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

---

## Limitations

- **Simulation only.** Everything was developed and validated in Gazebo
  Classic. It has not been run on a physical IRB 120.
- **Simulation shortcuts.** Grasping relies on IFRA's `/ATTACHLINK` plugin
  (the cube is rigidly attached to the gripper), and the closed-loop
  verification reads the ground-truth pose from Gazebo — neither exists on
  real hardware.
- **Narrow scene.** Three cubes of known colours, a fixed tray and a limited
  reachable envelope (`x ≈ 0.45–0.55, y ≈ 0.30–0.60`).
- **Small evaluation.** Two recorded end-to-end runs of one instruction plus
  unit/dry-run tests; no batch success rate yet (see [Results](#results)).
- **LLM dependency.** Behavior depends on the model and provider (latency,
  cost, slug changes); the code is pinned to LangChain 0.x.
- **Ageing stack.** Gazebo Classic has reached end-of-life; a port to modern
  Gazebo would be needed for long-term use.

---

## From simulation to the real robot

What would be needed to move this from Gazebo to a physical IRB 120 cell:

1. **Robot interface.** Connect MoveIt 2 to the IRB 120 controller through
   the ABB ROS 2 driver (the upstream `irb120pe_bringup` package is the
   starting point) and re-tune trajectory execution, speeds and tolerances.
2. **Real grasping.** Replace the `/ATTACHLINK` / `/DETACHLINK` simulation
   plugin with the real gripper I/O and add grasp-success detection.
3. **Perception on real images.** Calibrate the camera (intrinsics and
   hand–eye) and retrain or fine-tune YOLOv8 with real images under the
   cell's lighting.
4. **Verification without ground truth.** Replace the Gazebo pose check with
   a perception-based check (re-detect the cube after placing) or another
   sensor.
5. **Safety.** Run inside a guarded cell with reduced speed and an
   emergency stop, keep the workspace limits as a hard layer outside the
   LLM, and add an operator confirmation step before executing an
   LLM-generated plan.
6. **Robustness.** Handle LLM timeouts and provider outages with a safe
   fallback, and log every instruction, plan and result for traceability.

---

## Context

Course project for **Robótica Inteligente (RI_26)**, part of the
**Máster Universitario en Inteligencia Artificial**,
**Universidad Loyola Andalucía** (2026), built on the open-source IFRA-Cranfield
robot cell.

<!-- TODO (Ignacio): add your LinkedIn profile link here. -->

---

## License

Apache-2.0. See [`LICENSE`](./LICENSE) and [`NOTICE`](./NOTICE).

This work is a derivative of
**[IFRA-Cranfield/irb120_PoseEstimation](https://github.com/IFRA-Cranfield/irb120_PoseEstimation)**
(Apache-2.0). All upstream copyrights, author attributions and license
notices are preserved. The cognitive layer (`irb120pe_cognitive` and
`irb120pe_cognitive_interfaces`), the verification loop, the chat client,
the helper scripts and this README were added by
**Ignacio González Peris**.

## Cite

IFRA-Cranfield (2023). *Object Detection and Pose Estimation within a
Robot Cell.* URL: <https://github.com/IFRA-Cranfield/irb120_PoseEstimation>

González Peris, I. (2026). *Natural-Language Control of an ABB IRB 120
Industrial Robot: LLM agent, YOLOv8 and MoveIt 2 validated in simulation.*
URL: <https://github.com/ignagp34/IRB-LangChain>

## Acknowledgments

- **IFRA Group at Cranfield University** — upstream repository and the
  deterministic IRB 120 pick-and-place implementation this work builds
  upon. Authors: Mikel Bueno Viso, Irene Bernardino Sanchez,
  Dr. Seemal Asif, Prof. Phil Webb.
- [ROS 2 Humble](https://docs.ros.org/en/humble/index.html),
  [MoveIt 2 (PickNik)](https://moveit.picknik.ai/humble/index.html),
  [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics),
  [LangChain](https://www.langchain.com/),
  [OpenRouter](https://openrouter.ai/).

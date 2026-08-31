# 6-DOF Intelligent Robotic Arm

**An end-to-end robotics prototype combining custom mechanics, hybrid stepper/servo actuation, ESP32 motion control, calibrated vision, kinematics, guarded execution, and experimental visual-servo manipulation.**

> **Current status - active engineering prototype (2026-08-31).** Homing, manual six-axis motion, red-cube detection, known-size depth estimation, serial control, controller-state verification, and manual cube pickup/drop have been demonstrated. The FK/IK/planning stack executes and passes software regression tests, but its full physical Cartesian accuracy is not validated. The newest visual-servo pick/place controller is implemented as an experiment and has not completed a repeatable autonomous test series.

[Project status](PROJECT_STATUS.md) | [Start here](docs/00_START_HERE.md) | [Architecture](docs/02_system_architecture.md) | [Failures](docs/15_failures_debugging.md) | [Testing](docs/16_testing_validation.md) | [Code inventory](docs/CODE_INVENTORY.md)

## 60-second technical review

If you are reviewing this as a software or robotics engineer:

1. Read the [capability status matrix](PROJECT_STATUS.md) to separate demonstrated, experimental, historical, and missing work.
2. Inspect the [system architecture](docs/02_system_architecture.md) for compute/hardware boundaries and feedback semantics.
3. Review the four core model modules: [`joint_model.py`](software/python/current/joint_model.py), [`forward_kinematics.py`](software/python/current/forward_kinematics.py), [`inverse_kinematics.py`](software/python/current/inverse_kinematics.py), and [`approach_planner.py`](software/python/current/approach_planner.py).
4. Run the [hardware-safe tests](tests/test_core_kinematics.py).
5. Read the [Cartesian miss case study](docs/15_failures_debugging.md#case-7---low-fk-residual-did-not-predict-physical-position).
6. Use the [software-engineering review](docs/SOFTWARE_ENGINEERING_REVIEW.md) for contracts, fault boundaries, and technical debt.

The most important design point is that the repository does not treat internally consistent math as proof of physical accuracy.

## Evidence to add

The package does not contain publishable robot media, so no image is implied here. The highest-value additions are:

| Asset | Recommended path | What it should prove |
|---|---|---|
| Robot overview | `media/robot_overview.jpg` | complete physical build and scale |
| Homing/motion demo | `media/homing_motion.gif` | reference sequence and multi-axis motion |
| Perception demo | `media/red_cube_perception.gif` | live mask, centroid, contour gates, and depth |
| Manual manipulation | `media/manual_pick_drop.gif` | demonstrated pickup/drop behavior |
| Calibration setup | `media/calibration_setup.jpg` | camera mount, target, and frame relationship |

## What I built

I designed and integrated a personal 6-degree-of-freedom arm as a systems-engineering platform. The project spans 3D-printed structure, bearings and shafts, belt reductions, stepper and PWM-servo actuation, power distribution, embedded motion commands, camera calibration, coordinate transforms, joint modeling, search-based inverse kinematics, guarded execution, and perception experiments.

The practical benchmark was deliberately narrowed from general object manipulation to a known 20 mm red cube. That made detection and metric geometry inspectable while exposing the harder integration problem: camera measurements, transforms, joint calibration, mechanism geometry, and physical motion must agree.

## Status by subsystem

| Subsystem | Status | Evidence and boundary |
|---|---|---|
| Mechanical arm and hybrid actuation | **VERIFIED** | physical six-axis prototype; load-bearing stepper axes and servo wrist/gripper |
| Homing and manual motion | **VERIFIED** | recorded project tests; limit/reference workflow and serial commands |
| Red-cube perception | **VERIFIED** | HSV segmentation, contour validation, calibrated 1280 x 720 capture |
| Known-size depth | **EXPERIMENTAL** | implemented with filtering and one empirical scale correction; broader range validation is missing |
| Hand-eye calibration | **EXPERIMENTAL** | collection, solution, and candidate-validation tools exist; end-to-end residuals are not accepted |
| FK / IK / approach planning | **IMPLEMENTED** | deterministic model tests pass; physical model accuracy remains an **OPEN ISSUE** |
| Guarded execution | **VERIFIED / LIMITED** | staged commands and controller-state checks exist; no independent joint feedback |
| Manual cube pick/drop | **VERIFIED** | successful manual runs are recorded in the project evidence |
| Autonomous pick/place | **EXPERIMENTAL** | one-shot Cartesian attempt missed physically; visual-servo redesign is not repeatably validated |
| Learned monocular depth | **HISTORICAL EXPERIMENT** | YOLO, Depth Pro, Depth Anything, and UniDepth trials retained for engineering history |
| ROS 2 | **HISTORICAL / SOURCE MISSING** | earlier Jazzy/WSL2 architecture is documented; the workspace is absent from this snapshot |

The repository uses **VERIFIED**, **EXPERIMENTAL**, **PROPOSED**, **HISTORICAL**, and **OPEN ISSUE** literally. See [PROJECT_STATUS.md](PROJECT_STATUS.md) for the evidence rules.

## System architecture

```mermaid
flowchart LR
  subgraph PC["PC - Python / operator-supervised"]
    CAM[USB camera<br/>1280 x 720] --> DET[HSV cube detection<br/>centroid + contour gates]
    DET --> GEO[Known-size depth<br/>and camera XYZ]
    GEO --> PATH{Control path}
    PATH -->|Planner experiment| TF[Camera-to-gripper-to-base<br/>transform]
    TF --> IK[IK + approach search<br/>FK and margin checks]
    PATH -->|Current experiment| VS[Fresh-frame visual servo<br/>recovery + grasp signature]
    IK --> SAFE[Command gate / staged execution]
    VS --> SAFE
  end
  subgraph EMB["Embedded / electrical"]
    SAFE -->|USB serial, 115200 baud| MCU[ESP32-class controller<br/>parser, homing, limits, PWM]
    MCU --> DRV[TMC2209<br/>STEP / DIR / EN]
    MCU --> PWM[PWM wrist / gripper servos]
  end
  subgraph PLANT["Physical plant"]
    DRV --> ARM[Stepper axes]
    PWM --> ARM
    ARM --> ROBOT[Arm and end effector]
    LIMITS[Limit switches] --> MCU
  end
  MCU -->|STATUS: controller belief| SAFE
  ROBOT -. new image evidence .-> CAM
```

The limit switches support reference and travel handling. `STATUS` reports controller state; because the main axes are open loop, it is not independent proof of physical joint position.

## Perception-to-motion data path

1. Acquire the calibrated raw 1280 x 720 image; fail closed on a mismatched mode.
2. Segment the red target in HSV and reject clipped or implausibly elongated contours.
3. Estimate depth from the projected edge of the known 20 mm cube, then filter samples and apply the current empirical scale correction.
4. For the planner path, back-project the pixel into camera coordinates and compose the hand-eye and FK transforms into the base frame.
5. Search IK/approach candidates, quantize them into actuator units, and verify modeled FK error and limit margin.
6. Gate physical execution, send serial targets, and check reported controller state after each stage.
7. For the newer visual-servo path, discard stale frames and re-measure after small moves; use reversible recovery except where the mechanism's DOF3 constraint prohibits reverse motion.

The experimental Cartesian path composes camera-to-gripper and gripper-to-base homogeneous transforms: `p_B = T_B_G T_G_C p_C`. The implementation also contains an empirically diagnosed base-yaw correction. That correction fixed one local disagreement; it did not validate the full transform chain. See [coordinate frames](docs/11_coordinate_frames.md).

## Hardware

| Component | Role | Interface / note |
|---|---|---|
| Custom 3D-printed arm | structure and joints | bearings, shafts, fasteners, belts/pulleys |
| NEMA 17 steppers | load-bearing joint actuation | open-loop step commands |
| TMC2209 drivers | stepper phase-current control | active-low `EN`, `STEP`, and `DIR` |
| PWM servos | wrist and gripper joints | target pulse width in microseconds |
| ESP32-class controller | hardware-near control | homing, limits, GPIO/PWM, serial parser, state bookkeeping |
| Limit switches | reference/travel sensing | connected to the embedded controller |
| USB camera | target observation | calibrated raw mode: 1280 x 720 at 30 FPS |
| Mean Well LRS-150-12 | actuator power | 12 V, 12.5 A, 150 W project record |
| 12 V-to-5 V buck converter | low-voltage rail | logic/servo supply architecture |
| 20 mm red cube / ArUco targets | benchmark and calibration | constrained target and calibration experiments |

The formal BOM, wiring schematic, CAD exports, final firmware, and ROS workspace were not included in this package. Their placeholder directories say so explicitly.

## Software stack

| Layer | Technologies | Status |
|---|---|---|
| Core modeling/control | Python, NumPy, SciPy, pySerial | implemented |
| Camera and calibrated cube pipeline | OpenCV, PyGrabber | implemented; camera/hardware dependent |
| General perception | Ultralytics/YOLO | historical experiment |
| Learned depth | PyTorch, Depth Pro, Depth Anything V2, UniDepth | historical experiments; separate upstream environments required |
| Embedded control | ESP32, TMC2209, serial protocol | physical interface documented; firmware source absent |
| ROS 2 | Jazzy on Ubuntu 24.04 / WSL2 | earlier architecture only in this snapshot |

## Mechanics and control

The arm uses a hybrid actuator architecture rather than one actuator family at every joint. Load-bearing axes use steppers with belt reductions; wrist/gripper axes use hobby-style PWM servos. Cycloidal reducer work is retained as an earlier design experiment. This split kept the prototype accessible but created calibration, backlash, stiffness, and open-loop-state limitations that the software cannot erase.

High-level Python performs perception, transforms, planning, logging, and operator interaction. The ESP32-side design owns GPIO/PWM, homing, limit handling, and command parsing. The current Python code stages motions, applies modeled bounds, requests `STATUS`, and warns when communication may have failed after motion began. This is risk reduction, not a safety-rated control system.

## Kinematics, planning, and the critical failure

`joint_model.py` maps actuator units to joint angles; `forward_kinematics.py` maps joint state to tool pose; `inverse_kinematics.py` searches constrained candidates; and `approach_planner.py` evaluates stand-off, modeled Cartesian error, motion, and limit margin.

Three hardware-safe regression tests verify nominal conversion round trips and FK invariants. They do not validate the robot's physical geometry. In the decisive one-shot experiment, a candidate reported about 0.109 mm internal FK error but placed the physical gripper far from the cube. In addition, the model limits DOF2 to 0-2000 steps while the integrated manual controller permits 0-7320. These facts make the current Cartesian model **implemented but not physically accepted**.

The control direction therefore shifted toward fresh-camera feedback and small corrective actions. Read the [failure case studies](docs/15_failures_debugging.md) and [visual-servo status](docs/13_visual_servoing.md).

## Run the hardware-safe checks

Python 3.12 is used by CI. These commands compile source and run only deterministic, hardware-free regression tests:

```bash
python -m compileall -q software/python experiments tests
python -m unittest discover -s tests -p "test_*.py" -v
```

For core scripts:

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate
python -m pip install -r requirements-core.txt
```

Install `requirements-experiments.txt` only for retained YOLO/PyTorch experiments. Depth Pro, Depth Anything V2, and UniDepth require their upstream environments and are intentionally not bundled into core setup.

Before hardware use, inspect the robot, verify the camera and serial device, replace machine-specific paths such as `COM6`, `C:\robot_kinematics`, and `C:\camera_calibration`, confirm the physical reference procedure, and keep an accessible power disconnect. Start with [docs/00_START_HERE.md](docs/00_START_HERE.md); do not treat the autonomous controller as a smoke test.

## Validation boundary

GitHub Actions compiles the Python trees and runs three deterministic kinematics regressions. Physical-hardware claims still require controlled tests for homing repeatability, joint scale/offset/hysteresis, depth bias across distance, hand-eye residuals, physical TCP accuracy, repeated pick success, payload, and thermal behavior. No payload, repeatability, cycle-time, autonomous-success, or safety-certification metric is claimed.

## Repository guide

```text
software/python/current/       mixed latest snapshot; see CODE_INVENTORY before use
software/python/visual_servo/  newest experimental feedback controller
experiments/                   calibration, perception/depth, and archived iterations
tests/                         hardware-safe regression tests and future validation evidence
docs/                          engineering narrative, decisions, failures, and status
hardware/                      BOM/CAD/electrical placeholders awaiting source artifacts
firmware/                      explicit placeholder; final firmware source is absent
ros2/                          explicit placeholder; earlier workspace source is absent
calibration/                   destination for verified datasets (not yet populated)
reference/                     21-page engineering textbook/defense guide
media/                         requested evidence assets (not yet populated)
```

See [the repository map](docs/REPOSITORY_MAP.md) and [code inventory](docs/CODE_INVENTORY.md) for authoritative routing.

## Engineering takeaways

- Model agreement is not physical accuracy.
- Calibration artifacts and frame conventions are versioned parts of a robot.
- Controller state is not encoder feedback.
- A constrained, measurable vision task can be more useful than a larger ML stack.
- Recovery logic must encode real mechanical asymmetry.
- Failed tests are valuable when they isolate an interface and change the design.

## Documentation

| Topic | Document |
|---|---|
| Software-engineering review | [docs/SOFTWARE_ENGINEERING_REVIEW.md](docs/SOFTWARE_ENGINEERING_REVIEW.md) |
| Configuration and portability | [docs/CONFIGURATION.md](docs/CONFIGURATION.md) |
| Demo and evidence capture | [docs/DEMO_EVIDENCE_GUIDE.md](docs/DEMO_EVIDENCE_GUIDE.md) |
| Architecture and boundaries | [docs/02_system_architecture.md](docs/02_system_architecture.md) |
| Mechanical and actuator design | [docs/03_mechanical_design.md](docs/03_mechanical_design.md), [docs/04_actuators_reductions.md](docs/04_actuators_reductions.md) |
| Electrical and embedded control | [docs/05_electrical_system.md](docs/05_electrical_system.md), [docs/06_embedded_firmware.md](docs/06_embedded_firmware.md) |
| Perception, depth, and frames | [docs/09_computer_vision.md](docs/09_computer_vision.md), [docs/10_depth_estimation.md](docs/10_depth_estimation.md), [docs/11_coordinate_frames.md](docs/11_coordinate_frames.md) |
| Kinematics and autonomy | [docs/12_kinematics_planning.md](docs/12_kinematics_planning.md), [docs/13_visual_servoing.md](docs/13_visual_servoing.md), [docs/14_autonomous_pick_place.md](docs/14_autonomous_pick_place.md) |
| Evidence and iteration | [docs/15_failures_debugging.md](docs/15_failures_debugging.md), [docs/16_testing_validation.md](docs/16_testing_validation.md), [docs/17_design_iterations.md](docs/17_design_iterations.md) |
| Decisions and roadmap | [docs/20_engineering_decisions.md](docs/20_engineering_decisions.md), [docs/19_future_work.md](docs/19_future_work.md) |

## Authorship and license

The project owner led requirements, mechanical design/fabrication, component selection, wiring/integration, physical tests, calibration work, failure diagnosis, and iterative engineering decisions. AI-assisted tools contributed substantially to software generation and debugging; [ATTRIBUTION.md](ATTRIBUTION.md) records that boundary.

No open-source license has been selected. Until one is added, do not assume permission to redistribute or reuse the code.

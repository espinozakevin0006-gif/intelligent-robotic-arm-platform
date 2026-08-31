# Start Here

> **Project truth labels used throughout this repository**
>
> **VERIFIED** — present in retrieved project code, recorded hardware tests, or the engineering textbook.  
> **HISTORICAL** — true of an earlier project stage but later changed.  
> **EXPERIMENTAL** — implemented/tested as an experiment but not accepted as the reliable final path.  
> **PROPOSED** — planned improvement; do not claim it is implemented.  
> **OPEN ISSUE** — conflicting calibration/model evidence that still needs a controlled physical test.


## What is safe to claim today

**VERIFIED:** custom 6-DOF mechanical arm; stepper + servo actuation; ESP32-based low-level control architecture; homing/reference workflow; manual multi-axis motion; serial commands and STATUS state; calibrated 1280×720 camera operation; red-cube HSV perception; known-size depth experiments; camera/hand-eye calibration work; FK/IK/planning software; guarded physical execution attempts; successful manual cube pickup/drop runs.

**EXPERIMENTAL / not yet proven as final:** fully autonomous visual-servo pick/place, full camera-to-base Cartesian accuracy, generalized object pickup, learned monocular depth for manipulation.

**PROPOSED:** encoders/closed-loop main joints, MoveIt 2 collision-aware planning, full URDF/Gazebo/Isaac digital twin, hardware-timed synchronized trajectories, CRC/sequence-numbered transport, independent E-stop/watchdog architecture.

## Why there are multiple generations of code

This project was developed rapidly on real hardware. Keeping older code is intentional because it captures the engineering progression: Depth Pro / Depth Anything / UniDepth trials, ArUco and hand-eye calibration, early planner approaches, and current closed-loop visual-servo work. Historical code belongs in `experiments/`; the repository should not imply that all paths are simultaneously active.

## Before running anything

1. Inspect the physical robot and wiring.
2. Verify the serial port and camera identity.
3. Keep a physical power disconnect accessible.
4. Confirm DOF3's manual zero before `ZERO3`.
5. Do not run the newest autonomous visual-servo controller as if it were validated production software; it is the next test candidate.
6. Re-home after any run in which physical motion may have diverged from software state.

## Recommended reading order

1. `../PROJECT_STATUS.md`
2. `SOFTWARE_ENGINEERING_REVIEW.md`
3. `01_project_overview.md`
4. `02_system_architecture.md`
5. `03_mechanical_design.md`
6. `05_electrical_system.md`
7. `06_embedded_firmware.md`
8. `09_computer_vision.md`
9. `10_depth_estimation.md`
10. `11_coordinate_frames.md`
11. `12_kinematics_planning.md`
12. `15_failures_debugging.md`
13. `17_design_iterations.md`
14. `18_lessons_learned.md`

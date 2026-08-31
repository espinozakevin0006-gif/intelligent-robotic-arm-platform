# Code Inventory

The folder named `current` is a retrieved development snapshot, not a claim that every script forms one production stack.

## Primary modules

| File | Purpose | Inputs | Outputs | Hardware dependency | Status |
|---|---|---|---|---|---|
| `software/python/current/joint_model.py` | actuator/joint conversion and geometry | steps, pulse widths, angles | joint/actuator values | none | implemented; calibration open |
| `forward_kinematics.py` | model tool pose from joints | joint state | transform / TCP pose | none | implemented; physical accuracy open |
| `inverse_kinematics.py` | constrained candidate search | target, current state, limits | ranked candidate | none | implemented |
| `approach_planner.py` | search stand-off and height offsets | target and IK configuration | approach candidate/diagnostics | none | implemented |
| `safe_executor.py` | staged motion and state checks | trajectory, serial responses | actuator commands/logs | serial robot | guarded executor |
| `robot_controller.py` | reusable serial controller workflow | commands/configuration | state and motion sequence | serial robot | implemented; hardware-facing |
| `object_robot_xyz.py` | integrated calibrated cube/planner workflow | camera, calibration file, operator, serial | detections, target, optional motion | camera + serial | latest planner experiment |
| `software/python/visual_servo/object_robot_xyz_FINAL_RECOVERY_VISUAL_SERVO.py` | fresh-frame servo, recovery, pick/place attempt | camera, operator, serial | incremental commands and cycle state | camera + serial | **experimental; unvalidated cycle** |
| `execute_trajectory.py` | interpolate and send actuator targets | endpoints and serial state | staged serial commands | serial robot | utility; verify before use |
| `tests/test_core_kinematics.py` | deterministic regressions | model modules | pass/fail | none | CI authority for software invariants |

## Calibration and perception tools

| Group | Representative files | Role | Status |
|---|---|---|---|
| Camera intrinsics | `calibrate_camera.py`, `camera_calibrate.py`, `capture_calibration_images.py` | acquire and solve camera calibration | experimental workflow; dataset absent |
| ArUco / hand-eye | `collect_handeye_samples.py`, `solve_handeye.py`, `validate_handeye_candidates.py`, `camera_transform.py` | collect, solve, and inspect transforms | experimental; end-to-end residuals unaccepted |
| Cube geometry | `aruco_metric_test.py`, `aruco_robot_xyz.py`, integrated object script | metric localization diagnostics | mixed experiment/current |
| General detection | `robot_vision.py`, `robot_perception.py` | YOLO segmentation/detection | historical experiment |
| Learned depth | `robot_perception_depthpro.py`, `live_depth_anything.py`, `unidepth_camera_test.py` | monocular depth trials | historical; rejected as reliable manipulation depth |
| Manual approach | `camera_approach_mode.py`, `home1_live.py` | operator-guided motion/test tools | hardware-facing development utilities |

## Known integration hazards

- `joint_model.py` uses DOF2 0-2000; `object_robot_xyz.py` manual control permits 0-7320.
- Several scripts append `C:\robot_kinematics`, load calibration from `C:\camera_calibration`, and default to `COM6`.
- Some files execute setup at import time and can open cameras/load models; do not treat import-all as a test.
- `experiments/archive/` duplicates older modules and is never authoritative.
- Final firmware and ROS 2 source are absent, so Python interfaces cannot prove those implementations.

Use `tests/test_core_kinematics.py` for hardware-safe validation and inspect the target script before any physical run.


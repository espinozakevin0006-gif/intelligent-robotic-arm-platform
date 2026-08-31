# Project Status - 2026-08-31

Status applies to a capability, not an entire folder. **VERIFIED** means supported by source, deterministic tests, or recorded physical evidence. **EXPERIMENTAL** means implemented or tried but not accepted as reliable. **PROPOSED** is not implemented here. **HISTORICAL** is an earlier branch retained for traceability. **OPEN ISSUE** requires a controlled test.

| Capability | Status | Evidence | Limitation / next acceptance test |
|---|---|---|---|
| Physical arm and manual six-axis motion | **VERIFIED** | build record and manual tests | publish CAD/BOM/media artifacts |
| ESP32 serial command interface | **VERIFIED from project record** | Python clients, logs, textbook | final firmware source is absent |
| Homing/reference and limits | **VERIFIED qualitatively** | recorded runs and interface | measure repeated physical home error |
| Controller `STATUS` checks | **VERIFIED / LIMITED** | retry/poll logic | controller belief, not encoder position |
| Red-cube HSV detection | **VERIFIED** | current OpenCV pipeline | quantify lighting/pose robustness |
| Camera intrinsics at 1280 x 720 | **VERIFIED values** | current code/calibration tools | source dataset/output file absent |
| Known-size cube depth | **EXPERIMENTAL** | filters, contour gates, one-point scale | test bias/variance across distance and pose |
| ArUco / hand-eye workflow | **EXPERIMENTAL** | collection, solve, rebuild, validation scripts | publish dataset and 3D residuals |
| Joint conversion, FK, IK, planner | **IMPLEMENTED** | source and three passing regressions | physical model validation incomplete |
| Full Cartesian targeting | **FAILED / OPEN ISSUE** | one-shot grasp missed despite low model error | recalibrate joints, frames, and tool geometry |
| Guarded physical execution | **VERIFIED / LIMITED** | staging, bounds, confirmation gates | no collision model, encoders, or safety-rated chain |
| Manual cube pickup/drop | **VERIFIED qualitatively** | successful recorded runs | publish repeatable protocol/media |
| Autonomous visual-servo pick/place | **EXPERIMENTAL** | recovery controller exists | repeat controlled physical trials |
| Learned depth and YOLO | **HISTORICAL / NOT ACCEPTED** | retained experiment scripts | not the current benchmark path |
| ROS 2 supervisory architecture | **HISTORICAL / SOURCE MISSING** | project record/documentation | workspace absent; no current ROS control claim |

## Known contradictions and missing evidence

- `joint_model.py` restricts DOF2 to 0-2000 steps, while the integrated manual controller permits 0-7320 steps.
- Current DOF1 calibration is 1187 steps per 90 degrees (13.1889 steps/degree); an older record used 15.62 steps/degree.
- The -20.085 degree camera/base yaw correction fixed a local diagnostic, not the complete transform chain.
- Calibration values and Windows paths are embedded in scripts; no versioned calibration dataset is included.
- `firmware/`, `ros2/`, and most `hardware/` content are explicit placeholders.

## Promotion rule

Promote a physical subsystem only after a repeatable procedure, recorded configuration, retained evidence, and reported failure distribution. One successful demonstration is not a performance metric.


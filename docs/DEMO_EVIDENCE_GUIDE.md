# Demo and Evidence Guide

This guide defines the shortest credible portfolio demonstration and the evidence needed for stronger claims.

## Recommended two-minute demo

| Time | Demonstration | Reviewer takeaway |
|---:|---|---|
| 0:00-0:15 | full-arm view and labeled actuator architecture | custom physical system |
| 0:15-0:35 | homing/reference sequence with limit response | hardware/software reference behavior |
| 0:35-0:55 | manual main-axis, wrist, and gripper motion | serial and hybrid actuation |
| 0:55-1:20 | cube overlay with centroid, contour gates, and depth | inspectable perception |
| 1:20-1:40 | continuous manual pickup/drop | demonstrated manipulation without autonomy overclaim |
| 1:40-2:00 | planner diagnostics and documented physical miss | validation lesson and redesign rationale |

Do not present an edited autonomous-success montage until repeated uncut trials exist.

## Capture requirements

- Keep the robot, target, and disconnect visible during motion.
- Record Git commit, hardware revision, calibration identifier, and date.
- Include terminal/controller log and camera overlay when practical.
- Avoid cuts inside a trial; retain failed trials.
- Add numerical overlays only when source measurements are retained.
- Blur unrelated personal information, serial numbers, and notifications.

## Recommended media filenames

| File | Content | README role |
|---|---|---|
| `media/robot_overview.jpg` | clean three-quarter view | hero image |
| `media/homing_motion.gif` | muted homing/multi-axis sequence | motion proof |
| `media/red_cube_perception.gif` | contour/depth overlay | perception proof |
| `media/manual_pick_drop.gif` | continuous manual pick/drop | manipulation evidence |
| `media/calibration_setup.jpg` | camera, target, mount, robot | calibration context |
| `media/cartesian_miss_case.jpg` | target versus actual grasp | failure evidence |

## Quantitative evidence layout

```text
tests/evidence/
  homing_repeatability/
  joint_calibration/
  depth_validation/
  handeye_validation/
  physical_fk/
  pick_trials/
  payload_thermal/
```

Each study should include a procedure/acceptance README, machine-readable raw data, configuration identifiers, analysis output, and a failure log.

## Claim gate for autonomous manipulation

Before describing autonomous pick/place as verified, define fixed and randomized pose sets, uninterrupted trial count, success/failure criteria, abort/recovery categories, calibration/lighting conditions, physical-state sensing, and retained raw evidence. Report the complete denominator.


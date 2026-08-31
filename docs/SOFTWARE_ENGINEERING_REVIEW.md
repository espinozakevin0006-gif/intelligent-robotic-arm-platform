# Software Engineering Review

This page is a code-review entry point. It distinguishes the stable modeling core from hardware adapters and retained experiments.

## System decomposition

```mermaid
flowchart LR
  subgraph PURE[Deterministic model layer]
    JM[joint_model.py] --> FK[forward_kinematics.py]
    JM --> IK[inverse_kinematics.py]
    FK --> IK
    IK --> AP[approach_planner.py]
  end
  subgraph IO[Hardware and process boundary]
    CAM[OpenCV camera input] --> INTEGRATED[Integrated controller]
    AP --> INTEGRATED
    INTEGRATED --> SERIAL[Serial protocol]
    SERIAL --> MCU[ESP32 controller]
  end
  subgraph EVIDENCE[Verification]
    TESTS[test_core_kinematics.py] --> JM
    TESTS --> FK
    LOGS[Images / logs / physical tests] --> INTEGRATED
  end
```

The deterministic model layer can be evaluated without a camera or robot. Integrated scripts combine device discovery, UI, calibration, perception, planning, and physical commands; they should be treated as hardware applications rather than importable libraries.

## Important contracts

| Producer | Consumer | Contract | Failure mode |
|---|---|---|---|
| embedded controller | Python controller | newline-delimited responses and `STATUS` fields | stale/fragmented data; motion may precede parse failure |
| camera backend | perception | raw 1280 x 720 frame matching stored intrinsics | fallback resolution invalidates geometry |
| detector | depth estimator | accepted cube contour, centroid, projected edge | clipping/aspect distortion causes bad range |
| calibration | transform chain | intrinsics plus camera-to-gripper rotation/translation with explicit units/frames | plausible but spatially wrong target |
| joint model | FK/IK | actuator scales, zero references, limits, link geometry | self-consistent math represents the wrong mechanism |
| IK | approach planner | candidate state, modeled error, safety/margin metrics | caller/schema mismatch or no solution |
| planner/controller | operator and robot | reviewed actuator targets plus confirmation gate | unreviewed move or partial completion |

## Fault-containment choices

- Camera mode mismatch fails closed instead of silently rescaling intrinsics.
- Implausible cube contours are rejected before metric conversion.
- Planner/camera disagreement prevents a large blind base-yaw command.
- Motion is staged and followed by bounded state polling.
- Serial ambiguity after command dispatch is reported as possible partial motion.
- The experimental visual controller requires fresh frames after motion.
- Recovery restores only reversible checkpoints; DOF3 reverse is prohibited.
- Autonomous execution remains operator-gated.

These mechanisms reduce risk but do not form a safety-rated system.

## Testability

Current CI covers source compilation and three deterministic model invariants. The next test layer should:

1. Extract serial parsing into a pure state machine and replay fragmented/stale transcripts.
2. Store accepted/rejected frames and regression-test contour gates.
3. Version calibration files and validate shape, units, resolution, and frame names.
4. Add property tests for actuator/joint round trips across every valid range.
5. Add golden FK poses after physical metrology establishes trusted references.
6. Separate plan generation from execution and snapshot-test serialized plans.
7. Implement a dry-run transport that records commands without opening a serial port.

## Technical debt that is intentionally visible

| Item | Evidence | Risk | Recommended correction |
|---|---|---|---|
| mixed-authority `current/` folder | calibration, perception, integrated, and utility scripts coexist | reviewer may assume one production package | migrate accepted modules into a package |
| hard-coded Windows configuration | `COM6`, `C:\robot_kinematics`, `C:\camera_calibration` | non-portable setup | typed config plus CLI overrides |
| import-time side effects | some experiments load models/open devices at module level | unsafe discovery and difficult tests | setup behind `main()` and dependency injection |
| duplicated generations | `current/`, `experiments/`, and `archive/` overlap | accidental stale import | package namespace and deprecation headers |
| embedded calibration constants | multiple scripts contain geometry/corrections | configuration drift | one versioned artifact with schema |
| model/manual range conflict | DOF2 0-2000 vs 0-7320 | invalid Cartesian state | physical recalibration and one authority |
| missing firmware/ROS source | interfaces documented but implementation absent | incomplete reproduction | add original source and build instructions |

## Review prompts

- Which code is deterministic and safe without hardware?
- At what point can an error become physical motion?
- Which coordinate frame and unit does every transform use?
- What evidence promotes an experimental subsystem?
- How is stale sensor or serial state rejected?
- Which constants are measured, empirical, provisional, or historical?
- How does recovery respect mechanical constraints?

The repository answers these questions explicitly even where the answer is “not yet validated.”


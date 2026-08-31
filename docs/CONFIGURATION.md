# Configuration and Portability

The snapshot preserves development-machine values because they may correspond to the physical robot. They are not portable defaults and must not be changed blindly.

## Configuration currently embedded in scripts

| Setting | Development value / pattern | Why it matters |
|---|---|---|
| serial port | `COM6` | wrong device can fail or target unrelated hardware |
| baud rate | 115200 | must match embedded firmware |
| camera identity | `USB Camera` | Windows enumeration can change |
| camera mode | 1280 x 720 at 30 FPS | must match calibrated intrinsics |
| module path | `C:\robot_kinematics` | local import path |
| calibration path | `C:\camera_calibration\...` | local hand-eye artifact is absent |
| actuator bounds | distributed across scripts | conflict exists for DOF2 |
| intrinsics/depth correction | embedded constants | provenance must remain explicit |

## Safe setup order

1. Run only the compile and unittest commands from the README.
2. Review the target script for import-time device or file initialization.
3. Verify physical revision, wiring, driver current limits, and reference procedure.
4. Confirm the camera identity and negotiated resolution.
5. Provide the correct calibration artifact and verify frames and units.
6. Compare model limits with firmware and mechanism.
7. Start with motion disabled or dry-run behavior where supported.
8. Enable one axis at a time with an accessible physical disconnect.

## Recommended future configuration schema

```yaml
schema_version: 1
hardware_revision: prototype-revision-id
serial:
  port: COM6
  baud: 115200
camera:
  name: USB Camera
  width: 1280
  height: 720
  fps: 30
calibration:
  intrinsics_file: calibration/camera_intrinsics.npz
  handeye_file: calibration/handeye.npz
robot:
  joint_model_file: calibration/joint_model.yaml
execution:
  motion_enabled: false
  require_operator_confirmation: true
```

This is a proposed interface, not a file consumed by current code. A production implementation should validate schema version, file hashes, units, frame names, bounds, and hardware revision before enabling motion.


# Repository Map

| Path | Classification | Start here / caution |
|---|---|---|
| `README.md` | current documentation | recruiter-facing overview and validation boundary |
| `PROJECT_STATUS.md` | current authority | capability-by-capability claims and contradictions |
| `docs/` | current documentation | deep narrative; `00_START_HERE.md` is the entry point |
| `docs/SOFTWARE_ENGINEERING_REVIEW.md` | current review guide | contracts, fault containment, technical debt |
| `docs/CONFIGURATION.md` | current setup guide | machine-specific configuration and safe migration |
| `docs/DEMO_EVIDENCE_GUIDE.md` | current evidence guide | demo sequence and quantitative evidence layout |
| `software/python/current/` | mixed current snapshot | not every file is authoritative; use `CODE_INVENTORY.md` |
| `software/python/visual_servo/` | experimental | newest feedback/recovery controller; physical series incomplete |
| `experiments/calibration/` | experiment/history | camera, ArUco, and hand-eye utilities |
| `experiments/vision_depth/` | historical experiments | YOLO and learned-depth branches not accepted for current task |
| `experiments/archive/` | archived | older duplicates; do not import as current |
| `tests/` | current, hardware-safe | three deterministic model regressions |
| `.github/workflows/ci.yml` | current automation | compile check and hardware-free unittest run |
| `requirements-core.txt` | current setup | NumPy/OpenCV/serial/PyGrabber/SciPy |
| `requirements-experiments.txt` | optional | Ultralytics/PyTorch; learned-depth upstream installs not bundled |
| `calibration/` | placeholder | verified datasets/results are not included |
| `firmware/` | placeholder | final ESP32 source is not included |
| `ros2/` | placeholder | earlier ROS workspace source is not included |
| `hardware/` | partial placeholder | CAD, wiring, and formal BOM missing |
| `media/` | placeholder | no hero media included |
| `reference/` | reference | textbook; cross-check against current source/status |
| `SOURCE_MANIFEST.json` | provenance | source-package inventory |

## Authority order

For a contested claim, use physical evidence and current source, then `PROJECT_STATUS.md`, focused technical docs, and finally the textbook. Archived scripts and aspirational architecture never override a failed or incomplete physical test.

## Machine-specific configuration

Development scripts contain `COM6`, `C:\robot_kinematics`, and `C:\camera_calibration`. These are local configuration, not portable defaults. Review them before hardware use.

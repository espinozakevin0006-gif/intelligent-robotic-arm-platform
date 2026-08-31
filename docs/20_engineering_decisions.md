# Engineering Decision Log

| Decision | Alternatives | Evidence-based rationale | Cost / remaining risk | Status |
|---|---|---|---|---|
| Stepper load axes | brushed DC + encoder, hobby servo, BLDC | accessible position-command prototype and useful holding behavior | open-loop state, resonance, missed steps | verified architecture |
| A4988 to TMC2209 | retain A4988 | kept STEP/DIR integration while improving driver capability/noise | still no joint feedback | verified evolution |
| Hybrid stepper/servo joints | identical actuators | matched load-bearing and wrist/gripper needs with available hardware | mixed units/calibration and dynamics | verified |
| Belt reductions | direct drive, gearboxes | simple printable packaging and torque multiplication | compliance/backlash; quantitative characterization missing | verified |
| Cycloidal experiments not final baseline | belt-only or purchased gearbox | explored compact high reduction | fabrication tolerance and iteration complexity | historical experiment |
| PC plus ESP32 | PC-only or MCU-only | separated vision/matrix computation from hardware-near I/O | serial latency/state synchronization | verified architecture |
| Constrain camera to 1280 x 720 | accept fallback resolution | intrinsics depend on image geometry | camera/backend portability | implemented |
| Known red cube / HSV | general YOLO detector | simpler, inspectable benchmark for a known target | not general object perception | current benchmark |
| Known-size depth | learned monocular depth | learned metric depth was unstable for manipulation | one-point empirical scale still needs range tests | experimental |
| Hand-eye transform workflow | image-only control | supports Cartesian localization and diagnosis | calibration/FK coupling remains unaccepted | experimental |
| Image V for base-yaw cue | conventional U-axis assumption | physical camera is rotated 90 degrees | mount-specific convention must stay explicit | verified local behavior |
| -20.085 degree yaw correction | arbitrary axis/sign changes | two controlled observations isolated a constant local bias | not proof of full transform | experimental correction |
| Guard planner execution | execute any IK candidate | prevents modeled/camera disagreements from becoming large blind moves | software gates are not safety-rated | implemented |
| Shift from one-shot IK to visual feedback | keep tuning one-shot path | physical miss disproved reliance on model self-consistency | new controller still requires repeated validation | current experiment |
| Never reverse DOF3 in recovery | symmetric backtracking | observed mechanism/manual constraint | reduces recovery options | current experimental policy |
| ROS 2 as modular direction | monolithic script only | earlier typed health/supervisory work separated responsibilities | workspace absent; not current control stack | historical / proposed continuation |
| Add encoders and independent safety | retain open loop | needed for physical state evidence and mature fault handling | hardware redesign and controls work | proposed |


# Custom Robotic Arm with Actuated Gripper

Personal bench prototype for integrating stepper motion, servo actuation, and camera-based perception. I worked across mechanical integration, electrical bring-up, serial motion control, and vision experiments. Development records describe manually commanded cube pickup and placement. The public repository contains the earlier ROS 2 supervisory workspace, integration notes, and single-axis bring-up evidence.

## Hardware and signal flow

```mermaid
flowchart LR
    PC["Host · manual serial commands"] <-->|"USB serial · commands and status"| MCU["ESP32"]
    SW["Joint limit switches"] -->|"Reference inputs"| MCU
    MCU -->|"STEP / DIR / EN"| DRV["TMC2209 drivers"]
    DRV -->|"Phase current"| ST["Three NEMA 17 positioning joints"]
    MCU -->|"PWM"| SV["Two wrist servos and gripper servo"]
    CAM["USB camera"] -->|"RGB frames"| PC
```

The later local build record documents GT2 reductions using 20- and 80-tooth pulleys, giving a nominal 4:1 reduction on the documented belt stage. A 12 V rail supplies the stepper drivers, with a 12 V-to-5 V conversion stage for the low-voltage rail. STEP and DIR command the driver and the motor phase current comes from its power stage. Joint referencing uses discrete limit switches. Step counts represent commanded motion.

![Early single-axis bring-up wiring diagram](hardware/wiring_diagram/single_axis_architecture_v1%2C.png)

## Controls and perception

- [ESP32 interface and pin map](firmware/esp32_motor_controller/pinmap.md) documents the earlier single-axis bring-up interface. The public ROS 2 workspace includes a Python serial bridge, health/status nodes, and a recovery supervisor.
- The later local camera workflow captures USB video, uses camera intrinsics and HSV thresholding to isolate a red cube, then estimates distance from known dimensions and apparent image size. Lighting, off-axis poses, and camera-to-base calibration affect the estimate.
- Bench notes record manual pickup and drop. One-shot Cartesian targeting missed the grasp despite low error in the software model. The next development milestone is to reconcile joint limits, recheck coordinate frames, and measure physical homing and grasp repeatability.
- The final multi-axis ESP32 sketch, camera calibration dataset, mechanical CAD, and continuous demonstration video are pending publication. Autonomous manipulation, physical IK accuracy, and repeatability remain unvalidated.

## Review and reproduction

Start with the [software engineering review](docs/SOFTWARE_ENGINEERING_REVIEW.md), [configuration](docs/CONFIGURATION.md), and [validation notes](docs/16_testing_validation.md). For a source build of the public supervisory workspace, use a ROS 2 environment with `colcon`, `rosdep`, and Python serial support. Source the ROS 2 installation first, then run:

```bash
cd ros2_ws
rosdep install --from-paths src --ignore-src -r -y
colcon build
```

Both public packages, `robot_arm_interfaces` and `robot_arm_core`, built with `colcon` in a fresh ROS 2 Jazzy workspace on Ubuntu 24.04. The build path covers the public host workspace. Full bench reproduction requires the matching controller firmware, as-built wiring, and verified joint references. Use the [demonstration evidence guide](docs/DEMO_EVIDENCE_GUIDE.md) to record a continuous manual run with the operator command path visible.

# Failures, Debugging, and What Changed

Failures are retained as engineering evidence. Root causes below are labeled cautiously where the available record supports only a hypothesis.

## Case 1 - learned depth was not a usable manipulation measurement

**Problem:** General object detection and monocular learned depth were intended to provide target range.

**Observed behavior:** Detection worked, but metric distance varied too much for precise approach.

**Investigation:** Depth Pro, Depth Anything, and UniDepth branches were compared through live scripts and filtering experiments.

**Mitigation/result:** The benchmark was narrowed to a known 20 mm red cube, HSV segmentation, calibrated intrinsics, contour-quality gates, temporal filtering, and known-size geometry. This path is more inspectable but its one-point 1.3905 scale correction still needs multi-distance validation.

**Lesson:** A plausible model output is not a calibrated measurement.

## Case 2 - camera negotiation invalidated calibration

**Problem:** Some runs opened the camera at 640 x 480 instead of the calibrated 1280 x 720 mode.

**Observed behavior:** Pixel geometry no longer matched the stored intrinsics.

**Investigation:** Windows camera backend/format negotiation and camera identity were isolated.

**Mitigation/result:** Current scripts request the intended mode, test backend alternatives, and fail closed when the actual frame size is wrong.

**Lesson:** Camera mode and orientation are part of the calibration state.

## Case 3 - an invalid contour produced a catastrophic depth estimate

**Problem:** A roughly 97 x 49 pixel red region produced an estimated range near 605 mm.

**Observed behavior:** Transformed target coordinates became implausible.

**Root-cause hypothesis:** A clipped/partial contour's short side was treated as the known cube edge.

**Mitigation/result:** Border-clipped and strongly elongated contours are rejected before metric conversion.

**Lesson:** Validate the observation model before applying camera geometry.

## Case 4 - DOF1 used the wrong image cue

**Problem:** The planner requested a large base move while the cube appeared centered.

**Observed behavior:** A request near +265 steps conflicted with visual alignment.

**Investigation:** The physical camera's 90-degree rotation meant base yaw appeared along raw image V, not U. Two controlled states also exposed an approximately constant 20.085-degree transformed bearing bias.

**Mitigation/result:** DOF1 visual tracking uses `v - cy`; an empirical -20.085-degree yaw correction reduced the local centered-target request to about one step.

**Result boundary:** The later Cartesian grasp still missed, so this fixed a local frame symptom, not the full transform chain.

**Lesson:** Independent cues that disagree should gate motion, not be averaged away.

## Case 5 - planner/caller interface mismatch

**Problem:** Integrated output initially printed `None` for actuator targets.

**Observed behavior:** A valid planner result was present but the caller expected different field names.

**Mitigation/result:** The actual IK solution schema was inspected and the integration keys were corrected.

**Lesson:** Data contracts need explicit names and tests at subsystem boundaries.

## Case 6 - serial parsing failed after motion began

**Problem:** A long DOF2 command was followed by a `STATUS` parse failure.

**Observed behavior:** The robot had already moved before the exception.

**Root-cause hypothesis:** Fragmented or stale serial text plus insufficient wait/accumulation behavior.

**Mitigation/result:** Later code accumulates/retries status, polls for a bounded interval, and warns that a communication failure can mean partial motion.

**Lesson:** An uncertain acknowledgement is not evidence that no actuation occurred.

## Case 7 - low FK residual did not predict physical position

**Problem:** A one-shot camera-to-base-to-IK grasp was attempted.

**Observed behavior:** The candidate reported about 0.109 mm internal FK error, commands completed, and the gripper was visibly far from the cube.

**Investigation:** The test separated mathematical self-consistency from physical calibration. A concrete model conflict remains: DOF2 is 0-2000 steps in `joint_model.py` but 0-7320 in integrated manual control.

**Mitigation/result:** One-shot Cartesian pickup was demoted from the primary strategy. The next controller uses fresh-camera feedback, small moves, grasp signatures, and reversible recovery.

**Lesson:** FK verification checks the model against itself; it does not validate the robot against the model.

## Case 8 - recovery is mechanically asymmetric

**Problem:** Generic backtracking assumed every commanded axis could be reversed safely.

**Observed behavior:** Current manual/hardware experience indicates DOF3 reverse is unacceptable in this workflow.

**Mitigation/result:** The experimental recovery tree restores reversible D1/D2/D4 checkpoints, tries D4/D1 reacquisition, and stops instead of reversing DOF3.

**Lesson:** Recovery logic is part of the physical control design and must encode mechanism-specific constraints.

## Investigation pattern

1. Make the test conservative and keep the physical disconnect accessible.
2. Quantify the symptom and preserve the raw log/image.
3. Find the earliest interface where expected and observed behavior diverge.
4. Freeze all but one axis, target, camera pose, or calibration assumption.
5. Print intermediate pixels, transforms, joint values, commands, and responses.
6. Test one falsifiable hypothesis with the smallest physical motion.
7. Re-run the original failure and record both success and failure evidence.

## Remaining unresolved causes

The repository does not isolate how much of the Cartesian miss came from joint scale/zero, link geometry, camera intrinsics/depth, hand-eye extrinsics, tool-center definition, compliance/backlash, or missed open-loop motion. Those factors require independent physical measurements before the Cartesian chain can be accepted.


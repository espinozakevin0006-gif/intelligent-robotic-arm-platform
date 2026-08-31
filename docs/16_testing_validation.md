# Testing and Validation

## What CI validates

GitHub Actions uses Python 3.12 to compile `software/python`, `experiments`, and `tests`, then runs three hardware-free regressions:

| Test | Assertion | Does not prove |
|---|---|---|
| nominal actuator/joint round trip | conversion consistency at one representative state | physical scale, zero, backlash |
| FK home geometry | expected pose from current constants | measured home TCP pose |
| base-yaw invariant | yaw preserves modeled radius/height | physical base calibration |

These tests pass in this snapshot. They are regression checks for internal software behavior, not robot-performance results.

## Existing qualitative evidence

| Area | Evidence described in project record | Classification |
|---|---|---|
| homing and independent motion | terminal logs and physical operation | verified qualitatively |
| cube perception | overlays and depth statistics | verified detection / experimental metric depth |
| manual pickup/drop | successful manual runs | verified qualitatively |
| guarded execution | serial commands, state polls, physical attempts | verified with limitations |
| Cartesian pick | low modeled residual but visible physical miss | failed / diagnostic evidence |
| visual servo | controller/recovery source | implemented experiment; cycle unvalidated |

## Required physical validation

| Test | Controlled method | Report |
|---|---|---|
| homing repeatability | move away and re-home at least 10 times | mean, standard deviation, max physical error |
| joint calibration | approach positions from both directions | scale, zero offset, hysteresis, revision |
| depth | known distances and cube poses across working volume | bias, MAE, standard deviation, failure count |
| hand-eye / base transform | retained calibration set plus independent validation targets | 3D residuals and frame convention |
| physical FK | measure TCP at diverse joint states | XYZ error by workspace region |
| guarded execution | inject stale/partial serial responses without unsafe motion | detected failures and recovery behavior |
| pick/place | predefined cube poses and repeated trials | success rate and failure categories |
| payload / thermal | known mass, reach, duty cycle, temperatures | limits with procedure and safety conditions |

## Evidence package per run

Record commit, hardware revision, calibration file/hash, camera mode, starting reference, target layout, raw log, image/video, expected result, actual result, and failure category. Keep failures in the denominator.

## Claims intentionally withheld

No numerical repeatability, payload, cycle time, autonomous success rate, depth accuracy, hand-eye accuracy, physical FK accuracy, collision avoidance, closed-loop joint control, or safety certification is supported by this snapshot.


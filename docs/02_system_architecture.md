# System Architecture

## Boundaries and responsibilities

| Boundary | Inputs | Processing | Outputs | Evidence status |
|---|---|---|---|---|
| PC / Python | images, operator input, controller text | perception, transforms, FK/IK, planning, visual feedback, logs | serial targets | implemented; hardware dependent |
| ESP32-class controller | serial commands, limit inputs | parser, homing, GPIO/PWM, local bounds, state bookkeeping | STEP/DIR/EN, PWM, `STATUS` | project record; firmware absent |
| Drivers / servos | logic/PWM and power | phase current or servo position control | actuator motion | verified architecture |
| Mechanical plant | actuator motion and load | reductions, geometry, compliance/backlash | physical tool pose | prototype; not metrically characterized |
| Camera feedback | scene | image formation | fresh visual evidence | implemented; not a joint encoder |

```mermaid
flowchart LR
  subgraph INPUTS[Inputs]
    CAM[USB camera]
    OP[Operator / test protocol]
    LIM[Limit switches]
  end
  subgraph PC[PC software]
    PER[Perception] --> LOC[Depth + localization] --> SEL{Control path}
    SEL -->|Cartesian experiment| PLAN[Transforms + IK + approach]
    SEL -->|Feedback experiment| VS[Fresh-frame corrections + recovery]
    PLAN --> GATE[Safety / confirmation gate]
    VS --> GATE
  end
  subgraph MCU[Embedded boundary]
    PARSE[Serial parser + state] --> IO[STEP/DIR/EN + PWM]
    HOME[Homing / limits] --> IO
  end
  subgraph PLANT[Physical output]
    IO --> ACT[Stepper axes + servos] --> ARM[Arm / gripper motion]
  end
  CAM --> PER
  OP --> GATE --> PARSE
  LIM --> HOME
  PARSE -->|STATUS: controller belief| GATE
  ARM -. changed image .-> CAM
```

## Planner path - implemented, physically unaccepted

`pixel -> camera XYZ -> camera-to-gripper transform -> gripper-to-base FK -> base target -> IK/approach search -> actuator quantization -> modeled FK/margin checks -> serial motion`

A physical grasp missed despite about 0.109 mm modeled FK residual. The path is therefore a diagnostic/experimental architecture, not demonstrated Cartesian control.

## Visual-servo path - current experiment

```mermaid
flowchart TD
  F[Acquire fresh frames] --> D{Cube passes gates?}
  D -->|no| R[Restore reversible checkpoint; D4/D1 search] --> F
  D -->|yes| M[Measure alignment, edge, depth]
  M --> C{Manual-success grasp signature?}
  C -->|no| S[Small D1/D2/D3 action] --> F
  C -->|yes| Q[Confirm across fresh frames] --> G[Close gripper; test DOF2 lift]
  G --> A{Attachment evidence?}
  A -->|no| X[Return, open, stop]
  A -->|yes| P[Lift, rotate, lower, release]
```

DOF3 reverse is forbidden by the current recovery policy because of the observed mechanism constraint. This source branch has not passed a repeatable autonomous test series.

## Safety and feedback semantics

- Homing and limit handling stay near the embedded controller.
- Python uses modeled bounds, staged commands, operator gates, and bounded `STATUS` polling.
- A serial failure after a command is treated as possible partial motion.
- Limit switches establish references/travel conditions; they do not provide continuous feedback.
- `STATUS` is controller bookkeeping, not independent physical-position evidence.
- No safety PLC, independent watchdog chain, collision model, or certified E-stop is documented.


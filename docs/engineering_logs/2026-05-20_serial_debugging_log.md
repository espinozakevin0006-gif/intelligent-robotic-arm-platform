# Serial Debugging Log — 2026-05-20

## Objective
Begin transitioning ESP32-C6 actuator firmware toward command-driven control.

## Result
Stable serial output was achieved using ESP-IDF logging through `ESP_LOGI()`.

## What Worked
- ESP32-C6 builds successfully
- Firmware uploads successfully
- Serial output is readable
- Python script can read serial output from COM7
- Stable `STATUS:READY` heartbeat confirmed

## What Failed
- `printf()` did not reliably show output
- `uart_read_bytes()` caused UART driver errors
- `fgets()` caused task watchdog resets
- USB console command input on ESP32-C6 was unstable for this workflow

## Current Decision
Pause command parsing over USB console for now.
Keep stable firmware baseline.
Resume command/control architecture later using a more reliable serial bridge or dedicated UART path.

## Current Baseline
- STEP = IO5
- DIR = IO6
- EN = IO7
- Firmware outputs periodic `STATUS:READY`
- A4988 logic interface remains connected
- Motor power is not connected yet

## Next Hardware Milestone
When buck converter arrives:
1. Validate 5V rail
2. Finalize common ground
3. Connect motor power safely
4. Perform first controlled motor motion

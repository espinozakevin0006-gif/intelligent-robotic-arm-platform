# Embedded Bring-Up Log — 2026-05-19

## Objective
Initialize and validate foundational embedded hardware and firmware infrastructure for the intelligent robotic arm platform.

---

# Hardware Validated

## Mean Well PSU
Model:
- Mean Well LRS-150-12

Configuration:
- Input selector switched to 115V operation

AC Wiring:
- Black  -> L
- White  -> N
- Green  -> Ground

Measured Output:
- 12.22V DC

Status:
- Stable
- No abnormal heating
- No abnormal noise/smell
- Successful first power-on validation

---

# ESP32-C6 Bring-Up

Board:
- Adafruit ESP32-C6 Feather

Development Environment:
- VS Code
- PlatformIO
- ESP-IDF framework

Key Notes:
- Initial Arduino framework attempts failed due to ESP32-C6 support/toolchain conflicts
- Migrated to native ESP-IDF workflow
- PlatformIO environment successfully stabilized

---

# GPIO Architecture

Selected Pins:

- IO5  -> STEP
- IO6  -> DIR
- IO7  -> ENABLE
- GND  -> Common Ground

Wire Mapping:

- Yellow -> STEP
- Green  -> DIR
- Blue   -> ENABLE
- Black  -> GND

---

# A4988 Driver Bring-Up

Logic-side interface validated.

Connections:
- ESP32 IO5 -> STEP
- ESP32 IO6 -> DIR
- ESP32 IO7 -> EN
- ESP32 GND -> A4988 GND
- ESP32 3V -> A4988 VDD

Status:
- Driver logic powered successfully
- No shorts observed
- GPIO signaling validated through firmware execution

---

# Stepper Motor

Motor Type:
- Bipolar NEMA17

Specifications:
- 1.8 degree step angle
- 200 steps/revolution
- 12V rated
- 350mA max current
- 35 ohm winding resistance

Coils:
- Coil 1 -> Red + Yellow
- Coil 2 -> Green + Gray/Brown

Motor Wiring:
- Red    -> 1A
- Yellow -> 1B
- Green  -> 2A
- Gray   -> 2B

---

# Firmware Milestones

## Initial GPIO Validation
Validated:
- firmware compilation
- firmware upload
- serial monitor
- GPIO toggling

## Motion Controller Architecture
Implemented:
- configurable move commands
- direction control
- enable/disable logic
- step counting
- timing-based pulse generation
- motion completion state handling

Framework:
- ESP-IDF
- FreeRTOS task loop
- esp_timer timing system

---

# Current System Status

Validated:
- 12V power rail
- ESP32-C6 firmware pipeline
- GPIO electrical signaling
- A4988 logic interface
- stepper wiring
- embedded timing architecture

Pending:
- buck converter integration
- stable 5V logic rail
- VMOT power integration
- A4988 current-limit tuning
- first physical motor motion

---

# Lessons Learned

- ESP32-C6 PlatformIO Arduino support remains unstable compared to ESP-IDF
- Physical board pin breakout must always be checked against actual PCB layout
- Power infrastructure validation before motion control prevents cascading failures
- Incremental subsystem validation significantly simplifies debugging

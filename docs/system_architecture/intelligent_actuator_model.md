# Intelligent Actuator Module

## Purpose
Self-contained modular robotics actuator for scalable robotic arm architecture.

---

# Functional Requirements

The actuator module must:
- generate rotational motion
- support closed-loop control later
- support health monitoring
- support fault detection
- support ROS2 integration
- support modular replacement
- support scalable multi-joint systems

---

# Mechanical Subsystem

## Components
- NEMA-17 stepper motor
- 3D printed housing
- bearing supports
- shaft coupling
- cable routing channels
- mounting holes
- removable covers

## Future Mechanical Additions
- planetary gearbox
- encoder mount
- thermal ventilation
- quick-disconnect wiring

---

# Electrical Subsystem

## Components
- ESP32-C6
- A4988 (temporary)
- future TMC2209
- buck converter
- motor power rail
- logic power rail
- current sensor (future)
- IMU (future)
- temperature sensor (future)

## Power Architecture
12V PSU
↓
Buck converter
↓
5V logic rail

Separate:
12V motor rail

Shared common ground.

---

# Firmware Responsibilities

## Current
- GPIO control
- step generation
- logging
- timing loop

## Future
- command parser
- telemetry
- fault monitoring
- current monitoring
- thermal monitoring
- watchdog logic
- closed-loop control
- adaptive behavior

---

# Communication Architecture

## Current
USB serial debugging

## Future
Jetson ↔ ESP32 UART

## Long-Term
ROS2 distributed actuator network

---

# Sensor Expansion Plan

## Planned Sensors
- current sensor
- temperature sensor
- IMU
- encoder

## Goals
- detect overload
- detect vibration
- detect stalls
- estimate actuator health

---

# Why This Architecture Matters

This design prioritizes:
- modularity
- scalability
- maintainability
- professional robotics architecture
- real engineering workflow

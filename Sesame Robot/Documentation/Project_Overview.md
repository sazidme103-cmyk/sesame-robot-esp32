# Project Overview & Modifications

## 1. Original Project vs. This Adaptation

The **Dorian Sesame Robot** is an open-source 8-DOF quadruped robot created by Dorian Todd (`dorianborian`). The upstream repository includes STL files, custom PCBs (Distro Board V1–V3.2), Lolin S2 Mini and ESP32-WROOM-32E firmware variants, Sesame Studio, and companion Python tools.

This repository is a **beginner-level hardware and firmware adaptation** focused on building the robot using an off-the-shelf **ESP32-WROOM-32E** development board and discrete power electronics instead of a custom PCB.

## 2. My Modifications (Verified)

1. **Standalone ESP32-WROOM-32E Firmware Package**:
   - Extracted the `wroom-firmware` subset from the upstream repository and packaged it as a standalone Arduino sketch (`Firmware/Sesame_Robot/Sesame_Robot.ino` with `movement-sequences.h`, `captive-portal.h`, and `face-bitmaps.h`).
   - Preserved all original GPIO assignments (`4, 13, 14, 16, 17, 18, 19, 23`), I2C pins (`21, 22`), Wi-Fi AP/Station logic, and movement sequences without altering gait algorithms.
2. **Discrete Power Distribution & Wiring (`Hardware/Wiring/circuit.png`)**:
   - Replaced the custom Sesame Distro Board V3.2 PCB with a **7.4V 1000mAh 2S LiPo**, **main switch**, **XL4015 buck converter** (tuned to `5.0V`), and a **Veroboard servo power bus** with cut signal tracks.
   - Wired the `128×64` I2C OLED to `GPIO 21` (SDA), `GPIO 22` (SCL), and `3.3V`.
3. **Documentation & Learning Notes**:
   - Added hardware BOM, pin mapping, wiring diagrams, and step-by-step setup documentation tailored to the ESP32-WROOM-32E build.

## 3. Implementation Status

- **Implemented**: ESP32-WROOM-32E sketch structure, 8-servo pin mapping, I2C OLED animated faces, Wi-Fi Access Point (`Sesame-Controller`) + captive portal web UI, JSON API endpoints, and Veroboard + XL4015 wiring design.
- **Unfinished / Planned**:
  - Physical robot assembly photographs (placeholders added in `Documentation/Images/`).
  - **MPU6050 IMU** integration for tilt/balance feedback (hardware/firmware not yet added).
  - Per-servo subtrim calibration (`servoSubtrim[8]` is currently `{0, 0, 0, 0, 0, 0, 0, 0}`).

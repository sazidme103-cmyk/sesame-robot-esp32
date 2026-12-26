# Sesame Robot — ESP32-WROOM-32E Hardware & Firmware Adaptation

> **Attribution & Ownership Notice:**
> This repository documents my personal hardware and firmware adaptation of the **Dorian Sesame Robot** project. The original design and applicable source code belong to their respective creators. My modifications are documented separately below.

- **Original Project**: [Dorian Sesame Robot](https://robotics.growbotics.ai/projects/hardware/sesame-robot) by Dorian Todd ([dorianborian/sesame-robot](https://github.com/dorianborian/sesame-robot))
- **License**: Apache License 2.0 (see [LICENSE](Sesame%20Robot/LICENSE))

---

## 1. Introduction & Purpose of This Adaptation

The **Sesame Robot** is an open-source 8-DOF quadruped robot with an expressive 128×64 OLED face and Wi-Fi control. While the official build uses either a **Lolin S2 Mini** or a custom **Sesame Distro Board V3.2** PCB, this repository documents my beginner-friendly adaptation using an off-the-shelf **ESP32-WROOM-32E** development board, a **7.4V 2S LiPo battery**, an **XL4015 buck converter**, and a **Veroboard power distribution bus**.

---

## 2. Robot Architecture

- **Locomotion**: 8-servo quadruped (2× MG90S servos per leg: hip stride + knee lift).
- **Controller**: ESP32-WROOM-32E running the `wroom-firmware` sketch (`Sesame_Robot.ino`).
- **Display**: 0.96" 128×64 SSD1306 I2C OLED (`0x3C`) for animated facial expressions and Wi-Fi status scrolling.
- **Connectivity**: Built-in Wi-Fi Access Point (`Sesame-Controller`) with captive portal web UI, optional Station Mode, mDNS (`sesame-robot.local`), and REST JSON API.

---

## 3. My Modifications

Only verified hardware and packaging changes are listed here (core movement algorithms, GPIO assignments, and gait sequences remain unchanged from the upstream `wroom-firmware`):

1. **Standalone ESP32-WROOM-32E Sketch Packaging**:
   - Extracted the upstream `wroom-firmware` files (`Sesame_Robot.ino`, `movement-sequences.h`, `captive-portal.h`, `face-bitmaps.h`) into a clean, standalone Arduino sketch folder (`Sesame Robot/Firmware/Sesame_Robot/`).
2. **Discrete Power Distribution & Wiring** (see [Hardware/Wiring/circuit.png](Sesame%20Robot/Hardware/Wiring/circuit.png)):
   - Replaced the custom Distro Board V3.2 PCB with a **7.4V 1000mAh 2S LiPo**, an inline main switch, an **XL4015 buck converter** tuned to **5.0V**, and a **Veroboard/stripboard** with cut copper signal tracks for the 8 servo headers.
   - Wired the 128×64 I2C OLED to `GPIO 21` (SDA), `GPIO 22` (SCL), and `3.3V` with common ground.
3. **Engineering Documentation**:
   - Added hardware BOM, verified pinout tables, wiring diagrams, and setup instructions for beginners.

---

## 4. Hardware Components & Power Distribution

See [Hardware/Components.md](Sesame%20Robot/Hardware/Components.md) for the full BOM:
- **ESP32-WROOM-32E** development board
- **8 × MG90S** micro servos
- **XL4015** DC-DC buck converter (tuned to **5.0V** output)
- **7.4V 1000mAh 2S LiPo** battery + main power switch
- **128×64 I2C OLED** (SSD1306, `0x3C`)
- **Veroboard / stripboard** for `+5V`, `GND`, and isolated PWM signal headers

**Power Rule**: Servos are powered exclusively from the **XL4015 5.0V rail** (never from the ESP32 5V/3.3V pins), with a **common ground** shared across battery `-`, XL4015 `OUT-`, Veroboard `GND`, ESP32 `GND`, and OLED `GND`.

---

## 5. GPIO Pin Mapping

Extracted directly from `Sesame Robot/Firmware/Sesame_Robot/Sesame_Robot.ino` (see [Hardware/Pin_Configuration.md](Sesame%20Robot/Hardware/Pin_Configuration.md)):

| Function | Channel / Pin | ESP32-WROOM-32E GPIO |
|---|---|---|
| Front-Right Hip (`R1`) | Servo 0 | **GPIO 4** |
| Front-Right Knee (`R2`) | Servo 1 | **GPIO 13** |
| Front-Left Hip (`L1`) | Servo 2 | **GPIO 14** |
| Front-Left Knee (`L2`) | Servo 3 | **GPIO 16** |
| Rear-Right Knee (`R4`) | Servo 4 | **GPIO 17** |
| Rear-Right Hip (`R3`) | Servo 5 | **GPIO 18** |
| Rear-Left Hip (`L3`) | Servo 6 | **GPIO 19** |
| Rear-Left Knee (`L4`) | Servo 7 | **GPIO 23** |
| OLED `SDA` / `SCL` | I2C (`0x3C`) | **GPIO 21** / **GPIO 22** |

---

## 6. Wiring Diagram & Robot Photos

![Wiring Diagram](Sesame%20Robot/Hardware/Wiring/circuit.png)

> **Robot Photographs (Placeholder)**: Physical build photos are not yet uploaded. Add photos to [Documentation/Images/](Sesame%20Robot/Documentation/Images/README.md) once assembly is photographed.

---

## 7. Firmware Installation & Wi-Fi Control

See [Documentation/Installation_Guide.md](Sesame%20Robot/Documentation/Installation_Guide.md) for full steps:
- **Board**: `ESP32 Dev Module` (Arduino ESP32 core `v2.0.0+`).
- **Required Libraries**:
  - `ESP32Servo` (**v3.0.9** recommended)
  - `Adafruit SSD1306`
  - `Adafruit GFX Library`
- **Wi-Fi Control**: Connect to the **`Sesame-Controller`** AP (default password: `12345678`) to open the captive portal web UI (`http://192.168.4.1`), or enable Station Mode in `Sesame_Robot.ino` to access `http://sesame-robot.local`.

---

## 8. Implementation Status, Limitations & Future Improvements

- **Working / Implemented**: Standalone ESP32-WROOM-32E firmware, 8-servo pin mapping, I2C OLED face animations, Wi-Fi AP/captive portal web UI, and verified Veroboard + XL4015 wiring diagram.
- **Known Limitations**:
  - `servoSubtrim[8]` is currently all zeros (`{0, 0, 0, 0, 0, 0, 0, 0}`); physical horn alignment/calibration is still required per build.
  - ESP32 is powered separately via USB during initial testing in the current wiring diagram.
- **Future Improvements**:
  - Integrate an **MPU6050 IMU** for tilt sensing and active balance stabilization.
  - Add a dedicated 5V regulator/buck path for untethered ESP32 power.
  - Upload physical robot build photographs to `Sesame Robot/Documentation/Images/`.

---

## 9. Acknowledgements

- Created from the open-source **[Dorian Sesame Robot](https://robotics.growbotics.ai/projects/hardware/sesame-robot)** by **Dorian Todd** (`dorianborian`), distributed under the **Apache License 2.0**.
- See [References/Original_Project.md](Sesame%20Robot/References/Original_Project.md) for full upstream file attribution.

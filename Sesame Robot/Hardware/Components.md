# Hardware Components

This document lists the actual hardware components used in this ESP32-WROOM-32E adaptation of the Dorian Sesame Robot, replacing the original custom **Sesame Distro Board V3.2** PCB with off-the-shelf modules and a Veroboard power bus.

## Verified Components

| Component | Qty | Specification / Notes | Status |
|---|---|---|---|
| **Microcontroller** | 1 | **ESP32-WROOM-32E** development board (3.3V logic, built-in Wi-Fi, I2C, PWM) | Integrated |
| **Actuators** | 8 | **MG90S** metal-gear micro servos (4.8–6.0V, 2 per leg: hip + knee) | Integrated |
| **Display** | 1 | **0.96" 128×64 I2C OLED** (SSD1306, 4-pin: VCC, GND, SDA, SCL; address `0x3C`) | Integrated |
| **Battery** | 1 | **7.4V 1000mAh 2S LiPo** battery pack | Integrated |
| **Voltage Regulator** | 1 | **XL4015** DC-DC Buck Converter (step-down tuned to **5.0V** regulated output for servos) | Integrated |
| **Power Distribution** | 1 | **Veroboard / Stripboard** with dedicated `+5V` rail, `GND` rail, and cut signal tracks for 8× 3-pin servo headers | Integrated |
| **Power Switch** | 1 | Inline main switch on `+7.4V` battery feed | Integrated |
| **IMU Sensor** | 1 | **MPU6050** 6-axis accelerometer/gyroscope | **Planned / Not yet integrated** |

## Differences vs. Original Dorian Sesame BOM

- **Original**: Uses either a **Lolin S2 Mini** (hand-wired) or the custom **Sesame Distro Board V3.2** (ESP32-S3 + onboard power distribution + Bambu Lab 14500 7.4V 800mAh Li-ion battery).
- **This Adaptation**: Uses an **ESP32-WROOM-32E** dev board paired with an external **XL4015 buck converter** (`7.4V 2S LiPo → 5.0V`) and a **Veroboard servo power bus**.

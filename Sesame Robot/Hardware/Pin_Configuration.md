# GPIO Pin Configuration & Power Distribution

All pin assignments below are extracted directly from `Firmware/Sesame_Robot/Sesame_Robot.ino` and `Firmware/Sesame_Robot/movement-sequences.h`, and match the wiring diagram in `Hardware/Wiring/circuit.png`.

## 1. Servo GPIO Mapping (ESP32-WROOM-32E)

Defined in `Sesame_Robot.ino`:
```cpp
const int servoPins[8] = {4, 13, 14, 16, 17, 18, 19, 23};
```

| Array Index | Servo Name (`ServoName`) | Leg & Joint Role | ESP32 GPIO |
|---|---|---|---|
| `0` | `R1` | Front-Right Hip | **GPIO 4** |
| `1` | `R2` | Front-Right Knee | **GPIO 13** |
| `2` | `L1` | Front-Left Hip | **GPIO 14** |
| `3` | `L2` | Front-Left Knee | **GPIO 16** |
| `4` | `R4` | Rear-Right Knee | **GPIO 17** |
| `5` | `R3` | Rear-Right Hip | **GPIO 18** |
| `6` | `L3` | Rear-Left Hip | **GPIO 19** |
| `7` | `L4` | Rear-Left Knee | **GPIO 23** |

## 2. OLED Display I2C Mapping

Defined in `Sesame_Robot.ino` (`128×64` SSD1306 at I2C address `0x3C`):

| OLED Pin | Connection | ESP32 Pin / Rail |
|---|---|---|
| `SDA` | I2C Data | **GPIO 21** (`I2C_SDA`) |
| `SCL` | I2C Clock | **GPIO 22** (`I2C_SCL`) |
| `VCC` | Logic Power | **3.3V** (from ESP32 3.3V pin) |
| `GND` | Ground | **GND** (Common Ground) |

## 3. Power Distribution Architecture

As documented in `Hardware/Wiring/circuit.png`:
1. **Battery Feed**: `7.4V 1000mAh 2S LiPo` → Main Power Switch → `XL4015 Buck Converter` (`IN+` / `IN-`).
2. **Servo Power Rail (`+5V`)**: `XL4015` output (tuned to **5.0V**) → Veroboard `+5V` continuous rail → Red (`+`) pins of all 8× MG90S servo headers. Servos are **never** powered from the ESP32 `5V`/`3.3V` pins.
3. **Common Ground (`GND`)**: `XL4015 OUT-` → Veroboard `GND` continuous rail → Brown (`-`) pins of all 8 servos, **ESP32 `GND`**, and **OLED `GND`**.
4. **Signal Isolation on Veroboard**: The copper signal strip on the bottom of the Veroboard is cut between every adjacent servo header so all 8 GPIO PWM signals (`GPIO 4, 13, 14, 16, 17, 18, 19, 23`) remain isolated.
5. **ESP32 Power**: Powered via USB during programming/testing (sharing common `GND` with the servo rail).

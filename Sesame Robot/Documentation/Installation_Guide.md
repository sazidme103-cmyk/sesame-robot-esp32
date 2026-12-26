# Firmware Installation & Wi-Fi Control Guide

## 1. Prerequisites

1. **Arduino IDE** (v2.0 or newer).
2. **ESP32 Board Package**:
   - In Arduino IDE: **File → Preferences**, add Additional Board Manager URL:
     `https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json`
   - Open **Tools → Board → Boards Manager**, search `ESP32`, and install **esp32 by Espressif Systems** (`v2.0.0+`).
3. **Required Libraries** (via **Tools → Manage Libraries**):
   - `ESP32Servo` — **install v3.0.9** (newer versions have a known multi-channel interference issue: `madhephaestus/ESP32Servo#103`).
   - `Adafruit SSD1306`
   - `Adafruit GFX Library`

## 2. Flashing the Firmware

1. Open `Firmware/Sesame_Robot/Sesame_Robot.ino` in Arduino IDE (keep all `.h` files in the same `Sesame_Robot/` folder).
2. Select **Tools → Board → ESP32 Arduino → ESP32 Dev Module** (for ESP32-WROOM-32E).
3. Select the COM port under **Tools → Port**.
4. *(Optional)* To connect to your home Wi-Fi in addition to AP mode, edit lines 20–22 of `Sesame_Robot.ino` before uploading (do **not** commit real Wi-Fi passwords to GitHub):
   ```cpp
   #define NETWORK_SSID "YourWiFiName"
   #define NETWORK_PASS "YourWiFiPassword"
   #define ENABLE_NETWORK_MODE true
   ```
5. Click **Upload**. Open Serial Monitor at **115200 baud** to view boot status and IP addresses.

## 3. Wi-Fi Connection & Control

- **Access Point (AP) Mode (Default)**:
  - The robot creates a Wi-Fi network named **`Sesame-Controller`** (default password: **`12345678`**).
  - Connect with a phone or laptop; the captive portal opens automatically (or browse to `http://192.168.4.1`).
- **Station Mode**:
  - When connected to a local 2.4 GHz Wi-Fi network, access the web UI or JSON API (`/api/command`, `/api/status`) via `http://sesame-robot.local` or the IP printed in Serial Monitor.

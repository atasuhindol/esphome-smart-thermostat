# ESPHome Smart Thermostat (Combi Boiler Controller)

A fully local, open-source smart thermostat built on **ESP8266 (NodeMCU v2)** and **ESPHome**, featuring a custom 3D-printed enclosure with a circular bezel cutout tailored for a **0.96" SSD1306 OLED** display, external **DHT22** climate sensing, physical control buttons, and dry-contact relay switching for combi boilers[cite: 4].

![Smart Thermostat Working Prototype](assets/real.jpg)

---

## ✨ Features

- **Home Assistant Native Integration:** Seamless control via ESPHome API with Bang-Bang hysteresis climate control (`default: 23.0°C - 24.0°C`).
- **Custom Circular OLED UI:** Draws a 62px diameter circular frame centered on the 128x64 SSD1306 display to align cleanly with the round physical aperture of the 3D-printed housing[cite: 4].
- **Physical Tactile Controls:** Dedicated `UP` and `DOWN` buttons adjust the target temperature range in `0.5°C` increments.
- **Auto-Reverting Target Preview:** Pressing either button triggers a 5-second timeout script (`mode: restart`) that temporarily displays the active target range before returning to the main ambient temperature and humidity screen.
- **Thermal Isolation Design:** Mounts the DHT22 sensor externally on the side wall to prevent self-heating from the ESP8266 and OLED display from skewing room temperature readings[cite: 4].
- **Fail-Safe Operation:** Works independently of Wi-Fi or Home Assistant once booted; local hysteresis and physical buttons remain fully operational offline.

---

## 🎨 CAD & Hardware Gallery

| Photorealistic Render | Internal Mechanical Assembly |
| :---: | :---: |
| ![Render](assets/render.png) | ![Internal CAD](assets/dev2.png) |

| Exterior CAD View | Live Hardware Build |
| :---: | :---: |
| ![Exterior CAD](assets/dev1.png) | ![Real Build](assets/real.jpg) |

---

## 🛠️ Hardware & Bill of Materials (BOM)

| Component | Specification / Notes |
| :--- | :--- |
| **Microcontroller** | ESP8266 NodeMCU v2 (ESP-12E) |
| **Display** | 0.96" I2C OLED Display (SSD1306, 128x64, `0x3C`) |
| **Sensor** | DHT22 (AM2302) Digital Temperature & Humidity Sensor |
| **Relay** | 1-Channel 5V Relay Module (Dry contact / COM-NO for combi boiler) |
| **Buttons** | 2x Momentary Tactile Push Buttons |
| **Fasteners** | M2 / M3 screws for internal mounting brackets & back cover |
| **Power Supply** | 5V DC USB (Micro-USB / USB-C) |
| **Enclosure** | Custom 3D-printed housing with internal retention brackets |

---

## 🔌 Pinout & Wiring

| Peripheral | Pin / Signal | NodeMCU v2 Pin | GPIO | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **SSD1306 OLED** | SDA | `D2` | GPIO4 | I2C Data |
| **SSD1306 OLED** | SCL | `D1` | GPIO5 | I2C Clock |
| **DHT22 Sensor** | DATA | `D7` | GPIO13 | External 10kΩ pull-up recommended if using bare sensor |
| **Boiler Relay** | IN / SIG | `D3` | GPIO0 | Check `inverted: true` if using a Low-Level Trigger relay |
| **Temp Up Button** | Signal | `D6` | GPIO12 | Connected to GND (Internal `INPUT_PULLUP` enabled) |
| **Temp Down Button**| Signal | `D5` | GPIO14 | Connected to GND (Internal `INPUT_PULLUP` enabled) |

> **⚠️ High-Voltage Safety Warning:** Most modern combi boilers use a low-voltage (24V DC or dry-contact) room thermostat input, while older models may switch 230V AC mains. Always verify your boiler's manual and disconnect mains power before wiring the relay's `COM` and `NO` (Normally Open) terminals.

---

## 🚀 Installation & Setup

1. **Clone the Repository:**
   ```bash
   git clone [https://github.com/atasuhindol/esphome-smart-thermostat.git](https://github.com/atasuhindol/esphome-smart-thermostat.git)
   cd esphome-smart-thermostat
   ```

2. **Create `secrets.yaml`:**
   Create a `secrets.yaml` file in the root directory and populate your credentials:
   ```yaml
   wifi_ssid: "YOUR_WIFI_SSID"
   wifi_password: "YOUR_WIFI_PASSWORD"
   api_encryption_key: "YOUR_32_BYTE_BASE64_ENCRYPTION_KEY"
   ota_password: "YOUR_OTA_PASSWORD"
   fallback_ap_password: "YOUR_FALLBACK_AP_PASSWORD"
   ```

3. **Compile & Flash:**
   Using the ESPHome CLI or Home Assistant ESPHome Dashboard:
   ```bash
   esphome run smart-thermostat.yaml
   ```

4. **Relay Logic Check:**
   If your combi boiler turns **ON** when Home Assistant shows the thermostat state as **OFF / Idle**, uncomment `inverted: true` under the `switch` block in `smart-thermostat.yaml`.

---

## 🖨️ 3D Printing & Assembly Notes

- **Enclosure Architecture:** Features a square main body with a raised cylindrical bezel that frames the active area of the 0.96" SSD1306 module while hiding its PCB borders[cite: 2, 4].
- **Internal Retention:** Uses dedicated internal cross-bars/brackets to rigidly secure the OLED module and electronics without relying on glue[cite: 3].
- **Recommended Material:** PETG or ABS/ASA (preferred over PLA to prevent warping near warm walls or radiators).
- **Print Orientation:** Print the front face down on a textured or smooth PEI sheet for a clean cosmetic finish.

---

## 📄 License

This project is open-source and available under the **MIT License**.

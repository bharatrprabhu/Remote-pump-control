# ESP8266 Smart Pump Controller

A modular, IoT-enabled water pump controller built for the **ESP8266**. It supports local browser control, remote control over **MQTT (TLS/WebSockets)** via a GitHub Pages dashboard, daily NTP auto-start scheduling, automatic runtime safety shutoff, and dual Over-The-Air (OTA) firmware/filesystem updates.

---

## Features

* **Dual-Relay Momentary Pulse Control:** Drives separate `START` (5s pulse) and `STOP` (5s pulse) relays for latching contactors or motor starters.
* **Automatic Safety Shutoff:** Automatically stops the pump after a configurable maximum run duration (default: 1 hour).
* **Daily Auto-Start Scheduler:** Syncs time via NTP with configurable timezone offsets and triggers the pump once daily at a chosen time.
* **Local Web Interface (LittleFS):**
  * **Operation (`/`):** Live pump status (`RUNNING` / `STOPPED`), manual `START` / `STOP`, and runtime limit adjustment.
  * **Wi-Fi Setup (`/wifi.html`):** Built-in Wi-Fi network scanner, **Dynamic (DHCP)** or **Static IPv4** assignment, and fallback Access Point (`PumpController-Setup`).
  * **Remote & Schedule (`/remote.html`):** Daily schedule configuration, password management, external dashboard launcher, and browser-based `.bin` / `.littlefs.bin` OTA updates.
* **Remote MQTT Control:** Connects to `://hivemq.com` using dynamic MAC-based topics (`ESP<MAC>/command`, `ESP<MAC>/status`, `ESP<MAC>/duration`) protected by a hardware control password.
* **mDNS & Network Discovery:** Automatically advertises itself on the local network as `http://ESP<MAC>.local` and supports wireless flashing via **ArduinoOTA**.

---

## Hardware Requirements & Pinout

* **Microcontroller:** ESP8266 (NodeMCU v2/v3, Wemos D1 Mini, or ESP-12F)
* **Relay Module:** 2-Channel 5V/3.3V Relay Module (connected to contactor start/stop coils)

* or LC-Relay-ESP12-4R-MV with builtin above hardware.

| Function | ESP8266 GPIO | NodeMCU Pin | Behavior |
| :--- | :--- | :--- | :--- |
| **Start Relay** | `GPIO 5` | `D1` | Pulses `HIGH` for 5 seconds on Start |
| **Stop Relay** | `GPIO 4` | `D2` | Pulses `HIGH` for 5 seconds on Stop or Timeout |

---

## Project Architecture

```text
PumpController/
├── PumpController.ino        # Main entry point (setup & non-blocking loop)
├── Config.h                  # Hardware pins, default passwords, broker & timing constants
├── NetworkManager.h / .cpp   # Wi-Fi connection, Static/DHCP IPv4, AP fallback, & mDNS
├── StorageManager.h / .cpp   # Persistent EEPROM storage for the control password
├── PumpControl.h / .cpp      # Non-blocking relay pulse timers & auto-shutoff logic
├── ScheduleManager.h / .cpp  # NTP clock sync & daily auto-start trigger (/schedule.json)
├── MqttHandler.h / .cpp      # MQTT connection, retained status, & command authentication
├── WebConfig.h / .cpp        # Local HTTP server, JSON APIs, & browser OTA (/update)
├── OtaManager.h / .cpp       # Wireless ArduinoOTA handler (ESP<MAC>)
├── data/                     # LittleFS web assets
│   ├── index.html            # Local Operation UI
│   ├── wifi.html             # Local Wi-Fi & Static IPv4 Configuration UI
│   └── remote.html           # Local Schedule, Security, & Browser OTA UI
└── dashboard/                # Static web app for GitHub Pages
    └── index.html            # Remote MQTT WebSocket Dashboard (WSS port 8884)
```

---

## Required Libraries

Install the following libraries via the **Arduino Library Manager** (alongside the **ESP8266 Board Package v3.x+**):

1. **PubSubClient** by Nick O'Leary
2. **NTPClient** by Fabrice Weinberg

*(Built-in ESP8266 core libraries used: `ESP8266WiFi`, `ESP8266WebServer`, `ESP8266mDNS`, `LittleFS`, `EEPROM`, `ArduinoOTA`, `Updater`).*

---

## Setup & Installation

### 1. Configure `Config.h`
Before flashing, open `Config.h` and update:
* `GITHUB_PAGES_URL`: Set this to your deployed GitHub Pages URL (e.g., `https://<username>.github.io/Remote-pump-control/`).
* `OTA_PASSWORD`: Set your wireless ArduinoOTA password (default: `"admin"`).
* `DEFAULT_PASSWORD`: Set the fallback hardware control password (default: `"admin"`).

### 2. Flash Firmware & LittleFS Filesystem
1. Open `PumpController.ino` in the Arduino IDE.
2. Go to **Tools > Flash Size** and select a partition scheme with filesystem and OTA space (e.g., **`4MB (FS:2MB OTA:~1019KB)`**).
3. Upload the sketch over USB (**Sketch > Upload**).
4. Close the Serial Monitor and upload the `data/` folder using **ESP8266 LittleFS Data Upload** (IDE 1.8.x) or **Upload LittleFS to Pico/ESP8266/ESP32** (IDE 2.x).

### 3. Deploy the Remote Dashboard (GitHub Pages)
1. Place `dashboard/index.html` into the root (or `/docs` folder) of your GitHub repository.
2. Go to **Repository Settings > Pages**, select your branch, and click **Save**.

---

## First-Time Wi-Fi & Device Setup

1. On first boot, the ESP8266 creates a Wi-Fi Access Point:
   * **SSID:** `PumpController-Setup`
   * **Password:** `12345678`
2. Connect to the hotspot and open **`http://192.168.4`**.
3. Click **Scan Available Networks**, choose your router's SSID, enter your Wi-Fi password, select **Dynamic (DHCP)** or **Static IP**, and click **Save Wi-Fi & Reboot**.
4. Once connected to your home network, access the device anytime at:
   * **`http://ESP<MAC>.local/`** (mDNS hostname)
   * Or your assigned Static/DHCP IPv4 address.

---

## MQTT Protocol Specification

Each board automatically generates a unique Device ID formatted as `ESP` followed by its uppercase MAC address without colons (e.g., `ESP246F28A1B2C3`).

| Topic | Direction | Payload Format | Description |
| :--- | :--- | :--- | :--- |
| `<DeviceID>/command` | Subscribe | `1:<password>` or `0:<password>` | Starts (`1`) or stops (`0`) the pump. |
| `<DeviceID>/duration` | Subscribe | `<hours>:<password>` | Updates auto-shutoff limit (e.g., `1.5:admin`). |
| `<DeviceID>/status` | Publish (Retained) | `ON:<low32EpochMs>:<runLimitMs>` | Published when running; includes start timestamp for live countdown. |
| `<DeviceID>/status` | Publish (Retained) | `OFF` or `OFFLINE` | Published when stopped or via MQTT Last Will & Testament (LWT). |

---

## Over-The-Air (OTA) Updates

Once connected to Wi-Fi, you can update the board wirelessly using either method:
* **Browser Upload:** Open `http://ESP<MAC>.local/remote.html`, select a compiled `.bin` (sketch) or `.littlefs.bin` (filesystem) file, enter your control password, and click **Upload & Flash**.
* **Arduino IDE Network Port:** Select **`ESP<MAC> at <IP>`** under **Tools > Port** and upload directly over Wi-Fi.

---

## Security Notice

This project uses the public `://hivemq.com` MQTT broker by default for convenience. For production deployments:
* Change the default hardware control password (`admin`) immediately on `/remote.html`.
* Consider switching to a private MQTT broker with username/password authentication and TLS encryption (port `8883`).

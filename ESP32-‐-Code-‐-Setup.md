# Setup & Configuration

This guide walks you through setting up the Arduino IDE, installing necessary libraries, and uploading the firmware to your ESP32 board.

---

## 📋 Prerequisites

*   **Hardware:** An ESP32-WROOM development board and a Micro-USB cable.
*   **Software:** The latest version of the [Arduino IDE](https://www.arduino.cc/en/software).

---

## ⚙️ 1. Arduino IDE Environment Setup

Before compiling, you need to configure the Arduino IDE to work with the ESP32 and install the project's dependencies.

### Step 1: Add ESP32 Board Manager URL

1.  Open the Arduino IDE.
2.  Go to `File` > `Preferences` (or `Arduino IDE` > `Settings...` on macOS).
3.  In the "Additional Board Manager URLs" field, paste the following URL:
    ```
    https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
    ```
4.  Click `OK`.

### Step 2: Install the ESP32 Core

1.  Go to `Tools` > `Board` > `Boards Manager...`.
2.  In the search bar, type `esp32`.
3.  Find the "esp32 by Espressif Systems" package and click `Install`. The firmware was developed with version **3.2.0**, so using this is **HIGHLY** recommended.

### Step 3: Install Required Libraries

1.  Go to `Tools` > `Manage Libraries...` (or `Sketch` > `Include Library` > `Manage Libraries...`).
2.  Use the search bar in the Library Manager to find and install each of the following libraries. For maximum compatibility, it is highly recommended to install the specific versions listed below, as newer versions may introduce breaking changes.

| Library Name            | Author(s)         | Version |
| :---------------------- | :---------------- | :------ |
| `AccelStepper`          | Mike McCauley     | `1.64`  |
| `ArduinoJson`           | Benoit Baluchon   | `7.4.1` |
| `ESP Async WebServer`   | ESP32Async        | `3.7.7` |
| `AsyncTCP`              | ESP32Async        | `3.4.2` |

---

## 🚀 2. Compiling and Uploading

Once the environment is set up, you can flash the firmware.

1.  **Open Project:** Open the main `.ino` file in the Arduino IDE.
2.  **Select Board:** Go to `Tools` > `Board` > `ESP32 Arduino` and select a board definition. **`ESP32-WROOM-DA Module`** or a generic **`DOIT ESP32 DEVKIT V1`** are good choices.
3.  **Select Port:** Connect your ESP32 to your computer. Go to `Tools` > `Port` and select the correct serial/COM port.
4.  **Upload:** Click the "Upload" button (the arrow pointing to the right). The IDE will compile the code and flash it to the board. You may need to hold the "BOOT" button on your ESP32 when the IDE shows "Connecting...".

---

## 💾 Firmware Specifications

The firmware is built using the Arduino framework for the ESP32.

### 1. Libraries & Dependencies

The following libraries are required to compile the firmware. All have been tested with the specified versions.

| Library               | Version | Author            | Notes                                   |
| :-------------------- | :------ | :---------------- | :-------------------------------------- |
| `WiFi.h`              | Internal| Espressif Systems | Used for core networking functions      |
| `time.h`              | Internal| Espressif Systems |                                         |
| `esp_task_wdt.h`      | Internal| Espressif Systems | Watchdog Timer                          |
| `ETH.h`               | Internal| Espressif Systems | For LAN8720 Ethernet connectivity       |
| `AccelStepper`        | 1.64    | Mike McCauley     | Stepper motor control and acceleration  |
| `ArduinoJson`         | 7.4.1   | Benoit Baluchon   | For parsing JSON commands (if used)     |
| `AsyncTCP`            | 3.4.2   | ESP32Async        | Asynchronous TCP networking foundation  |
| `ESP Async WebServer` | 3.7.7   | ESP32Async        | For handling incoming HTTP commands     |

### 2. Build Environment & Configuration

The project was compiled and uploaded using the following environment:

*   **IDE:** Arduino IDE
*   **Version:** `2.3.6` (Date: `2025-04-09T11:22:51.016Z`)
*   **CLI Version:** `1.2.0`
*   **Board Manager:** `esp32` by Espressif Systems, version `3.2.0`
*   **Board:** `ESP32-WROOM-DA Module`

---

## Dive Deeper

*   **[Firmware Architecture & Core Concepts](Firmware-Architecture)**
*   **[Firmware API Reference](Firmware-API-Reference)**
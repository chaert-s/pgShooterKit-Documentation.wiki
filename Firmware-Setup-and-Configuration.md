# Firmware Setup & Configuration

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

## Dive Deeper

*   **[Firmware Architecture & Core Concepts](Firmware-Architecture)**
*   **[Firmware API Reference](Firmware-API-Reference)**
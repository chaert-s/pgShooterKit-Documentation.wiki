# ESP32 Motor Controller

This document provides detailed hardware and software specifications for the `pgShooterKit` motor control unit, which is based on the ESP32-WROOM microcontroller.

---

## 🔩 Hardware Specifications

The core of the motor control system is an **ESP32-WROOM** module. It communicates with the main macOS application over Ethernet via a **LAN8720** module and controls the stepper motors.

### 1. ESP32 to LAN8720 Ethernet Connection

Proper wiring between the ESP32 and the LAN8720 module is critical for network communication.

| GPIO on ESP32 | LAN8720 Module Pin | Function      |
| :------------ | :----------------- | :------------ |
| `GPIO22`      | `TX1`              | Ethernet TX   |
| `GPIO21`      | `TX-EN`            | Ethernet TX   |
| `GPIO25`      | `RX0`              | Ethernet RX   |
| `GPIO17/TX2`  | `nINT`             | Interrupt     |
| `GPIO18`      | `MDIO`             | Management    |
| `GPIO19`      | `TX0`              | Ethernet TX   |
| `GPIO26`      | `RX1`              | Ethernet RX   |
| `GPIO27`      | `CRS`              | Carrier Sense |
| `GPIO23`      | `MDC`              | Management    |
| `3V3`         | `VCC`              | Power         |
| `GND`         | `GND`              | Ground        |
| `GND`         | `NC`               | Not Connected |

> ⚠️ **Critical Clock Signal Note**
> The internal clock of the LAN8720 has been **disabled** by soldering its activation pin to NC (and grounding it). This modification allows a more stable clock signal to be sent *from* the ESP32 to the LAN8720 module. This is necessary because the required GPIO0 pin on the ESP32 is not accessible to *receive* the clock signal.
>
> If this soldering is faulty, both devices may activate their own clocks, resulting in subpar networking performance and frequent connection dropouts.

### 2. Motor Connections (via VGA Connector)

The ESP32 sends signals for motor control through a standard VGA connector.

| VGA Pin | GPIO on ESP32 | Function         |
| :------ | :------------ | :--------------- |
| `1`     | `GND`         | Ground           |
| `2`     | `GND`         | Ground           |
| `3`     | `GPIO12`      | Tilt Direction   |
| `4`     | `GPIO14`      | Turn Direction   |
| `5`     | `GPIO32`      | Focus Direction  |
| `6`     | `GND`         | Ground           |
| `7`     | `GPIO13`      | Tilt Step        |
| `8`     | `GPIO15`      | Turn Step        |
| `9`     | `GPIO33`      | Focus Step       |

### 3. ESP32 DevKit V1 Pinout Reference

For general-purpose debugging and cross-referencing, here is the standard pinout for the ESP32 DevKit V1 board.

<!-- 
IMPORTANT: To make this image appear, you need to:
1. Clone your wiki repository (`git clone https://github.com/YOUR_USERNAME/YOUR_REPO.wiki.git`).
2. Add the image file (e.g., `esp32-pinout.png`) to the cloned folder.
3. Commit and push the changes.
4. Update the link below to point to the image file name.
-->
![ESP32 DEVKIT V1 Pinout](https://github.com/chaert-s/pgShooterKit-Documentation/blob/main/sources/board%20pinout.png)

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
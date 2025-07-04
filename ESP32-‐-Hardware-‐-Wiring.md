# ESP32 Hardware & Wiring

This document provides detailed hardware specifications for the `pgShooterKit` motor control unit, which is based on the ESP32-WROOM microcontroller.

---

## 🔩 Hardware Specifications

The core of the motor control system is an **ESP32-WROOM** module. It communicates with the main macOS application over Ethernet via a **LAN8720** module and controls the stepper motors.

### 1. ESP32 to LAN8720 Ethernet Connection

Proper wiring between the ESP32 and the LAN8720 module is as listed below. On the ESP32 DEVKIT V1, GPIO Pins are marked as "D" with the exception of GPIO 17, which is listed as TX2.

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

The ESP32 sends serial signals for motor control through a standard VGA connector.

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

### 3. VGA Board Pinout Reference
As the VGA Board wiring is slightly unintuitive, the exact use of pins is listed below.
![VGA Board Front](https://github.com/chaert-s/pgShooterKit-Documentation/blob/main/sources/VGA_front.heic)
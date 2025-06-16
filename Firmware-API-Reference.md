# Firmware API Reference

This document provides a detailed reference for the HTTP API exposed by the ESP32 firmware. The main macOS application uses these endpoints to control and query the motor rig.

---

## 📡 Control & Command Endpoints

These endpoints are used to issue commands to the rig, such as moving a motor or resetting a state.

### `GET /`

This is the primary endpoint for all motor movements. It accepts a set of query parameters to define the target motor, position, and speed.

> **Note:** This is an **asynchronous** command. The server will respond with `200 OK` as soon as the command is successfully placed on the motor queue, **not** after the physical movement is complete. Use the `/status` or `/positions` endpoints to track progress.

#### Parameters

| Parameter     | Required | Description                                                               | Example Value  |
| :------------ | :------- | :------------------------------------------------------------------------ | :------------- |
| `motor`       | Yes      | The motor to move. Must be `turn`, `tilt`, or `focus`.                    | `turn`         |
| `speed_ratio` | Yes      | A float from `0.0` to `1.0` representing a percentage of the max speed.   | `0.8`          |
| `angle`       | Varies   | The target angle in degrees. Required if `motor` is `turn` or `tilt`.     | `45.5`         |
| `distance`    | Varies   | The target distance in mm. Required if `motor` is `focus`.                | `2.1`          |
| `relative`    | No       | If set to `true`, performs a relative move. Default is absolute `moveTo`. | `true`         |

#### Example Requests

*   **Move turn motor to an absolute angle:**
    ```http
    GET http://<ESP_IP>/?motor=turn&angle=90&speed_ratio=1.0
    ```
*   **Move tilt motor to an absolute angle:**
    ```http
    GET http://<ESP_IP>/?motor=tilt&angle=-30.5&speed_ratio=0.5
    ```
*   **Move focus motor by a relative distance:**
    ```http
    GET http://<ESP_IP>/?motor=focus&distance=0.5&speed_ratio=0.9&relative=true
    ```

#### Responses

*   **`200 OK`**: `Motor command sent to task.` (When command is successfully queued)
*   **`400 Bad Request`**: Error message if required parameters are missing or invalid.
*   **`503 Service Unavailable`**: `Motor command queue full. Try again later.`

---

### `GET /focus_steps_zero`

Resets the internal step counter for the focus motor to `0`. This is used for calibrating the home position of the focus rail.

*   **Example Request:** `GET http://<ESP_IP>/focus_steps_zero`
*   **Success Response (`200 OK`):** `Focus position reset command sent.`

### `GET /setstart`

Resets the internal `moveIndex` counter to `0`. This is intended to be called at the beginning of a new photogrammetry scan sequence.

*   **Example Request:** `GET http://<ESP_IP>/setstart`
*   **Success Response (`200 OK`):** `Start Environment Set`

---

## 📊 Status & Diagnostic Endpoints

These endpoints are used to retrieve information and status from the rig without changing its state.

### `GET /positions`

Returns the current position of all three motors in both machine steps and human-readable units (degrees/mm). This is the primary endpoint for getting detailed feedback.

*   **Example Request:** `GET http://<ESP_IP>/positions`
*   **Success Response (`200 OK`, `application/json`):**
    ```json
    {
      "turn_angle": 90.0,
      "turn_steps": 96000,
      "tilt_angle": -30.5,
      "tilt_steps": -84722,
      "focus_distance": 2.1,
      "focus_steps": 13440
    }
    ```

### `GET /status`

A lightweight endpoint that returns the combined `distanceToGo()` for all motors. If this value is `0`, all motors have reached their target positions and are idle.

*   **Example Request:** `GET http://<ESP_IP>/status`
*   **Success Response (`200 OK`, `text/plain`):** A single integer representing total steps remaining.
    ```
    0
    ```

### `GET /contest`

A simple connection test endpoint. Useful for verifying that the ESP32 is online and the web server is responsive.

*   **Example Request:** `GET http://<ESP_IP>/contest`
*   **Success Response (`200 OK`):** `Connection Tested`

### `GET /uptime`

Returns the number of seconds since the ESP32 was last booted.

*   **Example Request:** `GET http://<ESP_IP>/uptime`
*   **Success Response (`200 OK`):** A single integer representing uptime in seconds.
    ```
    3600
    ```
---

## Dive Deeper

*   **[Firmware Architecture & Core Concepts](Firmware-Architecture)**
*   **[Firmware Setup & Configuration](Firmware-Setup-and-Configuration)**
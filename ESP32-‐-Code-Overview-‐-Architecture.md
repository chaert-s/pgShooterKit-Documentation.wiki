# Firmware Architecture & Core Concepts

The ESP32 firmware controls the motors and provides real-time insight into their current status. This document explains its multi-tasking architecture, which is designed for responsive, non-blocking motor control.

---

## 🏛️ Core Architecture: A Dual-Task Model

Unlike running everything in a single `loop()`, this firmware uses **FreeRTOS**, the real-time operating system built into the ESP32 framework. It separates responsibilities into two primary, parallel tasks to ensure that receiving network commands never interrupts a smooth motor movement and the real-time motor status is always available.

```mermaid
graph TD
    subgraph "ESP32 Firmware"
        direction LR
        A["💻 macOS App"] -- HTTP Request --> B{"🌐 HTTP Server Task<br>(Handles Web Requests)"};
        B -- Puts Command on Queue --> C[("📬<br>Motor Command<br>Queue")];
        D{"🤖 Motor Control Task<br>(motorControlTask)"} -- Pulls Command from Queue --> C;
        D -- Continuously Runs Motors --> E["⚙️ Stepper Motors"];
        B -- Reads Status --> F{"Volatile<br>MotorStatus_t<br>Struct"};
        D -- Continuously Updates Status --> F;
    end

    style B fill:#D6EAF8,stroke:#333
    style D fill:#D5F5E3,stroke:#333
```

### Key Components:

1.  **HTTP Server Task (Implicit):** Managed by the `ESPAsyncWebServer` library. This task runs in the background, listening for incoming HTTP requests from the main macOS application. When a valid request is received, it parses it and places a command onto the queue. It runs on a lower priority.

2.  **Motor Command Queue (`motorCommandQueue`):** This is the critical communication channel between the two tasks. It's a "First-In, First-Out" (FIFO) queue that safely passes `MotorCommand_t` data from the web server task to the motor control task. This decouples the tasks, preventing the web server from having to wait for a motor to finish moving.

3.  **Motor Control Task (`motorControlTask`):** This is the high-priority worker. It runs in an infinite loop with two main jobs:
    *   Check the queue for any new commands.
    *   Continuously call the `stepper.run()` methods for all motors. This is essential, as `AccelStepper` requires frequent calls to generate the step pulses for smooth acceleration and movement.

4.  **Shared Status Struct (`currentMotorStatus`):** A `volatile` struct that holds the current position and distance-to-go for all motors. The `motorControlTask` updates it constantly, and the HTTP Server task reads from it to respond to `/status` or `/positions` requests. The `volatile` keyword ensures the compiler always reads the fresh value from memory, which is crucial for thread safety.

---

## 🔄 The Code Flow Explained

1.  **`setup()`:**
    *   Initializes the Ethernet connection (`ETH.begin()`).
    *   Initializes the `AccelStepper` objects with default speed and acceleration.
    *   Creates the `motorCommandQueue`.
    *   **Crucially, it creates and starts the `motorControlTask` using `xTaskCreatePinnedToCore`**, dedicating it to a specific CPU core (Core 0) for consistent performance.
    *   Defines all the HTTP server endpoints (e.g., `/`, `/status`).
    *   Starts the HTTP server (`server.begin()`).

2.  **`loop()`:**
    *   The main `loop()` is intentionally kept very light. Its primary job is to handle non-critical tasks like checking for physical button presses and yielding CPU time with `vTaskDelay(1)`. All heavy lifting for motor control is offloaded to the dedicated task.

3.  **An HTTP Request Lifecycle (Example: Move Turn Motor):**
    1.  The macOS app sends a request: `http://<ESP_IP>/?motor=turn&angle=45&speed_ratio=0.8`
    2.  The `ESPAsyncWebServer` task receives this request.
    3.  The handler for the `/` endpoint is triggered.
    4.  It parses the parameters (`motor`, `angle`, `speed_ratio`).
    5.  It constructs a `MotorCommand_t` struct with the parsed data.
    6.  It pushes this struct onto the `motorCommandQueue` using `xQueueSend()`.
    7.  It immediately sends a `200 OK` response back to the macOS app.
    8.  Meanwhile, the `motorControlTask`, in its own loop, detects the new item on the queue with `xQueueReceive()`.
    9.  It reads the command, sets the target position on the `stepper_turn` object using `stepper_turn.moveTo()`, and sets the new max speed.
    10. The `motorControlTask` continues its rapid looping, calling `stepper_turn.run()` on every iteration, which generates the pulses to move the motor to its new target.

---

## Dive Deeper

Continue reading to learn about the specifics of the API and how to configure the firmware.

*   **[Firmware API Reference](Firmware-API-Reference)**
*   **[Firmware Setup & Configuration](Firmware-Setup-and-Configuration)**
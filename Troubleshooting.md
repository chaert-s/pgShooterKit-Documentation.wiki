#  Troubleshooting Guide

Encountering an issue? This guide covers some of the most common problems and their solutions.

---

### ⚠️ Connection to Camera Cannot Be Established

This issue is often caused by a timeout limitation within Canon's official camera SDK.

**Symptoms:**
*   The `pgShooterKit` software cannot find or connect to the camera.
*   The connection fails after the camera has been on and idling for a while.

**Solution Steps:**

1.  **Power Cycle the Camera:** The camera only accepts new connections for approximately 5 minutes after it's turned on. Manually turn the camera **off** and then **back on**.
2.  **Relaunch the Software:** Close and then reopen the `pgShooterKit` application.
3.  The connection should now be established.
4. As a final resort, consider the possibility that your cable connecting the camera to your Mac may be faulty.

> **💡 Pro Tip: Improve Signal Integrity**
> Long USB cables can weaken the signal. If you experience frequent disconnects, route your camera's USB cable through an **externally powered USB hub**. This boosts the signal and provides a more stable connection.

---

### 🌐 Connection to ESP32 Fails

If the main application can't communicate with the motor controller, follow these steps in order.

**Solution Steps:**

1.  **Check Your Network Configuration:**
    *   Disable the Wi-Fi on your computer.
    *   Ensure the Ethernet cable from your computer is plugged into the **same network** (e.g., the same router or switch) as the ESP32.

2.  **Check Physical Indicators:**
    *   Look at the `LAN8720` Ethernet module on your ESP32. The small LEDs should be blinking, which indicates a working network link.

3.  **Restart the ESP32 (Soft Reset):**
    *   If the `LAN8720` LEDs are not lit, press the **"EN"** button on the ESP32 board to restart it.

4.  **Restart the ESP32 (Hard Reset):**
    *   If a soft reset doesn't work, perform a hard reset by **unplugging all power** from the ESP32. Wait a few seconds, then plug it back in.

5.  **Final Resort: Check Hardware:**
    *   If all else fails, carefully inspect the soldering connections between the ESP32 and the `LAN8720` module, referencing the project schematics.

> **💡 Pro Tip: Use Static IP Addresses**
> For the most reliable connection, assign a static IP address to your ESP32 and your main computer within your router's settings. This prevents IP address changes that can break the connection.

---

### ⚙️ Motors Not Moving or Moving Incorrectly

**Symptoms:**
*   Motors do not respond to commands.
*   Motors move slowly or erratically.

**Solution:**

This is almost always a physical connection issue.

1.  **Check the Motor Controller Cables:** Carefully inspect the cables running from the ESP32 to the motor driver board.
2.  **Fasten the VGA Connector:** Ensure the VGA connector is firmly plugged in and, if applicable, the screw-in fasteners are tightened.
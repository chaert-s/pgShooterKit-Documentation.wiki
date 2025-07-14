# Additional Notes & Best Practices

To get the best results, improve performance, and ensure the longevity of your hardware, kindly follow these recommendations.

---

### 💾 1. Manage Your Storage Space

Photogrammetry is a data-intensive process. High-resolution source images are key to a great scan, but they require significant storage. An average scan will consist of about 300 final images, where each final image consists of about 8 incremental focus images.

*   **Be Aware of File Sizes:** The Canon EOS 5DS R's **50MP** sensor produces very large RAW images, often consuming **up to 70MB per image**.
*   **Plan Ahead:** A large scan with hundreds or thousands of images can easily exceed **100GB** in total size. Always check that you have sufficient free space on your hard drive before starting a capture session.

---

### 🚀 2. Improve System Performance

The capture process can be demanding on your computer's CPU, especially when processing a live feed from the camera.

*   **Turn Off Live View:** For maximum stability during a long capture sequence, it is highly recommended to **turn off the live view preview** in the software.
*   **Why?** Due to limitations in the camera's SDK, drawing the live preview is a CPU-intensive task. Disabling it frees up system resources, allowing the software to focus solely on capturing and saving images and prevents hang-ups or lags.

---

### ❤️ 3. Preserve Your Camera's Lifespan

A full photogrammetry scan can involve thousands of actuations (a single open-and-close cycle) of your camera's mirror and shutter mechanism.

*   **Enable Mirror Lockup:** To reduce mechanical wear and tear on your camera, enable the **mirror lockup** option in the `pgShooterKit` software before starting a capture.
*   **How it Works:** With mirror lockup enabled, the camera mirror flips up once at the beginning of the process and stays up, only using the shutter for each photo. This effectively halves the number of mechanical movements per shot, significantly extending the life of the delicate actuation mechanism.
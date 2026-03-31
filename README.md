# Drive Performance Monitor

A modern, web-based UI for monitoring and controlling industrial motor drives via serial connection. 

## Features
* **Live Telemetry:** Real-time monitoring of motor status, speed (RPM), current (A), terminal voltage (V), and MOSFET temperature (°C).
* **Dynamic Sparkline Charts:** Visual trend tracking for speed, current, and temperature over the last 60 seconds.
* **Simulation Mode:** Built-in capability to generate and visualize fake telemetry data without requiring physical hardware connections.
* **Drive Control:** Intuitive interface to enable/disable the drive, set speed setpoints, and send reset commands.
* **Modern UI:** Clean, dark-themed industrial interface optimized for readability and reduced eye strain.

## Screenshots

![Drive Performance Monitor Interface](assets/Screenshot_2026-03-31.jpg)
*(Note: Save your uploaded screenshot in an `assets` or `images` folder in your repository and update the file path above if necessary).*

## How to Use

This project is entirely self-contained within a single static HTML file. No build steps, servers, or external dependencies are required.

1. Clone or download this repository.
2. Open `drive_monitor.html` directly in any modern web browser (Chrome, Firefox, Edge, Safari).
3. To test the interface without hardware, check the **Simulation mode (no hardware)** box and click **Connect**.
Welcome to **OmniMow**, the ultimate cross-platform Flutter application designed to serve as a high-performance control and monitoring dashboard for autonomous, DIY robotic lawn mowers.

OmniMow bridges the gap between your mobile device and your mower's internal robotics, communicating directly with your ROS 2 (Robot Operating System) and FastAPI backends. It is custom-tailored for advanced setups utilizing RTK GNSS (Global Navigation Satellite System) and VESC (Benjamin Vedder's motor controllers).

### ⚙️ System Architecture Overview
The OmniMow ecosystem consists of several interconnected software and hardware layers:

```text
┌────────────────────────────────────────────────────────┐
│                      OmniMow App                       │
│  (Flutter Frontend: Real-time Map, Controls, Metrics)   │
└───────────┬───────────────────────────────▲────────────┘
            │                               │
            │ (FastAPI WebSocket Port 8000) │ (WebRTC Port 8889)
            ▼                               │
┌───────────────────────────────────────┐   │   ┌───────────────────────────┐
│         FastAPI Mower Backend         │   └───┤      MediaMTX / YOLO      │
│  (WebSocket server & command bridge)  │       │  (Real-time Camera Feed)  │
└───────────┬───────────────────────────┘       └─────────────▲─────────────┘
            │                                                 │
            │ (micro-ROS / ROS 2 Topics)                      │ (OpenCV Video Stream)
            ▼                                                 │
┌─────────────────────────────────────────────────────────────┴─────────────┐
│                           Robot Operating System (ROS 2)                  │
│       (GPS Navigation, Wheel Odometry, VESC Telemetry, AI Edge-Seeking)   │
└───────────────────────────────────────────────────────────────────────────┘
```

### 🌟 Key Core Features
* **Centimeter-Accurate RTK Pathing:** Projects geographic GPS latitude and longitude coordinates into localized canvas meters, rendering a real-time trail of the mower's progress directly on an interactive map.
* **Deep Telemetry Diagnostics:** Displays micro-level sensor readings, including VESC motor current (amperage), cutter RPM, power consumption (watts), BMS battery pack voltage/current/temperature, and main controller CPU load and temperature.
* **Intelligent Push Notifications:** Fires high-priority local device notifications for critical events, such as low battery alerts (<20%), loss of RTK GNSS centimeter fix, docking status changes, charging status, and when the mower gets stuck.
* **WebRTC Live Feed with YOLO:** Connects directly to the robot's WebRTC signaling gateway on port 8889, pulling an ultra-low latency live camera feed embedded with real-time YOLO object detection for visual boundary tracking.
* **In-App Fleet Manager:** Save, name, and manage a complete fleet of robotic mowers on your local network, easily hot-swapping between active IP addresses.
* **Automated Rolling Releases:** Features an in-app update engine that parses the GitHub Releases list to let users download and self-install the latest stable builds or development rolling updates automatically on Android.

---
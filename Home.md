# 📖 Welcome to the ROS 2 Mower Wiki

Welcome to the official documentation for the **ROS 2 Mower** ecosystem and the companion **Flutter Control Dashboard**. 

This wiki contains guides, hardware documentation, software architecture details, and step-by-step instructions for getting your mower and mobile app up and running.

---

## 🧭 Navigation & Quick Links

### 📱 Mobile App (Flutter)
Get the dashboard running on your smartphone or tablet:
* **[Android Installation Guide](Android-Installation)** – Download the APK and install on Android devices.
* **[iOS Installation Guide (via Sideloadly)](iOS-Installation-Sideloadly)** – Sideload the alpha app onto your iPhone using a free Apple ID.
* **[App Configuration & Settings](App-Configuration)** – Connecting to WebSocket, configuring themes, and local notification alerts.

---

### 🚜 Robot Hardware & Electronics
Information about the physical platform and embedded systems:
* **Chassis & Motors:** Upgraded Worx Landroid base powered by dual VESC speed controllers.
* **Microcontrollers:** ESP32 running micro-ROS for low-level sensor and actuator control.
* **Localization & Navigation:** RTK GNSS setup delivering centimeter-level precision.
* **Power Management:** Battery telemetry, charging circuit integration, and safety relays.

---

### 💻 Software Stack & ROS 2 Architecture
Details on the mower-side software pipeline:
* **Core Repository:** [worx-ros2-mower](https://github.com/Ragsie/worx-ros2-mower)
* **Middleware & Communication:** `rosbridge_suite` WebSockets on port `9090`.
* **Perception & Vision:** Camera feeds, WebRTC streaming, and YOLO object detection pipelines.
* **Path Planning & State Machine:** Nav2 integration, dock/undock routines, and autonomous mowing logic.

---

## 📡 Key ROS 2 Topics Overview

| Topic | Type | Description |
| :--- | :--- | :--- |
| `/odom` / `/gps/fix` | `nav_msgs/Odometry` / `sensor_msgs/NavSatFix` | Real-time position coordinates for live map tracking. |
| `/mower/status` | `std_msgs/String` | Current machine operational state (*Mowing, Docking, Stuck, Charging*). |
| `/battery_status` | `sensor_msgs/BatteryState` | Battery percentage and voltage telemetry. |
| `/rtk/status` | `std_msgs/String` | RTK fix quality and active satellite count. |
| `/mower/command` | `std_msgs/String` | Manual commands published from the mobile app (*Start, Stop, Home*). |
| `/mower/schedule` | `std_msgs/String` | Weekly timer and schedule configuration JSON payloads. |

---

## 🛠️ Contributing & Support

* **Issues & Bug Reports:** If you find a bug in the app or robot software, please open an issue in the respective GitHub repository.
* **Discussion:** Share your build progress, hardware mods, or software ideas in GitHub Discussions.
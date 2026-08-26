# 🤖 Android Installation Guide

This guide describes how to download and install the latest build of the ROS 2 Mower Dashboard on your Android device.

---

## 📋 Prerequisites
* An Android smartphone or tablet running **Android 8.0 (Oreo)** or newer.
* A stable local network connection to reach your robot mower.

---

## 🚀 Step-by-Step Installation

1. **Download the APK:**
   * Navigate to the [Releases](https://github.com/Ragsie/worx-ros2-mower/releases) page on your Android phone's browser.
   * Under the latest release, download `app-release.apk`.

2. **Allow Installation from Unknown Sources:**
   * Open your downloaded APK file.
   * If prompted with *“For your security, your phone is not allowed to install unknown apps from this source”*:
     * Tap **Settings**.
     * Toggle **Allow from this source** ON.
     * Return to the installer.

3. **Install the Application:**
   * Tap **Install** and wait for the process to complete.
   * Tap **Open** to launch the dashboard.

---

## ⚙️ Initial Configuration

1. Connect your phone to the same local Wi-Fi network as your mower.
2. Open the app and tap the **Settings** icon.
3. Enter your robot's IP address and WebSocket port (default: `9090`, e.g., `ws://192.168.1.150:9090`).
4. The status indicator in the upper right corner will change to **ONLINE** once connected.
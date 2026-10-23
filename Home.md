# 📱 OmniMow App Wiki

The **OmniMow App** is the Flutter companion app for the [OmniMow](https://github.com/Ragsie/OmniMow)
autonomous lawn mower. It runs on **Android** and **iOS** and talks directly to the mower over your
local WiFi. No cloud and no account are needed.

> 🚧 **ALPHA.** The app controls a machine with a spinning blade. Always know where the mower is when
> you press Start.

---

## What the app does

| Feature | Description |
|---------|-------------|
| **Auto-discovery** | On first launch it scans your network and finds the mower by itself |
| **Live dashboard** | Battery, mower state, mission progress, WiFi signal, rain and camera calibration, updated every 2 seconds |
| **Map** | The mower's position on its visual SLAM map, the route it has driven and the recorded lawn zones |
| **Control** | Start/pause mowing, send the mower home, and map the lawn automatically |
| **Schedule** | Weekly mowing days, start time and duration |
| **Rain delay** | How long to wait for the lawn to dry after rain |
| **Notifications** | Low battery, mower stuck, rain, camera calibration, docking, charging and mower updates |
| **Live camera** | The mower's camera with the AI detections, over WebRTC (local network or VPN) |
| **Nerd metrics** | Blade current/RPM/power, BMS voltage/current/temperature, charge cycles, CPU, RAM, SLAM position |
| **Camera calibration** | Status of the stereo calibration and a "Recalibrate" button |
| **Multiple mowers** | Save several mowers and switch between them |
| **Themes** | System, light and dark, with a "glass" (frosted) look |
| **In-app updates** | Checks GitHub releases and installs a new APK on Android |
| **Mower software updates** | Tells you about a new release of the mower software and installs it on the mower |

---

## 📚 Contents

### Getting started
1. [Installing the app](Installing-the-App): Android APK and iOS sideloading
2. [Connecting to a mower](Connecting-to-a-Mower): auto-discovery, manual setup and several mowers

### Using the app
3. [Dashboard](Dashboard): the map, the status pills and the controls
4. [Mowing and lawn mapping](Mowing-and-Lawn-Mapping): start, pause, home and automatic mapping
5. [Schedule and rain delay](Schedule-and-Rain-Delay)
6. [Camera calibration](Camera-Calibration): calibrate the stereo camera from the app
7. [Notifications](Notifications)
8. [Nerd metrics](Nerd-Metrics): every number the mower reports
9. [Settings and app updates](Settings-and-App-Updates)
10. [Mower software updates](Mower-Software-Updates): new mower versions, installed from the app
11. [Live camera](Live-Camera)

### For developers
12. [Building from source](Building-from-Source): Flutter, signing and the release pipeline
13. [App architecture](App-Architecture): code layout, data flow and the mower API the app uses

### Help
14. [Known issues](Known-Issues): what does not work yet, and what has been fixed
15. [Troubleshooting](Troubleshooting)

---

## Requirements

* An OmniMow mower with the software from the [OmniMow repository](https://github.com/Ragsie/OmniMow)
  installed and running (the `app_backend` container on **port 9000**, and `video_stream` on **port 8889**
  for the live camera).
* The phone and the mower on **the same local network**.
* Android 5.0+ (API 21) or iOS (installed by sideloading).

## Related repositories

| Repository | Contents |
|------------|----------|
| **[OmniMow_App](https://github.com/Ragsie/OmniMow_App)** | This app (public, the in-app updater checks its releases) |
| **app_test** (private) | Development of the app. Branch `realease` is the release build with the newest fixes, see [Building from source](Building-from-Source#branches-and-builds) |
| **[OmniMow](https://github.com/Ragsie/OmniMow)** | The mower software (ROS 2, Docker, AI) including the `app_backend` the app talks to |
| **[export_setup](https://github.com/Ragsie/export_setup)** | Training and export of the mower's AI model |

## Credits
Thanks to [OpenMower](https://github.com/ClemensElflein/openmower), [ROS 2](https://www.ros.org/),
[VESC](https://vesc-project.com/) and [Flutter](https://flutter.dev/).

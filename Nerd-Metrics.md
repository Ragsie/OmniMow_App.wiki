# Nerd metrics

Tap **Metrics** on the dashboard for every number the mower reports. All values come from the mower's
status message (WebSocket `/ws`, every 2 seconds).

## Cutter motor

| Value | Source (status JSON) |
|-------|----------------------|
| Blade on/off | `cutter_status == 1` or `mission.blade_on` |
| Current (A) | `power_consumption.cutter_motor_current_ampere` |
| Speed (RPM) | `cutter_rpm` |
| Power (W) | `power_consumption.cutter_motor_power_watts` (battery voltage × blade current) |

A load bar shows the blade current against 15 A (full bar = 15 A or more).

## Battery (BMS)

| Value | Source |
|-------|--------|
| Battery voltage (V) | `battery.voltage` |
| Battery current (A) | `battery.current` (positive while charging) |
| Battery temperature (°C) | `battery.temperature_celsius` |

## Position

| Value | Source |
|-------|--------|
| Robot on the map | `map.robot` (x, y in metres) |
| Charging station | `map.dock` (where the mower saved it, "Not saved yet" until it has docked or left the dock once), and its distance and direction from the robot (`map.dock_from_robot`: e.g. "3.4 m, 72° left") |

## Statistics

| Value | Source |
|-------|--------|
| Total distance (km) | `statistics.total_distance_km` |
| Total operating time | `statistics.total_runtime_hours` |
| Charge cycles | `battery.charge_cycles` |

## System

| Value | Source |
|-------|--------|
| Main controller CPU load | `system.cpu_load_pct` and `system.cpu_temp_celsius` |
| Memory (RAM) | `system.memory.used_mb` / `total_mb` / `used_pct` |
| Stereo camera calibration | `GET /api/calibration` (see [Camera calibration](Camera-Calibration)) |
| Localization (visual SLAM) | Position `x`/`y` on the map (`mission.pose`) and the number of lawn zones, or "No position on the map yet" |
| Wi-Fi signal strength | `system.wifi.percentage` (the mower's WiFi) |
| Rain sensor / delay | `system.rain_detected` and the app's rain delay countdown |

For the full status message, see [App architecture](App-Architecture#status-message).

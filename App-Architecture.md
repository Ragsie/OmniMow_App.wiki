# App architecture

## Code layout

```
lib/
├── main.dart                      # App start, themes, the dashboard (map, pills, controls, dialogs)
├── services/
│   ├── ros_service.dart           # RosService: connection, telemetry, commands, app state (ChangeNotifier)
│   ├── notification_service.dart  # Local notifications (flutter_local_notifications)
│   ├── update_service.dart        # In-app updates from GitHub releases
│   └── live_feed.dart             # LiveFeedScreen: WebRTC camera view
├── screens/
│   ├── connection_screen.dart     # Onboarding/auto-discovery and the Fleet Connection Manager
│   ├── schedule_screen.dart       # Weekly schedule
│   ├── settings_screen.dart       # Settings
│   └── nerd_metrics_screen.dart   # Nerd metrics
└── widgets/
    ├── mower_map_painter.dart     # CustomPainter for the SLAM map
    ├── glass_card.dart            # Frosted glass card (BackdropFilter)
    ├── about_credits_dialog.dart  # About & acknowledgements
    └── mower_update_dialog.dart   # Mower software update dialog (version, release notes, install)
```

Main packages: `web_socket_channel`, `http`, `provider`, `shared_preferences`, `flutter_webrtc`,
`flutter_local_notifications`, `package_info_plus`, `path_provider`, `open_filex`, `url_launcher`.

## Data flow

```
   Mower (app_backend, port 9000)                         App
 ┌──────────────────────────────┐   status JSON every 2 s  ┌──────────────────────────────────────────┐
 │ WebSocket /ws                │ ───────────────────────▶ │ RosService._handleIncomingMessage()      │
 │                              │                          │   → fields (battery, mission, pose, …)   │
 │ GET /api/calibration         │ ◀── poll every 5 s ───── │   → notifications                        │
 │ GET /api/zones               │ ◀── on connect / DONE ── │   → notifyListeners()                    │
 │                              │                          │          │ provider                      │
 │ POST /api/mowing/...         │ ◀── buttons ──────────── │          ▼                               │
 │ POST /api/zones/auto_map     │                          │ Dashboard, metrics, … rebuild            │
 │ POST /api/schedule/...       │                          └──────────────────────────────────────────┘
 │ POST /api/calibration/restart│
 └──────────────────────────────┘
```

* **`RosService`** is one global `ChangeNotifier` (`rosService`), provided to the widget tree with
  `provider`. Every screen reads its state from it.
* **Commands go over REST**, so the app gets the mower's answer (`message`) and shows it in a snackbar.
  `sendCommand()` can also send `{"command": "start" | "stop" | "home" | "auto_map"}` over the WebSocket,
  but the UI uses the REST calls.
* **Timeouts:** WebSocket handshake 10 s, commands 15 s, zones 10 s, calibration poll 4 s.
* **Reconnect:** when the handshake fails or the WebSocket drops, `RosService._scheduleReconnect()`
  retries the same mower after 2, 4, 8 and 16 s, then every 30 s. `disconnect()` or connecting to another
  mower stops the retries.
* **Notifications** are initialized in `main()` (`await notificationService.init()`) before `runApp()`,
  for Android and iOS.

## Mower API used by the app

All on `http://<mower-ip>:9000` (the mower's `app_backend`, FastAPI):

| Method | Path | Used for |
|--------|------|----------|
| WS | `/ws` | Live status |
| GET | `/openapi.json` | Auto-discovery (checks the title contains "omnimow") |
| GET | `/api/calibration` | Calibration state |
| POST | `/api/calibration/restart` | Recalibrate |
| GET | `/api/zones` | Lawn zones for the map |
| POST | `/api/zones/auto_map` | Map lawn |
| POST | `/api/mowing/start`, `/stop`, `/return_home` | Mowing controls |
| POST | `/api/schedule` | Save the schedule |
| POST | `/api/schedule/rain_delay` | Rain delay |
| POST | `/api/schedule/skip_delay` | Skip the rain delay |
| POST | `/api/software/update` | Install the newest mower software release |
| POST | `/api/software/check` | Let the mower look for a new release now |

Plus `ws://<mower-ip>:8889/webrtc`, the signaling WebSocket of the mower's `video_stream` service, for
the [live camera](Live-Camera) (WebRTC; the app's offer has a receive-only video transceiver).

The full mower API is in the mower wiki: [App and API](https://github.com/Ragsie/OmniMow/wiki/App-and-API).

## Status message

What the app reads from the WebSocket (fields it does not use are left out):

```json
{
  "battery":  { "voltage": 25.1, "percentage": 87.0, "current": -1.2,
                "temperature_celsius": 24.5, "charge_cycles": 12 },
  "state": 1,
  "mission":  { "state": "MOWING", "active": true, "message": "...", "progress_pct": 42.0,
                "blade_on": true, "hazard": false, "pose": [3.21, -1.05, 1.571] },
  "cutter_status": 1,
  "cutter_rpm": 3100,
  "power_consumption": { "drive_motors_current_ampere": 2.1, "cutter_motor_current_ampere": 4.3,
                         "cutter_motor_power_watts": 107.9 },
  "map":      { "frame": "map", "robot": [3.21, -1.05, 1.571], "dock": [0.0, 0.0, 0.0],
                "dock_from_robot": { "distance_m": 3.38, "bearing_rad": 1.254 } },
  "statistics": { "total_distance_km": 12.4, "total_runtime_hours": 31.5 },
  "system":   { "cpu_temp_celsius": 51.0, "cpu_load_pct": 38.5,
                "memory": { "used_mb": 3120, "total_mb": 7680, "used_pct": 40.6 },
                "wifi": { "dbm": -58, "percentage": 82, "interface": "wlan0" },
                "rain_detected": false },
  "calibration": { "state": "done", "samples": 30, "needed": 30, "message": "...",
                   "result": { "rms_stereo": 0.42, "baseline": 0.0601, "focal_px": 412.0 } },
  "software_update": { "state": "available", "available": true, "installed": "v1.1.0",
                       "latest": "v1.2.0", "name": "OmniMow v1.2.0", "notes": "...",
                       "message": "Version v1.2.0 can be installed" }
}
```
(Example values.) `mission.pose` is `[x, y, yaw]` in metres/radians on the SLAM map, with the charging
station at the origin, or `null` before the mower has a position. A message with `command_result` is the
answer to a WebSocket command and is only logged.

## Stored on the phone (`shared_preferences`)

| Key | Contents |
|-----|----------|
| `mower_list` | Saved mowers, `name\|ip` |
| `robot_ip` | The mower used last |
| `theme_mode` | 0 = system, 1 = light, 2 = dark |
| `notif_battery`, `notif_calibration`, `notif_docking`, `notif_charging`, `notif_stuck`, `notif_rain`, `notif_software` | Alert switches |
| `software_notified_version` | The mower release the app last notified about (one notification per release) |
| `rain_delay_minutes` | Rain delay |
| `rain_stopped_at` | When the app last saw the rain stop (its own countdown, used when the mower does not send `system.rain_delay`) |

## Adding a new value from the mower

1. Add it to the status in the mower's `app_backend/backend_node.py` (`build_status()`).
2. Add a field to `RosService` and read it in `_handleIncomingMessage()`.
3. Show it in a screen (`context.watch<RosService>()` or `rosService.<field>`).

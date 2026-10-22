# Known issues

Things in the current app (and its README) that do not match what the code or the mower actually does.
Each entry says where the problem is and how it could be fixed.

## Notifications are never initialized
**Where:** `lib/services/notification_service.dart`, `lib/main.dart`
`NotificationService.init()` initializes `flutter_local_notifications` and asks for permission on
Android 13+, but nothing calls it. The alerts are then shown on an uninitialized plugin, so they
probably never appear.
**Fix:** add `await notificationService.init();` in `main()` before `runApp()`.

## No notifications on iOS
**Where:** `lib/services/notification_service.dart`
Only `AndroidInitializationSettings` and `AndroidNotificationDetails` are set. iOS needs
`DarwinInitializationSettings` and `DarwinNotificationDetails` too.

## The in-app updater checks the wrong repository
**Where:** `lib/services/update_service.dart`
`repoName = "app_test"`, so the app looks for releases in `Ragsie/app_test` instead of
`Ragsie/OmniMow_App`, where CI publishes them. The update check fails ("API Error (404). Is the repo name
correct?") or finds the wrong releases.
**Fix:** `static const String repoName = "OmniMow_App";`

## The live camera has nothing to connect to
**Where:** `lib/services/live_feed.dart`
The app connects to `ws://<mower-ip>:8889/webrtc`, but the mower's Docker stack has no service on port
8889, so the screen stays black. See [Live camera](Live-Camera) for what a mower-side service would need.

## A saved schedule sends hand-started missions home
**Where:** the mower's `app_backend/backend_node.py` (`check_schedule_timer`), together with
`RosService.saveSchedule()`
Once a schedule has been saved, the mower sends **any** running mission home within about 10 seconds when
the time is outside a schedule slot, including one started with **▶** or **Map lawn**. The app always
saves the schedule with `"enabled": true` and has no way to turn it off; even with no days selected, the
schedule is enabled with no slots.
**Possible fixes:** an on/off switch for the schedule in the app (send `"enabled": false`), and/or have
the mower only send home missions that the schedule itself started.

## The schedule screen does not show the saved schedule
**Where:** `lib/screens/schedule_screen.dart`
It always opens with its defaults (09:00, Mon/Wed/Fri, 4 hours). It never reads `GET /api/schedule`.

## Rain delay defaults differ
The mower's default drying time is 2 hours (7,200 s), the app's slider starts at 15 minutes, and the app
counts down its own timer from the moment it saw the rain stop. The mower only gets the app's value when
you move the slider. Until then the app's banner and the mower's own timer can disagree.

## The calibration dialog says "10 x 7 squares"
**Where:** `_showCalibrationDialog()` in `lib/main.dart`
The board has 10 × 7 **inner corners**, which is 11 × 8 squares.

## Auto-discovery only scans /24 networks
**Where:** `lib/screens/connection_screen.dart`
Only the last part of the address (`.1`-`.254`) is scanned. On a larger network (e.g. `10.0.0.0/16`) the
mower may not be found; add it by hand. Every `172.x` address counts as private, not only
`172.16`-`172.31`.

## The app does not reconnect by itself
When the WebSocket drops (WiFi lost, mower restarted), the app stays disconnected until you connect
again from **Settings → Manage Mowers** or restart the app.

## The README is out of date
| README says | Actually |
|-------------|----------|
| Auto-discovery scans "FastAPI port 8000" | Port **9000** (8000 is rosbridge) |
| "Pulsing GPS beacon", "centimeter-accurate RTK-GPS", "Loss of RTK fix" alert | OmniMow has no GPS. The position comes from visual SLAM, and there is no RTK alert |
| Telemetry "every second" | Every **2 seconds** |
| Links to `INSTALL.md`, `omnimow_full_navimow_overhaul-v10.md`, `all_code_english_consolidated-v12.md` | These files are not in the repository |
| "Latest release" badge for `Ragsie/OmniMow` | The app's releases are in `Ragsie/OmniMow_App` |
| CI badge URL ends in `badge.badge.svg` | Should be `badge.svg` |
| "OpenMow" robotic backend | The backend is OmniMow's own `app_backend` |

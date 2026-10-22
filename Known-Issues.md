# Known issues

Things in the current app (and its README) that do not match what the code or the mower actually does.
Each entry says where the problem is and how it could be fixed.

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

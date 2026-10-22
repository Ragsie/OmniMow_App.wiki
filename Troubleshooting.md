# Troubleshooting

## Cannot connect

**Auto-discovery finds no mower**
* The phone and the mower must be on the same network (not the guest WiFi, no VPN on the phone).
* The mower's software must be running. On the mower:
  ```bash
  docker compose -f ~/omnimow/system_setup/docker-compose.yml ps     # app_backend must be "running"
  curl http://localhost:9000/openapi.json | head -c 200              # must contain "OmniMow API Gateway"
  ```
* Larger networks than /24 are not scanned completely. Add the mower by hand (see
  [Known issues](Known-Issues#auto-discovery-only-scans-24-networks)).
* iOS: allow **Local Network** access for OmniMow (Settings → Privacy & Security → Local Network).

**The connection fails or drops**
* Open **Settings → Manage Mowers**. The error under the mower tells you why (timeout, connection
  refused, …).
* Test from a PC on the same network: open `http://<mower-ip>:9000/docs` in a browser.
* The mower's IP changed: give it a fixed IP in your router, delete the old entry and add it again.
* After WiFi loss or a mower restart, tap **Connect** again (the app does not reconnect by itself).

## Buttons do nothing / "Could not reach the mower"

The message at the bottom of the screen is the mower's answer:

| Message | Meaning |
|---------|---------|
| `Not connected to a mower` | Connect first |
| `Could not reach the mower: …` | No network connection to port 9000 |
| `Mower answered 500` (or another code) | Error in `app_backend`. See its log: `docker compose ... logs app_backend` |
| `/omnimow/start_mowing not available` | `mowing_control` is not running on the mower |
| `No map position yet - is slam/localization running?` | The mower has no position on its map yet (SLAM/localization) |
| `Mission already running (...)` | A mission is already running |

## The mission stops by itself and the mower goes home

A schedule is saved and the time is outside its slots. See
[Known issues](Known-Issues#a-saved-schedule-sends-hand-started-missions-home).

## The map is empty

* **No mower dot:** the mower has no position yet (`mission.pose` is `null`). Check SLAM and localization
  on the mower; see "Localization (Visual SLAM)" in [Nerd metrics](Nerd-Metrics).
* **No zones:** none have been recorded yet; use [Map lawn](Mowing-and-Lawn-Mapping). Disabled zones are
  not drawn.
* **No route:** the route is only kept while the app is open and starts empty every time.

## The calibration pill says "Calibration unknown"

The app gets no answer from `GET /api/calibration`. Check the connection and `app_backend`.

## No notifications

See [Known issues](Known-Issues#notifications-are-never-initialized). Also check that the alert is turned
on in **Settings → Push Notifications** and allowed in the phone's settings, and remember that
notifications only arrive while the app is running and connected.

## Updates

| Problem | Fix |
|---------|-----|
| "API Error (404). Is the repo name correct?" | The updater checks the wrong repository. See [Known issues](Known-Issues#the-in-app-updater-checks-the-wrong-repository). Install the new APK by hand from the releases page |
| "App not installed" when updating | The new APK is signed with a different key. Uninstall and reinstall (saved mowers are lost) |
| Android blocks the install | Allow "Install unknown apps" for OmniMow (or your browser) |
| iOS app stops opening after 7 days | Free Apple ID: re-sign it with Sideloadly/AltStore |

## Live camera is black

The mower has no camera stream service yet. See [Live camera](Live-Camera).

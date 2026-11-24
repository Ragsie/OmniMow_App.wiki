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
* After WiFi loss or a mower restart, the app reconnects by itself (after 2, 4, 8, 16 s, then every
  30 s). To try right away, tap **Connect**. Older builds do not reconnect by themselves.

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

A mission the schedule started is sent home when its slot ends (its progress is kept). On older mower
software every mission was sent home outside the slots, also one you started yourself: see
[Known issues](Known-Issues#fixed-in-the-mower-software).

## The map is empty

* **No mower dot:** the mower has no position yet (`mission.pose` is `null`). Check SLAM and localization
  on the mower; see "Localization (Visual SLAM)" in [Nerd metrics](Nerd-Metrics).
* **No zones:** none have been recorded yet; use [Map lawn](Mowing-and-Lawn-Mapping). Disabled zones are
  not drawn.
* **No route:** the route is only kept while the app is open and starts empty every time.

## The calibration pill says "Calibration unknown"

The app gets no answer from `GET /api/calibration`. Check the connection and `app_backend`.

## No notifications

* Check that the alert is turned on in **Settings → Push Notifications** and that notifications are
  allowed for OmniMow in the phone's settings.
* Notifications only arrive while the app is running and connected to the mower.
* Builds from before 2026-10-22 show no notifications at all (see
  [Known issues](Known-Issues#fixed-in-the-releases-since-2026-10-22)).
* **Docking Updates** and **Charging Status** only appear with an app build from 2026-10-28 or
  newer: older builds waited for mower states the mower never sends.

## Updates

| Problem | Fix |
|---------|-----|
| "API Error (404). Is the repo name correct?" | The updater cannot read the releases of the repository it checks (shown in "Checking for updates in ..."): a private repository, or an old build that checked another repository. Install the new APK by hand from the releases page |
| "OmniMow is up to date!" although there is a new build | The app only checks the repository it was built in (shown in "Checking for updates in ..."), so a release in another repository is not offered. See [Settings and app updates](Settings-and-App-Updates#builds-from-another-repository) |
| "App not installed" when updating | The new APK is signed with a different key than the installed app (e.g. a build of your own). Uninstall and reinstall (saved mowers are lost). The releases are all signed with the same key |
| Android blocks the install | Allow "Install unknown apps" for OmniMow (or your browser) |
| iOS app stops opening after 7 days | Free Apple ID: re-sign it with Sideloadly/AltStore |

## Mower software updates

| Problem | Fix |
|---------|-----|
| No "Mower update available" although there is a new release | The mower checks every hour: tap **Check now** in **Settings → Mower Software**. The release must be published (not a draft or pre-release) in the mower repository, and the app must be connected |
| "Mower Software: Unknown" | The mower software is too old for updates from the app, or it has not checked yet. Update the mower once by hand (mower wiki: Installation → Updating the software) |
| "The mower is busy - stop it or wait until it is docked" | The update is refused while the mower mows or drives |
| "Could not check for updates" | The mower has no internet, there is no release yet, or the repository is private without a GitHub token on the mower |
| "Mower update failed" | The dialog shows the reason. Details on the mower: `/var/log/omnimow-update.log`. See the mower wiki: Troubleshooting → Software updates |
| The app loses the connection during the update | Expected: the mower restarts its services at the end. The app reconnects by itself |

## Live camera is black

| Check | How |
|-------|-----|
| Same network | The stream only works on the mower's local network or over a VPN (the mower has no STUN/TURN server) |
| `video_stream` runs on the mower | `docker compose -f ~/omnimow/system_setup/docker-compose.yml ps video_stream`, and its log: `... logs -f video_stream` should say `App connected from <phone-ip>` and `WebRTC connection to <phone-ip>: connected` |
| The app build asks for video | The log says `Offer from ... has no video section`: the app is from before 2026-10-22. Update the app |
| Port 8889 reachable | From a PC on the same network: `curl -i http://<mower-ip>:8889/webrtc` should answer (a WebSocket error is fine; "connection refused" is not) |
| A camera image exists | **"No camera image"** in the video: `stereo_vision` is down or waiting for its [calibration](Camera-Calibration) |
| Boxes missing | `depth_fusion` is not running or has no model, or the overlay is off (`OMNIMOW_STREAM_OVERLAY=false`) |

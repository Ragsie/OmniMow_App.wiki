# Known issues

Things in the app that do not match what the code or the mower actually does, with where the problem
is and how it could be fixed. Fixed issues are listed at the bottom.

## Live video only on the local network
The mower's `video_stream` uses no STUN or TURN server, so the [live camera](Live-Camera) only works on
the same network as the mower or over a VPN. Watching from outside would need a TURN server (and its
address in both the mower's and the app's WebRTC configuration).

## Auto-discovery only scans /24 networks
**Where:** `lib/screens/connection_screen.dart`
Only the last part of the address (`.1`-`.254`) is scanned. On a larger network (e.g. `10.0.0.0/16`) the
mower may not be found; add it by hand. Every `172.x` address counts as private, not only
`172.16`-`172.31`. The scan also stops after 5 seconds, so with several networks on the phone not
every address may be checked.

---

## Fixed since `v1.0.0-2`

| Issue | Fix |
|-------|-----|
| **The schedule screen did not show the saved schedule** | It opens with the schedule saved on the mower (`system.schedule` in the status), can switch the schedule off, and shows the mower's answer when saving. Before, it always started at 09:00, Mon/Wed/Fri, 4 hours and overwrote the mower's schedule |
| **Rain delay defaults differed** | The banner follows the mower's own drying timer (`system.rain_delay`). With mower software that sends the drying time (`duration_seconds`), the slider shows the mower's value. The slider sends its value once, when you let go |
| **Docking Updates and Charging Status never appeared** | They waited for mower states 2 and 3, which the drive ESP32 never sends; they now use the mission state (`RETURNING`, `CHARGING`) |
| **The README was out of date** | Working CI and release badges, port 9000 (not 8000), no GPS/RTK, links to the wikis instead of files that do not exist |
| **Builds from a fork checked `Ragsie/OmniMow_App` for updates** | The app checks the releases of the repository it was built in (`UPDATE_REPO`, see [Building from source](Building-from-Source#update-repository)) |
| **A build without the signing key could not update the app** | Without the keystore, CI signed the APK with a new debug key each time, which Android refuses as an update. CI now stops without the keystore and checks every APK against the release certificate |
| **The map always drew the dock at (0, 0)** | The map draws the charging station where the mower saved it (`map.dock`), and Nerd Metrics shows its distance and direction from the robot. Needs mower software that sends `map` |

## Fixed in the mower software

Fixed on the mower side: needs an OmniMow release from 2026-10-28 or newer on the mower.

| Issue | Fix |
|-------|-----|
| **A saved schedule sent hand-started missions home** | When a slot ends, only a mission the schedule started itself is sent home. One started with **▶** or **Map lawn** keeps running |
| **Total distance stayed at 0 km** | `app_backend` counted the distance from `/odom`, which nothing publishes; it now uses `/fusion/odom` |
| **Stop did not stop the mower while it docked** | Stop (`POST /api/mowing/stop`, **⏸** while a mission runs) now also stops docking and undocking |
| **Home could not be stopped from the app** | While the mower drives home on its own, the status says the mission is active, so the app shows **⏸** and can stop it; Start is refused until then |
| **The blade kept running without AI vision** | Without AI vision (no `/vision/hazard` for 3 s) the blade stays off and the mower waits |

## Fixed in the releases since 2026-10-22

From `v1.0.0-2`. Older builds still have these issues.

| Issue | Fix |
|-------|-----|
| **Live camera stayed black** | The app now adds a receive-only video transceiver before its offer, and the mower has the new `video_stream` service on port 8889 (2026-10-22) |
| **Notifications never appeared** | `notificationService.init()` is called in `main()` before `runApp()`, so the plugin is initialized and permission is requested |
| **No notifications on iOS** | iOS settings (`DarwinInitializationSettings`, `DarwinNotificationDetails`) added; alerts also show while the app is in the foreground |
| **The updater checked another repository than the one the releases are in** | `OmniMow_App` builds its own releases, and the updater checks them |
| **Calibration dialog said "10 x 7 squares"** | Now "11 x 8 squares of 25 mm, i.e. 10 x 7 inner corners" |
| **No automatic reconnect** | The app retries the current mower after 2, 4, 8 and 16 s, then every 30 s |

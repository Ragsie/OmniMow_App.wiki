# Settings and app updates

Open **Settings** with the ⚙️ icon on the dashboard. All settings are stored on the phone.

| Section | Setting | Description |
|---------|---------|-------------|
| **Fleet Connection** | Manage Mowers | Opens the Fleet Connection Manager: connect, scan, add and delete mowers. See [Connecting to a mower](Connecting-to-a-Mower) |
| **Theme Settings** | System Default / Light Mode / Dark Mode | System follows the phone's setting |
| **Push Notifications** | Seven alert switches | See [Notifications](Notifications) |
| **Rain Sensor Settings** | Rain delay slider (0-120 min) | Drying time after rain, saved on the mower (sent when you let go of the slider). See [Schedule and rain delay](Schedule-and-Rain-Delay) |
| **Updates & About** | Check for App Updates | Checks GitHub for a newer app version right away |
| | Mower Software | The mower's software version. Tap it to see a new release and install it on the mower. See [Mower software updates](Mower-Software-Updates) |
| | About & Credits | Credits and a donation link |

## App updates

This section is about updating **the app**. Updating **the mower** is described in
[Mower software updates](Mower-Software-Updates).

The app checks for a new version **by itself** when the dashboard (or, with saved mowers, the connection
screen) opens, and when you tap **Check for App Updates**.

How it works:
1. It reads the list of GitHub releases of the repository the app was built in
   (`/repos/<owner>/<repo>/releases`, shown as "Checking for updates in <owner>/<repo>...") and takes
   the **newest release**.
2. It reads the version and build number from the release tag (`v1.0.0-8` → version 1.0.0, build 8),
   or from the release name if the tag has no numbers.
3. It compares them with the installed app: first the version, then the build number.
4. If the release is newer, it shows **"New Update Available"** with the release notes:
   * **Android:** **Update Now** downloads the release's `.apk` and opens Android's installer. Allow
     installing from OmniMow the first time.
   * **iOS:** **Open Release** opens the releases page in the browser, so you can download the new zip
     and sideload it.

When you check by hand, the app also shows "Local: v… (build) | GitHub: v… (build)" and "OmniMow is up to
date!" if there is nothing new.

> The repository is the one the build was made in (`UPDATE_REPO`, see
> [Building from source](Building-from-Source#update-repository)): `Ragsie/OmniMow_App` for the official
> builds, the fork for a build from a fork. Builds made without it check `Ragsie/OmniMow_App`.

### Builds from another repository

Each repository numbers its builds itself (the build number is the workflow run number), and Android does
not install a lower build number over a higher one. To go from a build of another repository (e.g. a
fork's `v1.0.0-9`) to an official build with a lower number (e.g. `v1.0.0-3`), uninstall the app first;
the saved mowers are lost. The installed build only offers updates from the repository it was built in.

# Settings and app updates

Open **Settings** with the ⚙️ icon on the dashboard. All settings are stored on the phone.

| Section | Setting | Description |
|---------|---------|-------------|
| **Fleet Connection** | Manage Mowers | Opens the Fleet Connection Manager: connect, scan, add and delete mowers. See [Connecting to a mower](Connecting-to-a-Mower) |
| **Theme Settings** | System Default / Light Mode / Dark Mode | System follows the phone's setting |
| **Push Notifications** | Seven alert switches | See [Notifications](Notifications) |
| **Rain Sensor Settings** | Rain delay slider (0-120 min) | Drying time after rain. Also sent to the mower. See [Schedule and rain delay](Schedule-and-Rain-Delay) |
| **Updates & About** | Check for App Updates | Checks GitHub for a newer app version right away |
| | Mower Software | The mower's software version. Tap it to see a new release and install it on the mower. See [Mower software updates](Mower-Software-Updates) |
| | Om & Anerkendelser (About & Acknowledgements) | Credits and a donation link |

## App updates

This section is about updating **the app**. Updating **the mower** is described in
[Mower software updates](Mower-Software-Updates).

The app checks for a new version **by itself** when the dashboard (or, with saved mowers, the connection
screen) opens, and when you tap **Check for App Updates**.

How it works:
1. It reads the list of GitHub releases of the app repository (`/repos/<owner>/<repo>/releases`) and takes
   the **newest release**, including the rolling `latest` build.
2. It reads the version and build number from the release tag, or for the rolling build from the
   release name (`OmniMow Latest Build (v1.0.0-64)` → version 1.0.0, build 64).
3. It compares them with the installed app: first the version, then the build number.
4. If the release is newer, it shows **"New Update Available"** with the release notes:
   * **Android:** **Update Now** downloads the release's `.apk` and opens Android's installer. Allow
     installing from OmniMow the first time.
   * **iOS:** **Open Release** opens the releases page in the browser, so you can download the new zip
     and sideload it.

When you check by hand, the app also shows "Local: v… (build) | GitHub: v… (build)" and "OmniMow is up to
date!" if there is nothing new.

> The repository the updater checks is set in `lib/services/update_service.dart` (`repoOwner`,
> `repoName`) and is `Ragsie/OmniMow_App`. A new version is only found if its release (with the `.apk`)
> is published there. See [Known issues](Known-Issues#release-builds-and-the-updater-use-different-repositories).

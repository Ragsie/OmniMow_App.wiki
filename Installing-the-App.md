# Installing the app

The app is not in Google Play or the App Store. It is published on the
[GitHub releases page](https://github.com/Ragsie/OmniMow_App/releases) of the app repository. Every build
of `main` is published there as its own release (`v<version>-<build>`), and older releases stay, so you
can go back to one; see [Building from source](Building-from-Source#builds).

| Release | Tag | Files |
|---------|-----|-------|
| **Build of `main`** (every push, or a manual run) | `v<version>-<build>`, e.g. `v1.0.0-2` | `OmniMow-v<version>-<build>.apk`, `OmniMow-v<version>-<build>-ios-unsigned.zip` |
| **Stable release**, built from a version tag | `v1.2.3` | `OmniMow-v<version>-<build>.apk`, `OmniMow-v<version>-<build>-ios-unsigned.zip` |

## Android

1. On the phone, open the [releases page](https://github.com/Ragsie/OmniMow_App/releases) and download the
   `.apk` of the newest release (`OmniMow-v<version>-<build>.apk`).
2. Open the downloaded file. Android asks you to allow installing apps from your browser or file
   manager ("Install unknown apps"). Allow it for that app only.
3. Install, and open **OmniMow**.
4. Allow **notifications** when asked (Android 13+). Without that permission you get no alerts.

Later updates can be installed from inside the app (see
[Settings and app updates](Settings-and-App-Updates)). The app has the
`REQUEST_INSTALL_PACKAGES` permission for that.

> If an update fails with "App not installed", the new APK was signed with a different key than the one
> on your phone (e.g. a debug-signed build from your own computer after a release). Uninstall the app and install
> the new APK. Saved mowers and settings are lost when you uninstall.

## iOS

The iOS build is **unsigned** (built with `--no-codesign`), so it has to be sideloaded with your own
Apple ID, for example with [Sideloadly](https://sideloadly.io/) or [AltStore](https://altstore.io/):

1. Download `OmniMow-v<version>-<build>-ios-unsigned.zip` of the newest release from the releases page.
2. Rename it to `OmniMow.ipa` (the zip already contains the `Payload/Runner.app` folder an `.ipa` needs).
3. Open it in Sideloadly (or AltStore), sign in with your Apple ID and install it on your iPhone.
4. On the iPhone: **Settings → General → VPN & Device Management** → trust your developer certificate.

With a free Apple ID the app must be re-signed every 7 days. Sideloadly/AltStore can do that for you.

> On iOS the app's update check opens the releases page in the browser instead of installing an update.
> Allow notifications when iOS asks on first start.

## Build it yourself

See [Building from source](Building-from-Source).

## Next step

[Connect to a mower](Connecting-to-a-Mower).

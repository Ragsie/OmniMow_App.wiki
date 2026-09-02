To ensure OmniMow is accessible to all developers and DIY hardware builders, the application is packaged and distributed via GitHub Actions in two formats: a signed **Android APK** and an unsigned **iOS ZIP archive** designed for sideloading.

### 🤖 Android Installation Guide

#### Option A: Automatic In-App Update (Recommended)
1. Launch the **OmniMow** application on your Android device.
2. If a new update has been compiled and pushed to GitHub, a prompt will automatically appear at startup asking if you want to update.
3. Tap **"Update Now"**. The app will securely download the APK package to its temporary cache directory and launch the installation package installer.
4. *Note: You can also manually trigger this check by navigating to **Settings** and tapping **"Search for updates now"**.*

#### Option B: Manual Installation
1. Navigate to the **OmniMow** GitHub repository in your mobile browser.
2. Tap on the latest release (or the **Latest Development Build** rolling release).
3. Under the **Assets** section, download the `.apk` file (e.g., `OmniMow-latest-android.apk`).
4. Once downloaded, tap on the file to install it. If prompted by Android, grant permission to your browser or file manager to "Install apps from unknown sources".

#### ⚠️ Troubleshooting: "App Not Installed" (Signature Conflict)
If the installation fails with an "App not installed" or "Package conflict" error:
* **The Cause:** You likely have an existing version of the app installed on your phone that was compiled and installed directly from your computer (debug key), which conflicts with the release keystore signature generated on the GitHub Actions build server.
* **The Solution:** Completely **uninstall** the existing OmniMow application from your Android phone, download the release APK manually from GitHub, and install it fresh. All future automatic in-app updates will work seamlessly after this!

---

### 🍏 iOS Sideloading Guide (via Sideloadly)
Because Apple restricts sideloading without a paid Developer Account ($99/year), we distribute an unsigned iOS Bundle wrapped inside a Payload `.zip` file. Sideloadly automates signing this app locally using your free, personal Apple ID.

#### Prerequisites
* A Windows or macOS computer.
* Your iPhone connected via USB.
* **Sideloadly** installed on your computer (Download from [sideloadly.io](https://sideloadly.io/)).
* iTunes and iCloud installed (if you are on Windows).

#### Sideloading Steps
1. Navigate to the latest **OmniMow** GitHub Release and download the unsigned iOS ZIP file: `OmniMow-latest-ios-unsigned.zip` (do not extract it).
2. Connect your iPhone to your computer using a USB-to-Lightning/USB-C cable. Ensure you tap **"Trust this Computer"** on your iPhone screen and enter your passcode.
3. Open **Sideloadly** on your computer.
4. Sideloadly will automatically detect your connected iPhone under the **"Device"** dropdown.
5. In Sideloadly, enter your **Apple ID** (email address) in the corresponding field. (This is required so Sideloadly can request a free, temporary developer certificate from Apple to sign the app for your specific device).
6. Click on the large **"IPA"** icon box on the left, or drag-and-drop the downloaded `OmniMow-latest-ios-unsigned.zip` file directly into Sideloadly.
7. Click the **"Start"** button. If prompted, enter your Apple ID password (and 2-factor authentication code).
8. Sideloadly will sign the bundle, upload it, and install it on your iPhone. The process is complete when the progress bar reads **"Done."**

#### 🔒 Critical iOS Setup (First-time users)
Before you can open the newly sideloaded app on your iPhone, you must trust your developer certificate and enable iOS Developer Mode:

1. **Trust the Certificate:**
   * On your iPhone, go to **Settings > General > VPN & Device Management**.
   * Under "Developer App", tap on your Apple ID email address.
   * Tap **"Trust [your email address]"** and confirm.
2. **Enable iOS Developer Mode (iOS 16+):**
   * Go to **Settings > Privacy & Security**.
   * Scroll to the very bottom and tap **"Developer Mode"**.
   * Toggle the switch to **On**.
   * Restart your iPhone when prompted.
   * After the restart, tap **"Turn On"** and enter your device passcode to confirm.

---
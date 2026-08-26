# 🍏 iOS Installation Guide (via Sideloadly)

Because the app is in active alpha development and not distributed through Apple's App Store, you can sideload it directly onto your iPhone or iPad using **Sideloadly** with a free Apple ID.

---

## 📋 Prerequisites
* A PC running **Windows 10/11** or a **Mac**.
* A Lightning/USB-C cable to connect your iPhone to your computer.
* [Sideloadly](https://sideloadly.io/) installed on your computer.
* An active, standard Apple ID (no paid developer account required).

---

## 🚀 Step-by-Step Installation

1. **Download the iOS Package:**
   * Go to the [Releases](https://github.com/Ragsie/worx-ros2-mower/releases) section.
   * Download the latest `ios-app.zip` (or `.ipa` package).

2. **Open Sideloadly & Connect Device:**
   * Connect your iPhone to your PC/Mac via cable.
   * Open Sideloadly and verify your device appears in the **Device** dropdown.

3. **Load the Application:**
   * Drag and drop the downloaded app file directly into the **IPA** box in Sideloadly.
   * In the **Apple ID** field, type your regular Apple ID email address.

4. **Start the Signing Process:**
   * Click **Start**.
   * Enter your Apple ID password if prompted (and complete two-factor authentication on your phone).
   * Wait for Sideloadly to sign and install the app.

---

## 🔐 Trust the Developer Profile on iOS

Before the app will open on your iPhone, you must trust your own developer profile:

1. On your iPhone, open **Settings** > **General** > **VPN & Device Management**.
2. Under *Developer App*, tap your Apple ID.
3. Tap **Trust "[Your Apple ID]"** and confirm.
4. *(iOS 16+ only)* Go to **Settings** > **Privacy & Security** > scroll to **Developer Mode** > turn it **ON** and restart your device if prompted.

---

## 🔄 Automatic App Refreshing (Preventing Expiration)

Free Apple ID certificates expire every 7 days. To prevent the app from expiring:
* Keep Sideloadly running on your computer.
* Enable **Automatic App Refreshing** in Sideloadly's advanced settings.
* Whenever your iPhone is connected to the same local Wi-Fi network as your computer, Sideloadly will silently re-sign the app in the background.
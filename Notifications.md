# Notifications

The app shows **local notifications** on the phone for important events. They are created by the app
itself from the telemetry it receives, so they only arrive **while the app is running and connected to
the mower**. There is no push service.

The app sets up notifications when it starts and asks for permission the first time:

* **Android 13+:** allow notifications when asked. If you declined, allow them later in Android's
  settings: **Apps → OmniMow → Notifications**.
* **iOS:** allow alerts, badges and sounds when asked (later: **Settings → OmniMow → Notifications**).
  Alerts also show as a banner while the app is open.

> Builds from before 2026-10-22 never initialized the notification plugin and had no iOS support, so
> they showed no notifications. See [Known issues](Known-Issues#fixed-in-the-releases-since-2026-10-22).

## Alerts

Each alert can be turned on or off in **Settings → Push Notifications**.

| Setting | Notification | When | Default |
|---------|--------------|------|---------|
| **Low Battery Alerts** | "Low Battery! OmniMow has only N% battery remaining." | Battery below 20 % (again after it has been above 25 %) | On |
| **Camera Calibration Alerts** | "Camera calibration needed" / "Stereo calibration failed: …" | The stereo camera is not calibrated | On |
| **Docking Updates** | "Returning to docking station." | The mission state becomes RETURNING: driving home after a mission, to charge, or after **🏠 Home** | Off |
| **Charging Status** | "The robot is now in the charger and receiving power." | The mission state becomes CHARGING: docked after **🏠 Home** or a stop, or to charge in the middle of a mission | Off |
| **Mower Stuck Alerts** | "CRITICAL WARNING: The robot is stuck and requires assistance!" | The mower state becomes STUCK | On |
| **Rain Alerts** | "Rain Detected!" and "Rain Stopped. Rain delay active for N minutes…" | The rain sensor turns on, and when it turns off with a rain delay set | On |
| **Mower Software Updates** | "Mower update available" and, after an update you started, "Mower updated" / "Mower update failed" | A new release of the mower software (once per release), and when its installation ends. See [Mower software updates](Mower-Software-Updates) | On |

Each alert fires once per event and fires again the next time the event happens. Docking Updates and
Charging Status need an app build from 2026-10-28 or newer.

On Android, notifications use the channel **"Robot Alerts"** with high importance.

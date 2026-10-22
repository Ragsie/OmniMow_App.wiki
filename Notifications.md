# Notifications

The app shows **local notifications** on the phone for important events. They are created by the app
itself from the telemetry it receives, so they only arrive **while the app is running and connected to
the mower**. There is no push service.

> ⚠️ **Notifications probably do not appear in the current version.** `NotificationService.init()`, which
> initializes the notification plugin and asks for permission on Android 13+, is never called anywhere
> in the app. The fix is one line in `main()`: `await notificationService.init();`. See
> [Known issues](Known-Issues).

Once that is fixed, Android 13+ asks for notification permission on first start. If you decline, allow it
later in Android's settings: **Apps → OmniMow → Notifications**.

## Alerts

Each alert can be turned on or off in **Settings → Push Notifications**.

| Setting | Notification | When | Default |
|---------|--------------|------|---------|
| **Low Battery Alerts** | "Low Battery! OmniMow has only N% battery remaining." | Battery below 20 % (again after it has been above 25 %) | On |
| **Camera Calibration Alerts** | "Camera calibration needed" / "Stereo calibration failed: …" | The stereo camera is not calibrated | On |
| **Docking Updates** | "Returning to docking station." | The mower state becomes DOCKING | Off |
| **Charging Status** | "The robot is now in the charger and receiving power." | The mower state becomes CHARGING | Off |
| **Mower Stuck Alerts** | "CRITICAL WARNING: The robot is stuck and requires assistance!" | The mower state becomes STUCK | On |
| **Rain Alerts** | "Rain Detected!" and "Rain Stopped. Rain delay active for N minutes…" | The rain sensor turns on, and when it turns off with a rain delay set | On |

Each alert fires once per event and fires again the next time the event happens.

Notifications use the Android channel **"Robot Alerts"** with high importance.

> iOS: the notification plugin is currently only set up for Android, so iOS gets no notifications.
> See [Known issues](Known-Issues).

# Camera calibration

The mower sees with a **stereo camera** (two cameras side by side). It uses them for depth, obstacle
detection and finding its way around the garden (visual SLAM) instead of GPS. The two cameras have to be
calibrated once, the first time the mower starts. The app shows the progress and can start a new
calibration.

## Status pill

The second pill at the top of the dashboard shows the state. The app reads it every 5 seconds from
`GET /api/calibration`:

| Pill | Colour | Meaning |
|------|--------|---------|
| Camera calibrated | 🟢 | Done. The mower uses the calibration |
| Calibration: show board | 🟠 | Waiting for the checkerboard |
| Calibration 12/30 | 🟠 | Collecting views (12 of 30) |
| Calibrating... | 🟠 | Computing the calibration |
| Recalibrating... | 🟠 | A new calibration was requested |
| Calibration failed | 🔴 | See the reason in the details |
| Calibration unknown | ⚪ | No answer from the mower yet |

Tap the pill for the details: the message from the mower and, once calibrated, the **error** (RMS, px),
the measured **baseline** (mm) and the **focal length** (px).

## How to calibrate

1. Print a checkerboard with **10 × 7 inner corners** (= 11 × 8 squares) of **25 mm**, e.g. the A4 board
   from [markhedleyjones.com](https://markhedleyjones.com/projects/calibration-checkerboard-collection).
   Print at 100 % and glue it flat onto cardboard.
2. Hold it **0.5-2 m** in front of the mower so **both** cameras see the whole board.
3. Move it to a new position (left/right, near/far, into the corners, tilted) and **hold it still** for a
   moment. A view is taken when the board stands still. Watch the counter in the pill go up.
4. After 30 views the mower computes and checks the calibration. The pill turns green.

Full details: [Stereo calibration](https://github.com/Ragsie/OmniMow/wiki/Stereo-Calibration) in the
mower wiki.

## Recalibrate

Needed after the cameras have been moved, or after camera settings were changed on the mower.

Tap the pill → **Recalibrate** (only shown while the mower is calibrated). The mower keeps the old
calibration in a `previous_<date>` folder and starts a new one. Then follow the steps above.

## Notification

If the mower is not calibrated, the app shows a "Camera calibration needed" notification once (or
"Stereo calibration failed: ..."). Turn it off in **Settings → Camera Calibration Alerts**.

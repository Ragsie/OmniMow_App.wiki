# Dashboard

The dashboard is the app's main screen. The map fills the whole screen, and the status and controls
float on top of it on frosted "glass" cards.

```
┌──────────────────────────────────────────────┐
│ My OmniMow   📶 82%   💧         ⬇️ ⚙️        │  ← app bar: name, WiFi, rain, update, settings
│ ┌──────────────┐  ┌───────────────────────┐  │
│ │ 🔋 87 %      │  │ ● Camera calibrated    │  │  ← status pills
│ └──────────────┘  └───────────────────────┘  │
│                                              │
│                  map                         │
│         (zones · route · dock · mower)       │
│                                              │
│ [📅 Schedule] [🧱 Map lawn] [📊 Metrics]     │  ← menu buttons
│ ┌──────────────────────────────────────────┐ │
│ │ ● MOWING                       42% Done  │ │  ← mission state + progress
│ │ ██████████░░░░░░░░░░░░░                  │ │
│ │   (🏠 Home)      ( ▶ / ⏸ )    (🎥 Live)  │ │  ← controls
│ └──────────────────────────────────────────┘ │
└──────────────────────────────────────────────┘
```

## App bar

| Item | Meaning |
|------|---------|
| **Name** | The connected mower's name |
| **WiFi icon + %** | The mower's WiFi signal (from the mower, not the phone). Full/2 bars/1 bar/off at ≥75 %, ≥45 %, >0 % and 0 % |
| **💧 / ⏳** | 💧 rain detected, ⏳ rain delay active (the lawn is drying) |
| **⬇️** (update icon) | Only shown when a new mower software release is waiting (green dot) or being installed (blue dot). Opens the update dialog, see [Mower software updates](Mower-Software-Updates) |
| **⚙️** | [Settings](Settings-and-App-Updates) |

## Status pills

* **Battery:** percentage from the mower's BMS. The icon shows a warning symbol when the battery is low
  and a charging symbol while it charges.
* **Camera calibration:** the state of the stereo calibration. Green = calibrated, orange = in progress or
  waiting for the checkerboard, red = failed. Tap it for details and **Recalibrate**. See
  [Camera calibration](Camera-Calibration).

## The map

The map shows the mower's **visual SLAM map** (RTAB-Map), in metres, with the **charging station at the
origin**:

| Layer | Drawn as |
|-------|----------|
| Background | A faint technical grid |
| **Lawn zones** | Outlines of the zones the mower has recorded (from `GET /api/zones`, only enabled zones) |
| **Dock** | A blue point where the mower saved its charging station (`map.dock`), or at the map origin (0, 0) until it is known |
| **Route** | A green line through the positions the mower has reported (a new point every 10 cm, max 20,000 points) |
| **Mower** | A white dot with a green halo and an arrow showing its heading |

* Pinch to zoom (0.1×-4×) and drag to pan.
* The view scales itself so the zones, route, dock and mower fit, at least 10 m across.
* The position comes from the mowing mission's status (`mission.pose`). Before the mower has a position
  on the map, it is not drawn.
* The route is only kept in the app's memory. It starts empty every time you open the app.
* The zones are loaded when the app connects, and again when an automatic mapping run finishes.

## Mission card

* **State:** the mower's state, coloured: green = mowing/mapping, blue = docking/returning/undocking/
  planning, amber = charging/paused, red = stopped/error/emergency stop, grey = other. "(RAINING)" or
  "(RAIN DELAY)" is added when it applies. While a mission runs, the mission's own state is shown,
  except when the mower is stuck or in emergency stop.
* **Progress:** `% Done` and the progress bar = mown passes out of the mission's total passes.
* **Rain delay banner:** "Rain Delay active: Drying lawn... (N min left)" with a **Skip** button. See
  [Schedule and rain delay](Schedule-and-Rain-Delay).

## Controls

| Button | Does |
|--------|------|
| **▶ / ⏸** (big button) | Starts a mowing mission, or stops the running one or a drive home (`POST /api/mowing/start` / `stop`) |
| **🏠 Home** | Sends the mower back to the charging station (`POST /api/mowing/return_home`) |
| **🎥 Live YOLO** | Opens the [live camera](Live-Camera) |
| **📅 Schedule** | [Weekly schedule](Schedule-and-Rain-Delay) |
| **🧱 Map lawn** | [Automatic lawn mapping](Mowing-and-Lawn-Mapping#automatic-lawn-mapping) |
| **📊 Metrics** | [Nerd metrics](Nerd-Metrics) |

After each command the app shows the mower's answer in a message at the bottom of the screen, e.g.
"Mission already running (MOWING)" or "Could not reach the mower: ...".

## Mower states

The mower's base state (`/mower/state` from the drive ESP32) is shown as:

| Code | Text | Code | Text |
|------|------|------|------|
| 0 | STOP | 5 | EMERGENCY STOP |
| 1 | MOWING | 6 | BLADE BLOCKED |
| 2 | DOCKING | 7 | SEEKING WIRE (legacy, not used by OmniMow) |
| 3 | CHARGING | 8 | RAIN |
| 4 | STUCK | 9 | DRYING |

# Schedule and rain delay

## Weekly schedule

Tap **Schedule** on the dashboard.

1. **Start time:** tap the time to open the time picker (default 09:00).
2. **Days:** select the days with the day chips (Mon-Sun; default Mon, Wed, Fri).
3. **Duration:** 1-12 hours (default 4 hours).
4. Tap **Save Schedule** → "Schedule saved and sent to the robot!".

The app sends the schedule to the mower (`POST /api/schedule`) as one time slot per selected day. The
end time is the start time plus the duration, cut off at 23:59 (a slot never runs past midnight):

```json
{
  "enabled": true,
  "days": {
    "0": [{"start": "09:00", "end": "13:00"}],
    "1": [],
    "2": [{"start": "09:00", "end": "13:00"}],
    "3": [], "4": [{"start": "09:00", "end": "13:00"}], "5": [], "6": []
  }
}
```
(`"0"` = Monday … `"6"` = Sunday.)

The schedule is stored **on the mower**, so it keeps working when the phone is off. The mower checks it
every 10 seconds, in the mower's own time zone:

* **When a slot begins** and the mower is idle, dry and not in an error state, it starts a mowing
  mission, at most once per slot.
* **When the slot ends** while a mission is still running, the mower is sent home. The mission's
  progress is kept, so it continues in the next slot.

> ⚠️ While a schedule is saved, the mower sends **any** running mission home outside the schedule's time
> slots, including one you started by hand with **▶** or **Map lawn**. See [Known issues](Known-Issues).

The schedule screen always starts with its defaults; it does not show the schedule saved on the mower.

## Rain

The mower has a rain sensor. The app shows:

* **💧** in the app bar and **"(RAINING)"** after the state while it rains, plus a "Rain Detected!"
  notification.
* **⏳** and the **rain delay banner** after the rain has stopped: "Rain Delay active: Drying lawn...
  (N min left)", plus a "Rain Stopped" notification.

While it rains, and until the drying time is over, the schedule does not start a mission.

### Rain delay (drying time)

Set it in **Settings → Rain Sensor Settings**: 0-120 minutes in 5-minute steps. 0 turns the delay off.

* Moving the slider stores the value on the phone and sends it to the mower
  (`POST /api/schedule/rain_delay` with `{"duration_seconds": minutes × 60}`).
* The app counts down the remaining time itself, from the moment it saw the rain stop.

### Skip the rain delay

Tap **Skip** in the rain delay banner. The app clears its countdown and tells the mower to clear its
drying timer (`POST /api/schedule/skip_delay`), so the schedule can start mowing again right away.

> The mower's own default drying time is **2 hours**, while the app's slider starts at **15 minutes**.
> The mower only gets the app's value once you move the slider, so move it once after installing the
> app. See [Known issues](Known-Issues).

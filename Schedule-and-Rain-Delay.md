# Schedule and rain delay

## Weekly schedule

Tap **Schedule** on the dashboard. The screen opens with the schedule saved on the mower (its first time
slot gives the start time and duration); without a saved schedule it starts at 09:00, Mon/Wed/Fri, 4 hours.

1. **Mow by schedule:** switch the schedule on or off. Off keeps the days and times on the mower, but
   the mower only mows when you start it.
2. **Start time:** tap the time to open the time picker.
3. **Days:** select the days with the day chips (Mon-Sun).
4. **Duration:** 1-12 hours.
5. Tap **Save Schedule**. The app shows the mower's answer ("Schedule updated persistently!") and
   closes the screen once the schedule is saved.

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
(`"0"` = Monday … `"6"` = Sunday; `"enabled": false` when the schedule is switched off.)

The schedule is stored **on the mower**, so it keeps working when the phone is off. The mower checks it
every 10 seconds, in the mower's own time zone:

* **When a slot begins** and the mower is idle, dry and not in an error state, it starts a mowing
  mission, at most once per slot.
* **When the slot ends** while a mission is still running, the mower is sent home. The mission's
  progress is kept, so it continues in the next slot.

A mission you started yourself with **▶** or **Map lawn** is not sent home when a slot ends. (Older
mower software sent every running mission home outside the slots, see
[Known issues](Known-Issues#fixed-in-the-mower-software).)


## Rain

The mower has a rain sensor. The app shows:

* **💧** in the app bar and **"(RAINING)"** after the state while it rains, plus a "Rain Detected!"
  notification.
* **⏳** and the **rain delay banner** after the rain has stopped: "Rain Delay active: Drying lawn...
  (N min left)", plus a "Rain Stopped" notification.

While it rains, and until the drying time is over, the schedule does not start a mission.

### Rain delay (drying time)

Set it in **Settings → Rain Sensor Settings**: 0-120 minutes in 5-minute steps. 0 turns the delay off.

* The value is stored on the phone and sent to the mower when you let go of the slider
  (`POST /api/schedule/rain_delay` with `{"duration_seconds": minutes × 60}`).
* The banner shows the mower's own drying timer (`system.rain_delay` in the status), so it matches
  when the mower may mow again. Mower software that also sends the drying time (`duration_seconds`)
  shows the mower's value on the slider. With older mower software the app counts down by itself, from
  the moment it saw the rain stop.

### Skip the rain delay

Tap **Skip** in the rain delay banner. The app clears its countdown and tells the mower to clear its
drying timer (`POST /api/schedule/skip_delay`), so the schedule can start mowing again right away.

> The mower's own default drying time is **2 hours**. Mower software that does not send it leaves the
> slider at the app's default of 15 minutes until you move it.

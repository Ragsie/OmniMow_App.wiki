# Mowing and lawn mapping

Before the mower can mow, it needs:

1. a **calibrated stereo camera** (see [Camera calibration](Camera-Calibration)),
2. a **position on its SLAM map** (the mower is shown on the [map](Dashboard#the-map)),
3. at least one **lawn zone**.

## Automatic lawn mapping

The easiest way to get a zone. Tap **Map lawn** on the dashboard:

> *The mower leaves the dock, finds the edge of the lawn and drives around it with the edge on its right
> side. When it is back where it started, the loop is saved as a mowing zone and the mower returns to
> the dock. The blade stays off. Stay close the first time.*

Tap **Start mapping** (`POST /api/zones/auto_map`). The mower finds the lawn edge with its AI (everything
that is not grass) and the stereo camera. When the run is finished, the app reloads the zones, and the
new zone appears on the map.

Tips:
* Start from the charging station; that is the map origin.
* Stay with the mower the first time and stop it with **⏸** if it heads somewhere it should not.
* The distance to the edge and the maximum time per loop are set on the mower
  (`OMNIMOW_EDGE_DISTANCE`, `OMNIMOW_AUTO_MAP_MAX_MIN`).

Zones can also be recorded by driving the mower, or edited as JSON, through the mower's API. The app
does not have screens for that yet. See
[Mapping and mowing](https://github.com/Ragsie/OmniMow/wiki/Mapping-and-Mowing) in the mower wiki.

## Start and stop mowing

* **▶** starts a mission (`POST /api/mowing/start`): undock → perimeter passes and stripes in every
  enabled zone → dock.
* **⏸** stops the running mission (`POST /api/mowing/stop`). Progress is saved on the mower, so the next
  start continues where it stopped. It also stops the mower while it drives into or out of the dock.
  While the mower drives home after **🏠 Home**, the big button shows **⏸** too, so you can stop that
  drive; **▶** is refused until then (mower software from 2026-10-28 or newer).
* **🏠 Home** sends the mower to the charging station (`POST /api/mowing/return_home`).

During the mission the dashboard shows the state, the progress in percent and the mower's position.

Things the mower does by itself:
* **Dog in view:** the blade stops and the mower waits until the dog is gone.
* **No AI vision:** if the mower's AI stops reporting, the blade stays off and the mower waits
  (state PAUSED, "No AI vision"; mower software from 2026-10-28 or newer).
* **Low battery:** it drives home, charges and continues.
* **Rain:** see [Schedule and rain delay](Schedule-and-Rain-Delay).

## Scheduled mowing

The mower starts mowing by itself in the time slots of the weekly schedule. See
[Schedule and rain delay](Schedule-and-Rain-Delay).

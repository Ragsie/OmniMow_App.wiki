# Connecting to a mower

The app connects to the mower's **`app_backend`** on **port 9000**:

* WebSocket `ws://<mower-ip>:9000/ws` for live telemetry
* REST `http://<mower-ip>:9000/api/...` for commands, zones, schedule and calibration

The phone and the mower must be on the same network, and the mower's software must be running (check
with `docker compose ps` on the mower, see the
[OmniMow installation guide](https://github.com/Ragsie/OmniMow/wiki/Installation)).

## First launch: automatic discovery

When no mower is saved yet, the app opens a radar-style onboarding screen and scans the network:

1. It finds the phone's private IPv4 networks (`192.168.x.x`, `10.x.x.x`, `172.x.x.x`) and scans
   addresses `.1`-`.254` of each one (a /24 network). Without a usable network it tries `192.168.1.x`
   and `192.168.0.x`.
2. For each address it opens a TCP connection to **port 9000** (400 ms timeout), 35 addresses at a time.
3. When a port answers, it fetches `http://<ip>:9000/openapi.json` and only accepts the host if the
   answer contains "omnimow" (the backend's title is "OmniMow API Gateway"). Other devices with port
   9000 open are ignored.
4. The whole scan stops after **5 seconds**.

If a mower is found, give it a name ("My OmniMow" by default) and tap **Save & Connect**. If none is
found, the app shows the manual form, or tap **Skip to Manual Setup** / **Scan Again**.

## Manual setup

Enter a **name** and the mower's **IP address** (e.g. `192.168.1.100`) and tap **Save & Connect**.

Find the mower's IP on the mower with `hostname -I`, or in your router's list of devices.

> **Tip:** give the mower a fixed IP address (a DHCP reservation in your router). Otherwise the saved
> address stops working when the router gives the mower a new one.

## Several mowers: the Fleet Connection Manager

Open it from **Settings → Manage Mowers**. There you can

* see which mower is connected and its WebSocket address, or the error if the connection failed,
* **Scan** for mowers again (radar icon),
* **Add** a mower by hand,
* connect to a saved mower with its WiFi (**Connect**) button,
* disconnect from the current mower,
* delete a saved mower with the bin icon.

Saved mowers are stored on the phone (`shared_preferences`, as `name|ip`). On start-up the app
reconnects to the mower you used last, or the first saved one.

## When the connection drops

The app **reconnects by itself**: when the WebSocket drops (WiFi lost, mower restarted) or the
connection attempt fails, it tries the same mower again after 2, 4, 8 and 16 seconds, and then every 30
seconds until it gets through. Meanwhile the Fleet Connection Manager shows the last error.

The retries stop when you tap **Disconnect** or connect to another mower. To connect again right away,
open **Settings → Manage Mowers** and tap **Connect**.

> Automatic reconnect is in the releases since 2026-10-22 (see
> [Known issues](Known-Issues#fixed-in-the-releases-since-2026-10-22)). Older builds stay disconnected until you
> connect again by hand. See [Troubleshooting](Troubleshooting#cannot-connect).

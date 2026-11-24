# Live camera

**Live YOLO** on the dashboard opens a full-screen video view with the mower's camera and the AI (YOLO)
detections drawn on top: a box, the class and the score for every object.

The video comes from the mower's **`video_stream`** service over **WebRTC**, on port **8889**. It is
created only while the live view is open, and stops as soon as you go back to the dashboard.

> **Local network or VPN only.** The mower uses no STUN server, so the stream works when the phone is on
> the same network as the mower, or connected to it over a VPN. From outside the network it would need
> more, e.g. a TURN server.

## What you see

* The **rectified left camera image**, the same image the AI model gets (`OMNIMOW_AI_IMAGE_WIDTH`, 800 px
  wide by default).
* Boxes from the AI's detections, coloured like this:

| Colour | Classes | Meaning |
|--------|---------|---------|
| 🔴 Red | `dog` | Hazard: the blade stops |
| 🟠 Orange | `poo`, `toy`, `tree`, `wall` | Obstacles: the mower drives around them |
| 🟢 Green | everything else (e.g. `grass`, `pavement`) | Other classes |

* Only detections above the AI's confidence threshold (0.50) are drawn, and only if they are less than a
  second old.
* **"No camera image"** on a black frame: the mower has received no camera image for a second (the
  `stereo_vision` container is down, or still waiting for its [calibration](Camera-Calibration)).

The overlay can be turned off on the mower with `OMNIMOW_STREAM_OVERLAY=false`; then you get the plain
camera image.

## How the app connects

1. It creates a WebRTC peer connection and adds a **receive-only video transceiver**, so its offer asks
   for video. (Without it, the offer has no video section, and the mower answers
   `{"type": "error", "message": "offer has no video section"}`.)
2. It opens the signaling WebSocket `ws://<mower-ip>:8889/webrtc` and sends
   `{"type": "offer", "sdp": "..."}`, followed by its ICE candidates
   `{"candidate": "...", "sdpMid": "...", "sdpMLineIndex": 0}`.
3. The mower answers with `{"type": "answer", "sdp": "..."}`. The answer already contains all of the
   mower's ICE candidates (its addresses on the local network).
4. The video track arrives and is shown. When you leave the screen, the app closes the WebSocket and the
   peer connection, and the mower stops encoding.

The app's configuration still lists Google's public STUN server (`stun:stun.l.google.com:19302`). On the
local network it is not needed, because the phone reaches the mower's local address directly.

Several phones can watch at the same time; each gets its own connection.

## Requirements

* The mower runs the **`video_stream`** container (see the mower wiki,
  [App and API](https://github.com/Ragsie/OmniMow/wiki/App-and-API#live-video-webrtc)).
* An app build from 2026-10-22 or newer, which asks for video in its offer (see
  [Known issues](Known-Issues#fixed-in-the-releases-since-2026-10-22)).
* The phone on the same network as the mower, or on a VPN to it.

If the screen stays black, see [Troubleshooting](Troubleshooting#live-camera-is-black).

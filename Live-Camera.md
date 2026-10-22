# Live camera

**Live YOLO** on the dashboard opens a full-screen video view meant to show the mower's camera with the
AI (YOLO) detections.

> ⚠️ **This does not work with the current mower software.** The app expects a WebRTC service on port
> **8889** of the mower, and the OmniMow Docker stack has no such service. The screen stays black. See
> [Known issues](Known-Issues).

## How the app connects

* It opens a WebRTC peer connection (STUN server `stun:stun.l.google.com:19302`).
* Signaling goes over a WebSocket at `ws://<mower-ip>:8889/webrtc` with JSON messages:
  * the app sends `{"type": "offer", "sdp": "..."}` and its ICE candidates
    `{"candidate": "...", "sdpMid": "...", "sdpMLineIndex": 0}`,
  * the mower answers with `{"type": "answer", "sdp": "..."}` (or sends an `offer` the app answers) and
    its own candidates.
* The first video track is shown. The connection is closed as soon as you leave the screen.

## What the mower would need

A service on the mower that

1. listens on port 8889 at `/webrtc` and speaks the signaling messages above, and
2. streams the camera image with the AI overlay (e.g. drawn from `/stereo/left/image_rect_color` and
   `/vision/detections`, or `/vision/segmented_mask`).

Until then, you can watch the AI's results on a PC with RViz2 or Foxglove (topics
`/stereo/left/image_rect_color/compressed`, `/vision/segmented_mask`, `/vision/detections`), see
[Testing the AI model](https://github.com/Ragsie/OmniMow/wiki/Testing-the-AI-Model) in the mower wiki.

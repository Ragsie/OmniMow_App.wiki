OmniMow features a dedicated camera view screen that displays an ultra-low latency live video stream straight from the mower's front-facing camera. The stream is augmented in real-time with **YOLO (You Only Look Once)** bounding boxes identifying obstacles, flowerbeds, and grass boundaries.

### 🎥 WebRTC Signaling Bridge
To bypass the high latencies of standard HTTP or RTSP streams, OmniMow utilizes **WebRTC** peer-to-peer connections.
* **Signaling Port:** **Port 8889** on your mower's controller IP.
* **Signaling Path:** `/webrtc` (WebSocket endpoint, e.g., `ws://<mower-ip>:8889/webrtc`).
* **Streaming Server:** It is recommended to run a lightweight media gateway like **MediaMTX (formerly rtsp-simple-server)** on your robot's single-board computer (Raspberry Pi / Jetson) to handle incoming WebRTC connections.

```text
┌────────────────────────┐                    ┌────────────────────────┐
│      Mower Camera      │                    │      OmniMow App       │
│  (OpenCV YOLO Stream)  │                    │   (RTCVideoRenderer)   │
└───────────┬────────────┘                    └───────────▲────────────┘
            │                                             │
            │ (Local RTSP stream)                         │ (P2P WebRTC Video Track)
            ▼                                             │
┌────────────────────────┐   (WebSocket Port 8889)    ┌───┴────────────────────┐
│   MediaMTX Gateway     │◄──────────────────────────►│  WebRTC Signaling      │
│  (WebRTC Endpoint)     │     Offer/Answer/ICE       │  (Connection Protocol) │
└────────────────────────┘                            └────────────────────────┘
```

### ⚙️ Server-Side Setup (MediaMTX Configuration)
Add the following configuration block to your robot's `mediamtx.yml` configuration file to expose your OpenCV YOLO feed as a WebRTC stream:

```yaml
paths:
  webrtc:
    source: rtsp://localhost:8554/yolo_stream
    sourceOnDemand: yes
```

### 📱 In-App Lifecycle Optimization
To protect your phone's battery life and save network bandwidth, the OmniMow app utilizes a strict connection lifecycle for WebRTC:
* **Connection on Open:** The WebRTC peer connection and WebSocket signaling channel are initialized **only** when you navigate onto the **Live Feed Screen**.
* **Hard Cut on Exit:** The moment you press the back button to return to the Dashboard, the app executes `dispose()`, completely severing the WebSocket signaling channel, closing the RTCPeerConnection, and stopping the video rendering track. This guarantees that your robot isn't streaming video in the background!

---
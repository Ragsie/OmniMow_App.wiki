OmniMow contains a robust, local **Fleet Manager** database that allows users to register, label, and manage multiple robotic lawn mowers on their network. 

### 💾 Local SQLite / SharedPreferences Storage
The fleet data is stored locally on the mobile device using key-value JSON list serialization inside `SharedPreferences` under the key `robot_fleet`. This means no external cloud accounts or logins are required!

Each registered mower profile is serialized as a JSON object:
```json
{
  "name": "Front Yard Rover",
  "ip": "192.168.1.50"
}
```

### 🔌 Intelligent IP Routing
When you connect to a mower profile from the **Select Robot Screen** (Connection Screen):
1. **IP Storage:** The selected mower's IP is saved locally as the active robot IP (`robot_ip`).
2. **WebSocket Route:** The central `RosService` immediately updates and routes its WebSocket client to `ws://<selected-ip>:8000/ws`.
3. **WebRTC Route:** The `LiveFeedScreen` automatically reads the active IP and updates its WebRTC signaling bridge to `ws://<selected-ip>:8889/webrtc`.
4. **Fresh Navigation:** The screen stack is entirely cleared (`Navigator.pushAndRemoveUntil`) to force a clean, isolated connection state on the main dashboard, ensuring no data leaks or cross-talk between mower profiles.

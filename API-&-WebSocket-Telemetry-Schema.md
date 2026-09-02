The OmniMow mobile application connects to the robotic lawnmower's FastAPI backend via WebSockets on **Port 8000** at the path `/ws` (e.g., `ws://<mower-ip>:8000/ws`). 

The robot broadcasts a comprehensive, flat telemetry payload **every second** containing critical diagnostic metrics. Below is the official API payloaddictionary defining the structure expected by the OmniMow app:

### 📊 Inbound WebSocket Telemetry Payload (Mower to App)
Your robot's backend should emit a JSON object matching the following structure:

```json
{
  "state_code": 3,
  "battery_level": 84.5,
  "progress": 32.4,
  "rtk_status": "RTK Centimeter-Fix",
  "satellites": 19,
  "power_consumption": {
    "battery_voltage_volts": 24.2,
    "battery_current_ampere": -3.5,
    "battery_temp_celsius": 28.5,
    "cutter_motor_current_ampere": 4.2,
    "cutter_motor_power_watts": 101.64,
    "drive_motors_current_ampere": 1.8
  },
  "statistics": {
    "total_distance_km": 12.45,
    "total_runtime_hours": 2.42
  },
  "system": {
    "cpu_temp_celsius": 45.0,
    "cpu_load_pct": 42.0
  },
  "cutter_status": 1,
  "cutter_rpm": 2850,
  "position_x": 152.3,
  "position_y": 145.8,
  "position_gps": {
    "latitude": 55.6761,
    "longitude": 12.5683
  }
}
```

### 📋 API Variable Specifications

| Field Path | Data Type | Description | Unit / Value Range |
| :--- | :--- | :--- | :--- |
| `state_code` | `int` | The operational state of the robotic mower. Controls UI colors and status messages. | `0-7` (See States below) |
| `battery_level` | `double` | The current State of Charge (SoC) of the battery pack. | `0.0` to `100.0` % |
| `progress` | `double` | Percentage of completion for the active mowing session. | `0.0` to `100.0` % |
| `rtk_status` | `string` | Human-readable GNSS fix quality description. | e.g., `"RTK Float"`, `"RTK Fix"` |
| `satellites` | `int` | Number of GPS/GLONASS satellites currently locked. | e.g., `18` |
| `power_consumption.battery_voltage_volts` | `double` | Live voltage of the battery pack. | e.g., `24.2` Volts |
| `power_consumption.battery_current_ampere` | `double` | Live battery pack current draw (Negative = discharging, Positive = charging). | Amperes |
| `power_consumption.battery_temp_celsius` | `double` | Internal temperature sensor reading of the BMS. | Celsius |
| `power_consumption.cutter_motor_current_ampere`| `double` | Electrical current drawn by the cutting blade motor via VESC. | Amperes |
| `power_consumption.cutter_motor_power_watts` | `double` | Real-time power consumption of the cutting motor (`Amps * Voltage`). | Watts |
| `power_consumption.drive_motors_current_ampere`| `double` | Combined current drawn by the left and right drive wheel motors. | Amperes |
| `statistics.total_distance_km` | `double` | Cumulative distance covered by the mower since assembly. | Kilometers |
| `statistics.total_runtime_hours` | `double` | Cumulative running hours. Converted to minutes automatically in the UI. | Hours |
| `system.cpu_temp_celsius` | `double` | Controller single-board computer CPU temperature. | Celsius |
| `system.cpu_load_pct` | `double` | Controller CPU load. | `0.0` to `100.0` % |
| `cutter_status` | `int` | Physical status of the cutter disk. | `0 = Stopped`, `1 = Active` |
| `cutter_rpm` | `int` | Blade rotational speed. | e.g., `2850` RPM |
| `position_x` / `position_y` | `double` | Local 2D odometry offsets. Used if GPS coordinates are omitted. | Meters |
| `position_gps.latitude` | `double` | Live latitude coordinate from RTK GPS receiver. | Decimal degrees |
| `position_gps.longitude` | `double` | Live longitude coordinate from RTK GPS receiver. | Decimal degrees |

---

### 🚦 Mower Operational State Codes & UI Map
The application maps the `state_code` variable to specific behaviors, colors, and alerts within the user interface:

* **`state_code: 0` (IDLE / STOP):**
  * *UI Status Label:* `"STOP"`
  * *Theme Color:* `Colors.redAccent`
  * *Description:* Mower is stopped and waiting for commands.
* **`state_code: 1` (MOWING / AUTOMATIC):**
  * *UI Status Label:* `"AUTOMATIC MOWING"`
  * *Theme Color:* `Colors.greenAccent`
  * *Description:* Mower is executing an active mowing route autonomously.
* **`state_code: 2` (SEEKING GRASS-EDGE):**
  * *UI Status Label:* `"SEEKING EDGE (YOLO)"`
  * *Theme Color:* `Colors.orangeAccent`
  * *Description:* AI model YOLOv26 is actively scanning for visual turf boundaries.
* **`state_code: 3` (DOCKING / CHARGING):**
  * *UI Status Label:* `"DOCKING / CHARGING"`
  * *Theme Color:* `Colors.blue`
  * *Description:* Mower has aligned with the charging station. Triggers an alert when charging starts.
* **`state_code: 4` (STUCK / CRITICAL):**
  * *UI Status Label:* `"STUCK (OBSTACLE)"`
  * *Theme Color:* `Colors.red`
  * *Description:* Drive wheel slips or bumper collision detected. Triggers high-priority local notification on the phone.

---

### 📤 Outbound App Commands (App to Mower)
When pressing the manual controls on the Dashboard, the application sends JSON command payloads back to the mower over the same WebSocket connection:

#### Play/Start Mowing Command:
```json
{"command": "start"}
```

#### Stop/Emergency Stop Command:
```json
{"command": "stop"}
```

#### Home/Return to Charger Command:
```json
{"command": "home"}
```

#### Saving an Automated Work Schedule:
```json
{
  "schedule": {
    "days": ["Mon", "Wed", "Fri"],
    "hour": 9,
    "minute": 0
  }
}
```

---
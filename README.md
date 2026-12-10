# Smart Motor Monitor

An ESP32-based condition-monitoring prototype for a DC motor. It measures electrical and environmental conditions, flags abnormal readings, and displays live status on a local dashboard.

## Workflow

```mermaid
flowchart TD
    subgraph Sense["1. Measure motor conditions"]
        INA["INA219<br/>Current and voltage"]
        MPU["MPU6050<br/>Acceleration"]
        DHT["DHT11<br/>Temperature and humidity"]
    end

    INA --> ESP["2. ESP32 firmware<br/>Check thresholds and update health score"]
    MPU --> ESP
    DHT --> ESP

    ESP -->|"Status and actuator signals"| HW["LCD, buzzer, cooling fan,<br/>and motor relay"]
    ESP -->|"Live readings and fault status"| Local["3. Local Wi-Fi dashboard"]
    Local -->|"Motor, fan, and buzzer commands"| ESP
    ESP -->|"Telemetry when configured"| Blynk["Blynk cloud"]
    Blynk -->|"Motor and fan commands"| ESP

    subgraph Demo["Separate Firebase dashboard demo"]
        Device["Compatible device integration"] -->|"Telemetry and history"| Firebase["Firebase Realtime Database"]
        Firebase -->|"Control commands"| Device
        Firebase -->|"Live readings and history"| Expo["Expo dashboard"]
        Expo -->|"Operator commands"| Firebase
    end
```

The ESP32 handles fault checks and local alerts on the device. The bundled firmware supports local Wi-Fi and optional Blynk connectivity. Live operation of the Expo demo requires a compatible Firebase device integration.

## Hardware fault detection

The ESP32 reads motor current and voltage from an INA219, acceleration from an MPU6050, and enclosure temperature and humidity from a DHT11. The 16×2 LCD and Serial Monitor show readings during bench testing. The ESP32 compares readings with the prototype thresholds below and operates the buzzer and cooling fan locally.

![ESP32 and sensor wiring on the bench during the first round of hardware tests](docs/images/sensor-testing.jpg)

| Condition flagged | Prototype trigger | Response |
| --- | --- | --- |
| Possible stall or overload | Current > 100 mA | Sound the buzzer and lower the health score by 45 points |
| High vibration, a possible sign of wear or misalignment | Total acceleration ≥ 18.0 m/s² | Sound the buzzer and lower the score by 40 points |
| Enclosure overheating | Temperature > 40 °C | Turn on the fan and buzzer and lower the score by 35 points |

The vibration rule uses total acceleration, which includes gravity. The health score summarizes these prototype rules. A falling score prompts the operator to inspect the motor, while the sensor history helps identify which reading changed first.

## Local Wi-Fi dashboard

A phone or laptop on the motor's Wi-Fi network can display live readings, a health index and a timestamped telemetry table. The operator can cut motor power through the relay, toggle the cooling fan or test the buzzer.

![Local dashboard showing the motor running, a 98% health index, actuator controls and timestamped readings](docs/images/local-dashboard.jpg)

## Firebase dashboard demo

The screenshots below show the Firebase-connected dashboard. The [Expo app](SmartMotorApp/README.md) reads telemetry and history from Firebase Realtime Database and writes operator commands there. Live operation requires a separate device integration that implements those database paths. The Arduino sketch in this repository uses Blynk for cloud connectivity.

| App tab | What the operator can do |
| --- | --- |
| **Dashboard** | Check motor and relay state, health score, active fault and maintenance tip. View current, vibration, temperature, voltage, power and humidity together. |
| **Controls** | Switch motor power through the relay, operate the cooling fan or activate the buzzer. |
| **History** | Review earlier readings on time-series charts and compare them with the marked thresholds. |
| **Settings** | Switch between English, తెలుగు (Telugu) and हिन्दी (Hindi), check ESP32 connection status and review alert limits. |

### What a fault looks like

During the recorded normal run, the motor drew **41 mA** at **12 V** and the app showed **98% health (OPTIMAL)**.

![Normal-operation screen with a green status banner and a 98% motor health ring](docs/images/normal-operation.jpg)

In the recorded overload case, current rose to **130 mA**, above the **100 mA** threshold. Voltage stayed at **12 V** and temperature stayed at **28.7 °C**. The app highlighted the current card, displayed **55% health (DEGRADED)** and prompted the operator to cut power and check for a blockage.

![Degraded dashboard showing the 130 mA current alarm and maintenance prompt](docs/images/current-alarm.jpg)

The Settings screen shows the three language options alongside the device connection and the thresholds used to interpret the readings.

![Settings screen showing English, Telugu and Hindi language buttons, ESP32 online status and alert thresholds](docs/images/language-settings.jpg)

## ESP32 pinout

| Component | ESP32 GPIO | Interface |
| --- | --- | --- |
| INA219 and MPU6050 | SDA 21, SCL 22 | Shared I²C bus |
| DHT11 | 33 | Digital data |
| 16×2 LCD | RS 15, EN 2, D4 4, D5 16, D6 17, D7 5 | 4-bit parallel |
| DC motor relay | 32 | Active LOW |
| Cooling fan control | 23 | Active HIGH |
| Alarm buzzer | 18 | Active HIGH |

## Run the local prototype

1. Open [SmartMotor_Firmware.ino](esp32-firmware/SmartMotor_Firmware/SmartMotor_Firmware.ino) in Arduino IDE. Install the ESP32 board package and the Blynk, Adafruit INA219, Adafruit MPU6050, Adafruit Unified Sensor, DHT sensor and LiquidCrystal libraries.
2. Set `STANDARD_SSID`, `STANDARD_PASS` and `AP_PASS` in your local copy of the sketch. For Blynk, also set your template ID, template name and device token.
3. Select **ESP32 Dev Module** and your board's serial port, then upload. Open Serial Monitor at **115200 baud** to find the board's IP address.
4. On the same network, open the board's IP address in a browser. If the board falls back to hotspot mode, join **SmartMotor-AP** and open `http://192.168.4.1/`.
5. To try the [standalone dashboard](iot/index.html), open it in a browser and select **Demo / Test Mode**, or enter your ESP32 IP address to connect to your device.

## Project files

| Path | Purpose |
| --- | --- |
| [esp32-firmware/](esp32-firmware/) | Arduino firmware, embedded dashboard, local API and Blynk integration |
| [iot/](iot/) | Standalone HTML, CSS and JavaScript dashboard with test mode |
| [SmartMotorApp/](SmartMotorApp/) | Expo app for the Firebase dashboard |
| [docs/images/](docs/images/) | Bench-testing photo and dashboard screenshots |

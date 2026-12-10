# Smart Motor Monitor

An ESP32-based IoT project for DC motor fault detection and predictive maintenance. We built it in three stages. First, the hardware detected abnormal motor conditions on the bench. Next, a local dashboard made the readings visible over Wi-Fi. Finally, a Firebase-connected web application let an operator check motor history, change the interface language and switch the motor off remotely.

## 1. Hardware fault detection

The ESP32 reads motor current and voltage from an INA219, acceleration from an MPU6050, and enclosure temperature and humidity from a DHT11. The 16×2 LCD and Serial Monitor show readings during bench testing. The ESP32 compares readings with the prototype thresholds below and operates the buzzer and cooling fan locally.

![ESP32 and sensor wiring on the bench during the first round of hardware tests](docs/images/sensor-testing.jpg)

| Condition flagged | Prototype trigger | Response |
| --- | --- | --- |
| Possible stall or overload | Current > 100 mA | Sound the buzzer and lower the health score by 45 points |
| High vibration, a possible sign of wear or misalignment | Total acceleration ≥ 11.0 m/s² | Sound the buzzer and lower the score by 40 points |
| Enclosure overheating | Temperature > 40 °C | Turn on the fan and buzzer and lower the score by 35 points |
| Supply voltage sag | Bus voltage < 9.0 V | Lower the score by 15 points |

The vibration rule uses total acceleration, which includes gravity. The health score summarizes these prototype rules. A falling score prompts the operator to inspect the motor, while the sensor history helps identify which reading changed first.

## 2. Local Wi-Fi dashboard

A phone or laptop on the motor's Wi-Fi network can display live readings, a health index and a timestamped telemetry table. The operator can cut motor power through the relay, toggle the cooling fan or test the buzzer.

![Local dashboard showing the motor running, a 98% health index, actuator controls and timestamped readings](docs/images/local-dashboard.jpg)

## 3. Remote web application

The ESP32 publishes readings and motor state to Firebase Realtime Database. The hosted **Smart Motor Monitor** app receives those updates in a browser. When the operator changes a control, the command travels back through Firebase to the ESP32, which drives the corresponding output. This allows remote operation across different networks when the ESP32 and browser are online.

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

1. Open `SmartMotor_Firmware/SmartMotor_Firmware.ino` in Arduino IDE. Install the ESP32 board package and the Adafruit INA219, Adafruit MPU6050, Adafruit Unified Sensor, DHT sensor library and LiquidCrystal libraries.
2. For a standard Wi-Fi router, set `USE_ENTERPRISE_WIFI` to `false`. Enter your own network name and password in `STANDARD_SSID` and `STANDARD_PASS` in your local sketch.
3. Select **ESP32 Dev Module**, select the board's COM port and upload. Open Serial Monitor at **115200 baud**. Read the ESP32 IP address from the monitor or LCD.
4. Join the same Wi-Fi network on a phone or laptop and open `http://<ESP32_IP>/`. Alternatively, open `index.html` or the standalone `smart_motor.html`, enter the board's IP and select **Connect**.
5. If the router connection times out after 15 seconds, join **SmartMotor-AP** using the access-point password configured in the sketch, then open `http://192.168.4.1/`.

The hosted app uses a separate Firebase-connected build. For a remote demo, open the team's hosted app, check **Settings → ESP32 online**, then use **Dashboard** for live readings, **Controls** for motor operation and **History** for past readings.

## Project files

| Path | Purpose |
| --- | --- |
| `SmartMotor_Firmware/SmartMotor_Firmware.ino` | ESP32 Arduino sketch for sensing, outputs, Wi-Fi and the local REST API |
| `index.html`, `style.css`, `script.js` | Local dashboard layout, styling and telemetry connection |
| `smart_motor.html` | Standalone copy of the local dashboard, distributed separately |
| `docs/images/` | Hardware photo and interface screenshots from the team's final project report |

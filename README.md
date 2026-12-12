# IoT-Based Predictive Maintenance and Fault Detection System for Industrial Motors

An ESP32 prototype that helps motor operators check readings, spot abnormal conditions and control the motor through a dashboard. We demonstrated live monitoring and remote control to a local motor owner.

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

The ESP32 handles fault detection and alerts on the device. It serves a local Wi-Fi dashboard and supports optional Blynk connectivity.

## Project stages

| Stage | What was demonstrated |
| --- | --- |
| Sensor and circuit testing | The ESP32 sampled the three sensors during a DC motor bench test. The team checked readings on the LCD and Serial Monitor and exercised the buzzer, fan and relay. |
| Local Wi-Fi monitoring | A phone and laptop displayed live readings and a timestamped telemetry log on the same network. The dashboard provided motor, fan and buzzer controls. |
| Firebase dashboard | The report records a hosted dashboard with live status, maintenance tips, history and three language options. The Expo source in this repository requires a compatible device integration for live Firebase telemetry and commands. |

## Prototype circuit and fault detection

![First circuit photo from the project report showing the ESP32, sensors, relay, LCD, buzzer, cooling fan and geared DC motor wired on a mounting board](docs/images/prototype-circuit.jpg)

*Figure 2 of the final project report shows the assembled prototype circuit.*

The ESP32 reads motor current and voltage from an INA219, three-axis acceleration from an MPU6050, and enclosure temperature and humidity from a DHT11. It reports electrical power alongside those measurements. The 16×2 LCD and Serial Monitor show readings during bench testing. The ESP32 compares readings with the prototype thresholds below and operates the buzzer and cooling fan locally.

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

The Expo dashboard shows six live measurements, a motor health index, fault alerts with maintenance tips, and controls for the motor, fan and buzzer. The History tab charts current, temperature and vibration against their alert thresholds. Settings shows the connection status and allows switching between English, Telugu and Hindi.

The app reads live data from `motor/telemetry`, reads recent samples from `motor/history`, and writes operator commands to `motor/commands`. Live operation requires a compatible device integration for those paths. The app uses a vibration alert at **≥11 m/s²** and a low-voltage alert below **9 V**. The checked-in ESP32 sketch uses **≥18 m/s²** for its local vibration alarm. [Expo setup](SmartMotorApp/README.md) · [Firebase paths and alert thresholds](SmartMotorApp/src/firebase.js)

### What a fault looks like

During the recorded normal run, the motor drew **41 mA** at **12 V** and the app showed **98% health (OPTIMAL)**.

![Normal-operation screen with a green status banner and a 98% motor health ring](docs/images/normal-operation.jpg)

In the report's stall test, current crossed the **100 mA** alert threshold while voltage, temperature and vibration stayed within the app's limits. The dashboard highlighted the current card and prompted the operator to cut power and check for a blockage.

| Dashboard reading | Normal operation | Stall test |
| --- | ---: | ---: |
| Motor health | 98% (OPTIMAL) | 55% (DEGRADED) |
| Current | 41 mA | 130 mA |
| Power | 491 mW | 1,570 mW |
| Voltage | 12 V | 12 V |
| Temperature | 28.7 °C | 28.7 °C |
| Total acceleration | 9.71 m/s² | 9.85 m/s² |

![Degraded dashboard showing the 130 mA current alarm and maintenance prompt](docs/images/current-alarm.jpg)

The Settings screen shows the three language options alongside the device connection and the thresholds used to interpret the readings.

![Settings screen showing English, Telugu and Hindi language buttons, ESP32 online status and alert thresholds](docs/images/language-settings.jpg)

## Advantages

- **Local response.** The LCD, buzzer and cooling fan give operators immediate feedback on-site. The ESP32's Wi-Fi hotspot provides a local dashboard when a configured network is unavailable.
- **Fault-specific diagnosis.** Current, vibration and temperature measurements help distinguish a possible stall, excessive vibration and overheating. The dashboard pairs alarms with maintenance tips.
- **Remote visibility and control.** Operators can inspect readings and issue relay, fan and buzzer commands from a phone or laptop. Telemetry history helps them see which measurement changed first.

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

## Source code

- [ESP32 firmware](esp32-firmware/)
- [Standalone Wi-Fi dashboard](iot/)
- [Expo dashboard](SmartMotorApp/)

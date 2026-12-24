[Türkçe](README.md) | **English**

# Predictive Motor Health Monitoring System

An ESP32-S3-based prototype that monitors motor speed, current, angular motion, and temperature; controls the motor through PWM; and sends measurements to a local web interface.

**Status:** A custom PCB was manufactured, and hardware/software integration, sensor, motor control, and protection tests were carried out.

## Purpose and Scope

The system monitors motor operating conditions using thresholds to identify abnormal current, wobble, and temperature conditions. The published firmware uses dynamic thresholds and consecutive fault counting; it does not include a model that predicts remaining time to failure.

The hardware includes an INA219 for current and voltage measurements. The current firmware's web data packet contains RPM, PWM, current, wobble, temperature, thresholds, and status; voltage data is not published.

## System Flow

Sensors and encoder → ESP32-S3 → threshold evaluation / PWM control → WebSocket → web interface.

| Component | Role |
|---|---|
| ESP32-S3 | Sensor acquisition, motor control, and web server |
| MPU6050 | Wobble indicator derived from X/Y angular velocity data |
| INA219 | Current measurement |
| DS18B20 | Temperature measurement |
| TB6612FNG | Motor driver |
| Encoder | RPM calculation; the firmware uses 360 counts per revolution |

## Pin Assignments in the Published Firmware

| Connection | ESP32-S3 GPIO |
|---|---|
| I²C SDA / SCL | 8 / 9 |
| DS18B20 | 1 |
| TB6612 STBY / PWM / IN1 / IN2 | 4 / 5 / 6 / 7 |
| Encoder A / B | 10 / 11 |
| Green / yellow / red LED | 12 / 13 / 14 |

This table shows the firmware's pin assignments. For a different board revision, verify the connections against its schematic.

## Data Acquisition and Protection

- 20 kHz, 8-bit motor PWM control
- 1-second update interval
- Averaging of 10 current samples
- Maximum resultant value across 30 samples of MPU6050 X/Y angular velocities
- Current and wobble thresholds dependent on PWM
- PWM set to zero when a limit is exceeded for five consecutive measurements
- LED and web indicators for normal, warning, and protection states

The prototype temperature threshold is set to 30 °C. This threshold belongs to laboratory protection trials and should not be generalized as an operating limit for other motors.

## Setup

1. Open the [firmware](motor_saglik_kod.ino) in Arduino IDE. The sketch folder and file must be named `motor_saglik_kod`.
2. Select the ESP32-S3 board. The code uses `ledcSetup` and `ledcAttachPin`, so it targets the Arduino-ESP32 2.x API; LEDC changes are required for 3.x.
3. Install the dependencies used by the code: Adafruit INA219, OneWire, DallasTemperature, AsyncTCP, and ESPAsyncWebServer. Wire, WiFi, and LittleFS are included with the ESP32 core. Tested versions of the external libraries are not recorded in the current repository.
4. Place the Chart.js file at the LittleFS root as `/chart.min.js` and upload the filesystem to the board.
5. After uploading the firmware, connect your computer or phone to the ESP32's `Muh_Tas1` network. The example network password is defined in the firmware's Wi-Fi section.
6. Open `http://192.168.4.1` in a browser. The serial monitor displays network and IP information at 115200 baud.

**Missing setup dependency:** The firmware requests `/chart.min.js`, but the file is absent from the current GitHub contents. The chart dependency must be supplied for a new installation. The board's existing LittleFS contents cannot be verified from this repository.

[Arduino-ESP32 2.x → 3.x migration guide](https://docs.espressif.com/projects/arduino-esp32/en/latest/migration_guides/2.x_to_3.0.html) | [Chart.js integration](https://www.chartjs.org/docs/latest/getting-started/integration.html)

## Prototype Measurement

Example operating point included in the portfolio:

| Parameter | Value |
|---|---:|
| PWM | 255 / 255 (full power) |
| Speed | Approximately 625 RPM |
| Current | Approximately 165 mA |
| Wobble indicator | Approximately 1.4 °/s |
| Temperature | Approximately 22 °C |
| System status | Normal |

This table shows a single prototype operating point. It does not provide a success rate for fault detection accuracy across different motors or for long-term reliability.

## My Contribution

I developed the system architecture, selected the components, and designed the schematic and PCB. I wrote the ESP32-S3 firmware for sensor acquisition, encoder-based speed calculation, motor control, threshold evaluation, and protection. I implemented WebSocket communication and the interface with live charts, and carried out integration and prototype testing on the manufactured board.

## Repository Contents

| File | Contents |
|---|---|
| [motor_saglik_kod.ino](motor_saglik_kod.ino) | Embedded firmware and web interface |
| [Muhtas_1.PrjPcb](Muhtas_1.PrjPcb) | Altium project file |
| [Sheet2.SchDoc](Sheet2.SchDoc) | Schematic source |
| [PCB1.PcbDoc](PCB1.PcbDoc) | PCB source |
| CAMtastic files | Existing CAM outputs |

## Images

### Schematic
![Schematic](sematik.png)

### PCB Design
<table>
<tr><td><img src="pcb_2d.png" width="400" alt="PCB 2D view"></td><td><img src="pcb_3d.png" width="400" alt="PCB 3D view"></td></tr>
</table>

### Manufactured Board
<table>
<tr><td><img src="motorsaglik_kart1.jpeg" width="400" alt="Manufactured board"></td><td><img src="motorsaglik_kart2.jpeg" width="400" alt="Another view of the board"></td></tr>
</table>

### Web Interface
![Web interface](motor_web.png)

[Mert Uzun - Project Portfolio](https://github.com/mertuzun41/Projeler/blob/main/README.en.md) | [LinkedIn](https://www.linkedin.com/in/mertuzun41/)

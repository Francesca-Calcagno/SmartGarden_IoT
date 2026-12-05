# Smart Garden: ESP32 irrigation prototype

An ESP32 prototype that controls an irrigation valve using light and water-level readings, with local control from a keypad and remote control through Blynk.

## Team project

Developed together with [nico-occhino](https://github.com/nico-occhino) for the course *IoT-Based Applications for Intelligent Systems* (M.Sc. in Data Science, University of Catania, Prof. Davide Patti). We worked side by side on the whole project.

## How it works

| Mode | Behaviour |
|---|---|
| Automatic (default) | Opens the valve when light is above 80% and closes it below 60%. Closes it if the water level drops below 10%. |
| Manual | The valve is opened and closed from the keypad or the Blynk app. |

In both modes, a software interlock refuses to open the valve when the water level is below 10%.

The gap between the 80% and 60% thresholds (hysteresis) prevents the valve from flickering. Sensor readings are averaged over 10 samples and updated every 2 seconds.

## Hardware

| Component | GPIO |
|---|---|
| ESP32 DOIT DevKit V1 | Main controller |
| Servo SER0053 (valve) | 15 |
| Resistive water level sensor | 35 |
| KY-018 light sensor | 32 |
| 4x4 keypad, rows | 26, 25, 33, 4 |
| 4x4 keypad, columns | 13, 12, 14, 27 |

The servo is powered from a 5V rail and opens to 54 degrees. The board may require CP210x drivers.
## Controls

| Key | Action |
|---|---|
| `A` | Manual mode |
| `B` | Automatic mode |
| `1` | Open valve (manual mode) |
| `0` | Close valve (manual mode) |

## Blynk virtual pins

| Pin | Meaning |
|---|---|
| V0 | Mode (automatic / manual) |
| V1 | Valve command and state |
| V2 | Valve status LED |
| V4 | Water level (%) |
| V5 | Light level (%) |

## Setup

Requires [PlatformIO](https://platformio.org/).

Create `src/secrets.h` (ignored by Git):

```cpp
#define SECRET_BLYNK_TEMPLATE_ID    "YOUR_TEMPLATE_ID"
#define SECRET_BLYNK_TEMPLATE_NAME  "YOUR_TEMPLATE_NAME"
#define SECRET_BLYNK_AUTH_TOKEN     "YOUR_AUTH_TOKEN"
#define SECRET_WIFI_SSID            "YOUR_WIFI_SSID"
#define SECRET_WIFI_PASS            "YOUR_WIFI_PASSWORD"
```

Then build, upload and monitor:

```bash
pio run --target upload
pio device monitor
```

The water sensor must be calibrated through `WATER_SENSOR_MAX` in `src/main.cpp`.

## Limitations and next steps

- In manual mode, an already open valve is not closed automatically if the water runs out.
- A network connection is required at startup.
- Irrigation is triggered by light; soil moisture sensing is not implemented.
- Possible improvements: capacitive soil moisture sensors, deep sleep and solar power.

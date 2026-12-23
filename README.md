# Weather Station

A live IoT weather station: an ESP8266 reads temperature and humidity, shows them on its OLED screen and publishes them over MQTT to a web dashboard and an Android app.

**[Open the live dashboard](https://danger-khan.github.io/Weather-Station/)** (it shows values only while a station is publishing)

```
DHT11 -> ESP8266 (OLED) -> broker.hivemq.com -> web dashboard (GitHub Pages)
                                             -> Android app
```

## What's here

| Path | Contents |
|---|---|
| `Weather_Station.ino` | ESP8266 firmware (also has an ESP32 Wi-Fi include; the client ID code is ESP8266 only) |
| `index.html` | Web dashboard: temperature, humidity, rain, battery and a trend chart |
| `APK/` | Android app (Kotlin, Jetpack Compose) and a debug APK |

## Hardware

| Part | Pin | GPIO |
|---|---|---|
| DHT11 data | D4 | 2 |
| OLED SDA (on-board) | D6 | 14 |
| OLED SCL (on-board) | D5 | 12 |

## Flash the firmware

1. In the Arduino IDE, install these libraries: **ESP8266 and ESP32 OLED driver** (ThingPulse), **DHT sensor library** (Adafruit) and **PubSubClient** (Nick O'Leary).
2. Open `Weather_Station.ino`.
3. Replace `YOUR_WIFI_SSID` and `YOUR_WIFI_PASSWORD` with your network details. Do not commit real values.
4. Select **NodeMCU 1.0 (ESP-12E Module)** and upload.

## MQTT

| Setting | Value |
|---|---|
| Broker | `broker.hivemq.com` |
| Port | `1883` (firmware, Android app), `8884` with path `/mqtt` (web, secure WebSocket) |
| Topic | `Danger-Khan/Weather-Station/telemetry` |
| Interval | every 3 seconds |

```json
{ "temperature": 28, "humidity": 65 }
```

The dashboard and app also read optional `rain` (true/false) and `battery` (percent) keys from the same topic. The firmware in this repository does not send them, so those two cards stay empty or at their defaults. A separate rain-gauge sketch is not included.

This is a **public broker**: anyone who knows the topic can read the readings or publish to it. Use a private broker for anything that matters.

## Android app

The app has a live dashboard with configurable modules, saved readings, and settings for the broker, port and topic. A debug build is in `APK/`.

## Licence

[GNU GPL v3](LICENSE)

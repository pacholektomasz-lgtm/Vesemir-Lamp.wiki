# Web interface

The page is built into the firmware and served by the lamp
(`http://<lamp-ip>/`). Switches at the top: **PL / EN** and **Light / Dark**
(by default they follow the browser settings; your choice is remembered).

| Tab | |
|---|---|
| **Light** | preview, R/G/B and brightness sliders (live), preset colours, custom colour, effects |
| **Wi-Fi** | nearby networks, SSID, password (empty = unchanged for the same network) |
| **MQTT** | server, port, base topic, user, password (empty = unchanged) |
| **Device** | name, MQTT name (client ID), Home Assistant name, custom MAC |
| **Update** | firmware upload (`.bin`) and your own `index.html` |

Fields you are editing get an orange border and are not overwritten by the
state refresh (every 2 s) until you save them.

Fallback OTA page, independent of `index.html`: **`/ota`**.

## Login

Saving MQTT and device settings, OTA and web page upload require
**HTTP Basic auth** – user `admin` (default) and the password set in
`menuconfig` at build time. Controlling the light needs no login.

## HTTP API

| Method | Path | Parameters | Auth |
|---|---|---|---|
| GET | `/state` | – (JSON state) | – |
| POST | `/setmode` | `mode` = STATIC, FIRE, SLOW_FIRE, RAINBOW, ROLLING_YELLOW, RANDOM_GREEN | – |
| POST | `/preset` | `r`, `g`, `b` | – |
| POST | `/saveled` | `r`, `g`, `b`, `brightness`, `led_enabled` | – |
| POST | `/toggleled` | – | – |
| POST | `/savewifi` | `ssid`, `pass` | ✔ (except on the setup network) |
| POST | `/savemqtt` | `mqtt_server`, `mqtt_port`, `mqtt_topic`, `mqtt_user`, `mqtt_password`, `mqtt_password_clear` | ✔ |
| POST | `/savesettings` | `device_name`, `mqtt_device_name`, `ha_device_name`, `custom_mac` | ✔ |
| POST | `/update` | firmware file (raw body or multipart) | ✔ |
| POST | `/uploadindex` | `index.html` file (raw body or multipart) | ✔ |
| GET | `/ota` | fallback OTA page | ✔ |

Forms: `application/x-www-form-urlencoded` or `multipart/form-data`.

Example:

```bash
curl http://192.168.1.50/state
curl -X POST -d "mode=FIRE" http://192.168.1.50/setmode
curl -X POST -d "r=255&g=90&b=0" http://192.168.1.50/preset
curl -u admin:PASSWORD --data-binary @build/VesemirIDF.bin \
     -H "Content-Type: application/octet-stream" http://192.168.1.50/update
```

## Your own `index.html`

A file uploaded through **Update → Web interface** goes to SPIFFS and takes
precedence over the built-in page. The page can use placeholders filled in by
the lamp, e.g. `%DEVICE_NAME%`, `%R%`, `%G%`, `%B%`, `%BRIGHT%`,
`%MODE_NAME%`, `%WIFI_OPTIONS%`, `%MQTT_TOPIC%`, `%BUILD_DATE_TIME%`.
Passwords are never inserted into the page.

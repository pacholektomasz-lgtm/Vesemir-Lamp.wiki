# Serial console

The console runs on **USB-C** (USB-Serial-JTAG), 115200 baud – e.g.
`idf.py -p COM4 monitor`, PuTTY or the serial monitor in VS Code. System logs
and commands share the same cable.

| Command | Action |
|---|---|
| `help` | list of commands |
| `status` | name, MAC, version, uptime, Wi-Fi, AP, MQTT, light state |
| `tasks` | free memory and unused stack of every FreeRTOS task |
| `reboot` | save state and restart |
| `on` / `off` | turn the light on / off |
| `static`, `fire`, `slow_fire`, `rainbow`, `rolling_yellow`, `random_green` | effect |
| `red`, `yellow`, `orange`, `pink`, `green`, `blue` | preset colour |
| `color R G B` | custom colour, e.g. `color 255 80 0` |
| `brightness N` | brightness 0–255 |

Example `status`:

```
=== Vesemir status ===
Device name: Vesemir
MAC:         AA:BB:CC:DD:EE:FF (factory)
Build:       Nov 28 2026 14:54:13 (1, IDF v5.5.1)
Uptime:      34 s
WiFi STA:    connected 192.168.1.50 (-41 dBm)
Setup AP:    off
MQTT:        connected (192.168.1.10)
LED power:   ON
LED mode:    STATIC
Color:       255,120,20
Brightness:  255
```

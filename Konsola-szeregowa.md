# Konsola szeregowa

Konsola działa na **USB-C** (USB-Serial-JTAG), 115200 bd – np.
`idf.py -p COM4 monitor`, PuTTY albo monitor portu szeregowego w VS Code.
Logi systemu i komendy idą tym samym kablem.

| Komenda | Działanie |
|---|---|
| `help` | lista komend |
| `status` | nazwa, MAC, wersja, czas pracy, Wi-Fi, AP, MQTT, stan światła |
| `tasks` | wolna pamięć i zapas stosu każdego zadania FreeRTOS |
| `reboot` | zapis stanu i restart |
| `on` / `off` | włącz / wyłącz światło |
| `static`, `fire`, `slow_fire`, `rainbow`, `rolling_yellow`, `random_green` | efekt |
| `red`, `yellow`, `orange`, `pink`, `green`, `blue` | gotowy kolor |
| `color R G B` | własny kolor, np. `color 255 80 0` |
| `brightness N` | jasność 0–255 |

Przykład `status`:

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

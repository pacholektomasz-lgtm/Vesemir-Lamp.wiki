# Firmware architecture

The firmware is written in C++ on **ESP-IDF 5.5** and runs on **FreeRTOS**.
Code: [`firmware/`](https://github.com/pacholektomasz-lgtm/Vesemir-Lamp/tree/main/firmware).

## FreeRTOS tasks

| Task | Core | Priority | Role |
|---|---|---|---|
| `led` | 1 | 5 | sole owner of the WS2812 strip (RMT): effects, blinks, restart |
| `wifi_sup` | 0 | 4 | Wi-Fi events, reconnect with back-off, setup network, captive portal, scan |
| `httpd` | 0 | 5 | web page, API, OTA |
| `mqtt_task` | – | 5 | esp-mqtt client |
| `dns` | 0 | 3 | captive-portal DNS |
| `console` | – | 2 | commands over USB |
| `Tmr Svc` | – | – | delayed write of the LED state to NVS |

```
          ┌────────── app_state (mutex) ──────────┐
 httpd ──►│ LedState: r,g,b,brightness,on,effect  │──► listeners:
 mqtt  ──►│ DeviceConfig: Wi-Fi, MQTT, names, MAC │     • led   (queue → render)
 console─►│                                       │     • mqtt  (publish state)
          └───────────────────────────────────────┘     • timer (NVS write after 3 s)
```

### Design rules

- **One owner per peripheral** – only the `led` task touches the LEDs; others
  change the state, and `led` gets a queue message and renders the next frame.
- **Shared state behind a mutex** – `app_state` returns copies; nobody keeps
  pointers to global variables.
- **Short event handlers** – Wi-Fi/IP event handlers run in the system task
  `sys_evt` (small stack), so they only set flags; all the work is done by
  `wifi_sup`.
- **Nothing blocks the web server** – the Wi-Fi scan is asynchronous, the
  restart after OTA is done by the `led` task once the response is sent.
- **Fewer flash writes** – colour/brightness changes are written to NVS 3 s
  after the last change.

## Modules

| File | Role |
|---|---|
| `main.cpp` | start-up, OTA image confirmation after 60 s |
| `app_state.*` | LED state + configuration, mutex, listeners |
| `storage.*` | NVS – namespaces `lamp`, `wifi`, `mqtt`, `settings` |
| `ws2812.*` | WS2812 driver on RMT (10 MHz, "simple" encoder) |
| `led_control.*` | LED task and effects |
| `wifi_manager.*` | STA + setup network (AP+STA) |
| `captive_dns.*` | captive-portal DNS server |
| `web_server.*` | `esp_http_server`, templates, authentication, OTA, upload |
| `mqtt_manager.*` | MQTT, Home Assistant discovery (JSON schema) |
| `console.*` | serial console |
| `web/index.html`, `web/ota.html` | pages built into the firmware |

## Effects

| Effect | Description | Frame |
|---|---|---|
| STATIC | fixed colour × brightness | – |
| FIRE | red with random flicker and yellow sparks | 28–75 ms |
| SLOW_FIRE | deeper red, fewer sparks | 120–230 ms |
| RAINBOW | a single LED runs around the colour wheel | 95 ms |
| ROLLING_YELLOW | yellow wave with a "tail" | 120 ms |
| RANDOM_GREEN | flowing green gradient | 65 ms |

## Flash layout (4 MB)

| Partition | Offset | Size | |
|---|---|---|---|
| nvs | 0x9000 | 20 KB | settings |
| otadata | 0xE000 | 8 KB | selects the active app |
| app0 / app1 | 0x10000 / 0x150000 | 2 × 1.25 MB | OTA A/B |
| spiffs | 0x290000 | 1.4 MB | your own `index.html` |
| coredump | 0x3F0000 | 64 KB | crash dump |

## OTA and rollback

After OTA the new image boots in the "pending verification" state. It is
confirmed only after **60 s** of correct operation. If the firmware gets into a
restart loop earlier, the bootloader goes back to the previous version on the
next boot.

## Build configuration (`idf.py menuconfig` → *Vesemir lamp*)

| Option | Default |
|---|---|
| WS2812 data GPIO | 38 |
| Number of LEDs | 8 |
| Default Wi-Fi network (SSID/password) | empty |
| Setup network SSID / password | `esp32-lamp` / empty (open) |
| Setup network IP | `192.168.0.1` |
| Admin user / password | `admin` / **required** |
| Time without Wi-Fi before the AP starts | 30 s |
| LED state save delay | 3000 ms |

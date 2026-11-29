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

## Block diagram

Data flow: every input task changes the shared state, and the state change
fans out to the consumers. Nobody but the `led` task touches the LEDs.

```mermaid
flowchart LR
  subgraph EXT["Outside world"]
    BROWSER["Browser / phone"]
    BROKER["MQTT broker<br/>⇄ Home Assistant"]
    PC["PC on USB-C<br/>idf.py / terminal"]
  end

  subgraph IN["Input tasks"]
    HTTPD["<b>httpd</b><br/>web_server<br/>web UI · REST · OTA"]
    MQTT["<b>mqtt_task</b><br/>mqtt_manager<br/>commands · HA discovery"]
    CONSOLE["<b>console</b><br/>serial commands"]
  end

  STATE{{"<b>app_state</b><br/>LedState + DeviceConfig<br/>FreeRTOS mutex"}}

  subgraph OUT["Output tasks"]
    LED["<b>led</b><br/>led_control<br/>effects · blinks · restart"]
    TMR["<b>Tmr Svc</b><br/>save 3 s after<br/>the last change"]
  end

  subgraph HW["ESP32-S3 hardware"]
    LEDS["RMT → 8 × WS2812B<br/>GPIO38"]
    FLASH[("Flash<br/>NVS · SPIFFS · app0/app1")]
  end

  BROWSER -- "HTTP" --> HTTPD
  BROKER -- "set/…" --> MQTT
  PC -- "commands" --> CONSOLE

  HTTPD -- "update_led()" --> STATE
  MQTT -- "update_led()" --> STATE
  CONSOLE -- "update_led()" --> STATE

  STATE -- "queue msg" --> LED
  STATE -- "xTimerReset" --> TMR
  STATE -. "listener: publish state/…" .-> MQTT

  LED --> LEDS
  TMR -- "storage: NVS" --> FLASH
  HTTPD -. "OTA image" .-> FLASH
```

## Network side

Wi-Fi events arrive in the system event task, which has a small stack – the
handlers only set flags and wake `wifi_sup`, which does the actual work.

```mermaid
flowchart LR
  RADIO["Wi-Fi radio<br/>STA + AP"] -- "events" --> SYSEVT["<b>sys_evt</b><br/>event loop<br/>sets flags only"]
  SYSEVT -- "xTaskNotify" --> WIFI["<b>wifi_sup</b><br/>wifi_manager<br/>reconnect · setup AP · scan"]
  WIFI -- "esp_wifi_*" --> RADIO
  WIFI -- "AP started" --> DNS["<b>dns</b><br/>captive_dns"]
  WIFI -- "status blinks" --> LED["<b>led</b> task"]
  PHONE["Phone on<br/>esp32-lamp"] -- "DNS :53" --> DNS
  PHONE -- "HTTP → 192.168.0.1" --> HTTPD["<b>httpd</b>"]
  HTTPD -- "scan results" --> WIFI
```

## What happens when you move a slider

```mermaid
sequenceDiagram
  autonumber
  participant B as Browser
  participant H as httpd
  participant S as app_state (mutex)
  participant L as led task
  participant M as mqtt_task
  participant T as Tmr Svc
  participant N as NVS

  B->>H: POST /saveled r,g,b,brightness
  H->>S: update_led(fn)
  Note over S: lock → change copy → unlock
  S-->>L: queue: StateChanged
  S-->>M: enqueue state/json, state/* (retained)
  S-->>T: xTimerReset(3 s)
  H-->>B: 200 "LED saved"
  L->>L: read state copy, render frame (RMT)
  M->>M: send to broker → Home Assistant updates
  Note over T: no more changes for 3 s
  T->>N: save_led() – one flash write
```

## Wi-Fi supervisor

```mermaid
stateDiagram-v2
  state "Setup AP (esp32-lamp, 192.168.0.1)" as SetupAP
  state "AP + STA (setup AP on, still retrying)" as APplusSTA
  [*] --> Connecting: saved Wi-Fi
  [*] --> SetupAP: no saved Wi-Fi
  Connecting --> Connected: GOT_IP (blink green)
  Connecting --> Connecting: retry, back-off 2 → 30 s
  Connecting --> APplusSTA: 30 s without Wi-Fi (blink red)
  Connected --> Connecting: disconnected
  APplusSTA --> Connected: GOT_IP, AP off after 60 s with no AP clients
  SetupAP --> [*]: Wi-Fi saved → restart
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

# Vesemir Lamp

Vesemir is a round board (approx. Ø 60 mm) with an **ESP32-S3** microcontroller
and eight **WS2812B** LEDs, designed as the "heart" of a lamp. The lamp joins
your home Wi-Fi, has its own web page, talks to **Home Assistant** over MQTT
and updates itself over the network.

![Lamp](https://raw.githubusercontent.com/pacholektomasz-lgtm/Vesemir-Lamp/main/docs/images/lamp.jpg)

## How it works – in one paragraph

The lamp is powered from USB-C. The ESP32-S3 drives a chain of 8 WS2812B LEDs
through the RMT peripheral, and everything runs on **FreeRTOS** (ESP-IDF 5.5):
separate tasks take care of the light, Wi-Fi, the web server, MQTT and the
console. Settings (colour, brightness, effect, Wi-Fi, MQTT, name) are stored in
NVS and survive a power cut. If the lamp cannot connect to Wi-Fi, after 30 s it
starts its own `esp32-lamp` network, where your phone opens the setup page
automatically.

## Contents

| Page | About |
|---|---|
| [[Hardware]] | board, power supply, ESP32-S3, LEDs, connectors, pins |
| [[Getting started|Getting-Started]] | connecting to Wi-Fi from a phone |
| [[Web interface|Web-Interface]] | the lamp's web page, HTTP API |
| [[MQTT and Home Assistant|MQTT-and-Home-Assistant]] | topics, discovery, examples |
| [[Firmware architecture|Firmware-Architecture]] | FreeRTOS tasks, modules, data flow |
| [[Building and flashing|Building-and-Flashing]] | ESP-IDF, VS Code, USB, OTA |
| [[Serial console|Serial-Console]] | commands over USB |
| [[Troubleshooting]] | common problems |

## Main features

- RGB colour, brightness 0–255, effects: **Static, Fire, Slow fire, Rainbow,
  Rolling yellow, Green flow**
- web page served by the lamp – English/Polish, light and dark theme, works
  without internet access
- Home Assistant: one light entity with brightness, colour and effects
- OTA from the browser with automatic rollback to the previous version
- flashing over USB-C without jumpers or buttons
- delayed settings writes to flash (saves the flash while dragging sliders)

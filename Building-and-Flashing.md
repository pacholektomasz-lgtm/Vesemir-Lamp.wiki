# Building and flashing

## Requirements

- **ESP-IDF 5.5** (Espressif installer or the *ESP-IDF* extension for VS Code)
- a USB-C cable to the lamp

## Building

```bash
git clone https://github.com/pacholektomasz-lgtm/Vesemir-Lamp.git
cd Vesemir-Lamp/firmware
idf.py set-target esp32s3
idf.py menuconfig      # Vesemir lamp -> Web admin password
idf.py build
```

The build **intentionally fails** until you set an admin password – a public
default password would let anybody on the network flash their own firmware.

### VS Code

1. Open the `firmware` folder in VS Code with the Espressif ESP-IDF extension.
2. In the status bar pick target **esp32s3** and the lamp's COM port.
3. *ESP-IDF: SDK Configuration Editor* → *Vesemir lamp* → password.
4. *ESP-IDF: Build*, *Flash*, *Monitor*.

## Flashing over USB – no jumpers

The lamp's USB-C connector is the ESP32-S3 built-in **USB-Serial-JTAG**.
`esptool` uses it to switch the chip into download mode by itself, so:

```bash
idf.py -p COM4 flash monitor
```

works without the BOOT jumper – **even when the firmware is stuck in a restart
loop**, because the switch is done by the hardware and the ROM, not by the
application.

If the chip stays in download mode (the console shows
`boot:0x0 ... waiting for download`), start the firmware without touching the
board:

```bash
python -m esptool --chip esp32s3 -p COM4 --before no_reset --after hard_reset run
```

### BOOT jumper (P1) – last resort

When USB does not respond at all (e.g. other firmware disabled USB-Serial-JTAG):
short BOOT0 to GND on connector P1, power the board, flash the firmware,
remove the jumper and reset.

## Over-the-air update (OTA)

1. `idf.py build` → `build/VesemirIDF.bin`.
2. Lamp page → **Update** → pick the file → **Upload firmware**
   (or the fallback page `http://<ip>/ota`).
3. Log in as `admin` with your password.
4. The lamp blinks blue twice and restarts with the new version.

After OTA the new firmware has **60 s** to prove it works – otherwise the
bootloader goes back to the previous version.

From the command line:

```bash
curl -u admin:PASSWORD --data-binary @build/VesemirIDF.bin \
     -H "Content-Type: application/octet-stream" http://<ip>/update
```

## Migrating from the old Arduino firmware (VesemirOTAv5)

- the NVS partition and keys are the same → Wi-Fi, MQTT and LED settings are kept,
- the `spiffs` partition (formerly LittleFS) is formatted on first boot – until
  you upload your own page, the built-in one is used,
- the old firmware used TinyUSB (a different COM port) – the **first** flash
  needs the BOOT jumper, later ones do not.

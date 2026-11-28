# Troubleshooting

### `192.168.0.1` does not open (phone connected to `esp32-lamp`)

The phone decided the network has "no internet" and sends traffic over mobile
data. Wait for the *Sign in to network* notification, or choose *Stay
connected* / temporarily turn off mobile data.

### The lamp does not connect to Wi-Fi

- make sure the network is 2.4 GHz (the ESP32-S3 does not support 5 GHz),
- the WPA password must be 8–63 characters long,
- after 30 s without Wi-Fi the `esp32-lamp` network comes back – saved
  credentials are not lost.

### No brightness control in Home Assistant

The lamp uses the JSON schema with `supported_color_modes: ["rgb"]`. If a
dashboard tile has no slider, add the *Light brightness* feature when editing
the card. Remove old, unavailable Vesemir devices from earlier firmware
versions.

### The lamp keeps restarting

1. Connect USB-C and open the monitor (`idf.py -p COM4 monitor`).
2. Look for `Guru Meditation`, `stack overflow`, `assert failed` and `Backtrace`.
3. Flash working firmware over USB – no BOOT jumper needed
   (see [[Building and flashing|Building-and-Flashing]]).

After OTA the bootloader goes back to the previous version by itself if the
new one crashes within 60 s.

### `waiting for download` on the console

The chip is waiting in download mode (BOOT jumper fitted, or a reset over USB
with DTR asserted). Remove the jumper or run:

```bash
python -m esptool --chip esp32s3 -p COM4 --before no_reset --after hard_reset run
```

### `Could not open COMx, the port is busy`

Another program holds the port (PuTTY, a serial monitor, a second `idf.py`
session). Close it and try again.

### The build fails with an admin password error

This is intentional – set the password: `idf.py menuconfig` → *Vesemir lamp* →
*Web admin password*.

### Forgotten admin password

The password is part of the firmware – build the firmware with a new password
and flash it over USB.

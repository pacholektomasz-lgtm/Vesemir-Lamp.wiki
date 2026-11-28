# Getting started

## 1. Power

Plug the lamp into a charger or a computer with a USB-C cable. The LEDs light
up with the last saved colour (factory default: warm orange 255,120,20).

## 2. The `esp32-lamp` setup network

If the lamp has no saved Wi-Fi network, or cannot connect to it for **30 s**,
it:

- blinks red 5 times,
- starts the open network **`esp32-lamp`** (lamp address **`192.168.0.1`**),
- keeps trying to connect to the saved network in the background.

## 3. Setup from a phone

1. Connect your phone to the `esp32-lamp` network.
2. The phone should show **"Sign in to network"** and open the lamp's page
   by itself (captive portal). If it does not, open `http://192.168.0.1`.
3. **Wi-Fi** tab → pick your network from the list, enter the password →
   **Save and connect**.
4. The lamp blinks blue 5 times, restarts, and blinks green 5 times once it is
   connected.

You can find the lamp's address on your home network in your router (host
name = device name) or on the USB console (`status` command).

> On the setup network, saving Wi-Fi does not require the admin password (the
> phone's captive-portal window cannot show the login prompt). All other
> settings, OTA and web page upload require the `admin` login and the password
> set when the firmware was built.

## 4. Once the lamp is on your network

- the `esp32-lamp` network turns itself off after about a minute of stable
  connection (if nobody is connected to it),
- after losing Wi-Fi for 30 s the setup network comes back automatically – the
  saved Wi-Fi credentials are **not erased**.

## Blink colours

| Colour | Meaning |
|---|---|
| 5 × green | connected to Wi-Fi |
| 5 × red | no Wi-Fi, starting the `esp32-lamp` network |
| 5 × blue | Wi-Fi saved, restarting |
| 4 × cyan | device settings saved, restarting |
| 2 × blue | OTA finished, restarting |

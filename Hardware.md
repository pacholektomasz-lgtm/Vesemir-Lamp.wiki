# Hardware

The board design (Altium Designer) lives in the
[`hardware/`](https://github.com/pacholektomasz-lgtm/Vesemir-Lamp/tree/main/hardware)
folder: schematics, PCB, BOM, Gerbers and PDFs.

| File | |
|---|---|
| `Schematic_Vesemir.pdf` | schematic (4 sheets) |
| `Vesemir_PCB_Assembly.pdf` | assembly drawing |
| `Gerber_Vesemir.zip` | manufacturing files |
| `Vesemir.PrjPcb` | Altium project (`BlockDiagram`, `PS`, `UC`, `LED`, `PCB`) |
| `Vesemir.BomDoc` | bill of materials |

![Assembled board](https://raw.githubusercontent.com/pacholektomasz-lgtm/Vesemir-Lamp/main/docs/images/pcb-assembled-top.jpg)

## Block diagram

```
USB-C ──VBUS 5V──► D2 PMEG6030 ──► POWER_INPUT_D (~4.7 V) ──► 8 × WS2812B
  │                                    │
  │                                    └──► TPS562201 ──► 3.3 V ──► ESP32-S3, flash
  └──D+/D-──► ESP32-S3 GPIO19/20 (USB-Serial-JTAG)
                    │
                    └── GPIO38 ──► DIN of the WS2812B chain
```

## Power supply (PS sheet)

- input: **USB-C** (Molex 213083) with 5.1 kΩ CC resistors – 5 V from any USB-C charger
- **D2 PMEG6030ELP** (Schottky) – reverse-current protection; behind the diode
  is the `POWER_INPUT_D` rail that powers the LEDs
- **U1 TPS562201** – 2 A step-down converter, 3.3 V
  (`Vout = 0.768 × (1 + 33.2k/10k) ≈ 3.30 V`), 4.7 µH DFE322520 inductor,
  EN delay ≈ 1 ms (10 kΩ × 100 nF)
- generous input and output capacitance, 10 µF + 100 nF

## Microcontroller (UC sheet)

- **ESP32-S3** in a QFN56 package (no module), **40 MHz** ABM8 crystal,
  external **W25Q64** flash (8 MB; the firmware uses 4 MB)
- on-board antenna with a matching network (π, 0 Ω parts for tuning)
- **USB D-/D+ → GPIO19/GPIO20**: built-in USB-Serial-JTAG – console, flashing, debugging
- `EN` with RC (1 kΩ / 100 nF), `GPIO0` (BOOT0) and `GPIO46` (BOOT1) with
  resistors, routed to connector P1

| Mode | BOOT0 (GPIO0) | BOOT1 (GPIO46) |
|---|---|---|
| boot from flash (default) | 1 | any |
| download mode | 0 | 0 |
| invalid | 0 | 1 |

### Pins

| GPIO | Function |
|---|---|
| 38 | WS2812B DIN (through 0 Ω) |
| 19 / 20 | USB D- / D+ |
| 0 | BOOT0 |
| 46 | BOOT1 |
| 43 / 44 | U0TXD / U0RXD (connector P1) |
| 39–42, 21 | JTAG MTCK/MTDO/MTDI/MTMS (connector P2) |
| 15 / 16 / 17 | encoder A / B / SW (routed out, not used by the firmware) |
| 18 | LED1 (status) |
| 11 / 12 / 13 | SPI2 MOSI / SCLK / MISO (spare) |

## LEDs (LED sheet)

8 × **WS2812B** daisy-chained (U4–U11), each with its own 100 nF, DOUT→DIN
links through 0 Ω resistors. Powered from `POWER_INPUT_D`, data signal from
GPIO38 (3.3 V level). Colour order: **GRB**.

## Connectors on the bottom

![Bottom of the board](https://raw.githubusercontent.com/pacholektomasz-lgtm/Vesemir-Lamp/main/docs/images/pcb-assembled-bottom.jpg)

- **P1 (2×3)** – UART0 (TX/RX), EN, BOOT0, BOOT1, GND: a BOOT0–GND jumper
  forces download mode (usually not needed with the ESP-IDF firmware – see
  [[Building and flashing|Building-and-Flashing]])
- **P2 (2×5)** – JTAG (MTMS, MTCK, MTDO, MTDI, 3.3 V, GND)
- two M3 holes for standoffs

## Bare PCB

| Top | Bottom |
|---|---|
| ![top](https://raw.githubusercontent.com/pacholektomasz-lgtm/Vesemir-Lamp/main/docs/images/pcb-bare-top.jpg) | ![bottom](https://raw.githubusercontent.com/pacholektomasz-lgtm/Vesemir-Lamp/main/docs/images/pcb-bare-bottom.jpg) |

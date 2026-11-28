# Sprzęt

Projekt płytki (Altium Designer) jest w folderze
[`hardware/`](https://github.com/pacholektomasz-lgtm/Vesemir-Lamp/tree/main/hardware):
schematy, PCB, BOM, Gerbery i PDF-y.

| Plik | |
|---|---|
| `Schematic_Vesemir.pdf` | schemat (4 arkusze) |
| `Vesemir_PCB_Assembly.pdf` | rysunek montażowy |
| `Gerber_Vesemir.zip` | pliki produkcyjne |
| `Vesemir.PrjPcb` | projekt Altium (`BlockDiagram`, `PS`, `UC`, `LED`, `PCB`) |
| `Vesemir.BomDoc` | lista materiałów |

![Zmontowana płytka](https://raw.githubusercontent.com/pacholektomasz-lgtm/Vesemir-Lamp/main/docs/images/pcb-assembled-top.jpg)

## Schemat blokowy

```
USB-C ──VBUS 5V──► D2 PMEG6030 ──► POWER_INPUT_D (~4,7 V) ──► 8 × WS2812B
  │                                    │
  │                                    └──► TPS562201 ──► 3,3 V ──► ESP32-S3, flash
  └──D+/D-──► ESP32-S3 GPIO19/20 (USB-Serial-JTAG)
                    │
                    └── GPIO38 ──► DIN łańcucha WS2812B
```

## Zasilanie (arkusz PS)

- wejście: **USB-C** (Molex 213083), rezystory CC 5,1 kΩ – źródło 5 V z dowolnej ładowarki USB-C
- **D2 PMEG6030ELP** (Schottky) – zabezpieczenie przed prądem wstecznym;
  za diodą jest szyna `POWER_INPUT_D`, z której zasilane są diody LED
- **U1 TPS562201** – przetwornica step-down 2 A, 3,3 V
  (`Vout = 0,768 × (1 + 33,2k/10k) ≈ 3,30 V`), cewka 4,7 µH DFE322520,
  opóźnienie EN ≈ 1 ms (10 kΩ × 100 nF)
- duże pojemności wejściowe i wyjściowe 10 µF + 100 nF

## Mikrokontroler (arkusz UC)

- **ESP32-S3** w obudowie QFN56 (bez modułu), kwarc **40 MHz** ABM8,
  zewnętrzny flash **W25Q64** (8 MB; firmware używa 4 MB)
- antena na płytce z siecią dopasowującą (π, elementy 0 Ω do strojenia)
- **USB D-/D+ → GPIO19/GPIO20**: wbudowany USB-Serial-JTAG – konsola, wgrywanie, debug
- `EN` z RC (1 kΩ / 100 nF), `GPIO0` (BOOT0) i `GPIO46` (BOOT1) z rezystorami
  i wyprowadzone na złącze P1

| Tryb | BOOT0 (GPIO0) | BOOT1 (GPIO46) |
|---|---|---|
| start z flash (domyślnie) | 1 | dowolny |
| tryb pobierania (download) | 0 | 0 |
| niedozwolony | 0 | 1 |

### Piny

| GPIO | Funkcja |
|---|---|
| 38 | DIN diod WS2812B (przez 0 Ω) |
| 19 / 20 | USB D- / D+ |
| 0 | BOOT0 |
| 46 | BOOT1 |
| 43 / 44 | U0TXD / U0RXD (złącze P1) |
| 39–42, 21 | JTAG MTCK/MTDO/MTDI/MTMS (złącze P2) |
| 15 / 16 / 17 | enkoder A / B / SW (wyprowadzone, firmware ich nie używa) |
| 18 | dioda LED1 (statusowa) |
| 11 / 12 / 13 | SPI2 MOSI / SCLK / MISO (rezerwa) |

## Diody (arkusz LED)

8 × **WS2812B** w łańcuchu (U4–U11), każda ze swoim 100 nF, połączenia
DOUT→DIN przez rezystory 0 Ω. Zasilanie z `POWER_INPUT_D`, sygnał danych
z GPIO38 (poziom 3,3 V). Kolejność kolorów: **GRB**.

## Złącza od spodu

![Spód płytki](https://raw.githubusercontent.com/pacholektomasz-lgtm/Vesemir-Lamp/main/docs/images/pcb-assembled-bottom.jpg)

- **P1 (2×3)** – UART0 (TX/RX), EN, BOOT0, BOOT1, GND: zworka BOOT0–GND
  wymusza tryb pobierania (przy firmware ESP-IDF zwykle niepotrzebna – patrz
  [[Budowanie i wgrywanie|Budowanie-i-wgrywanie]])
- **P2 (2×5)** – JTAG (MTMS, MTCK, MTDO, MTDI, 3,3 V, GND)
- dwa otwory M3 na dystanse

## Gołe PCB

| Góra | Dół |
|---|---|
| ![top](https://raw.githubusercontent.com/pacholektomasz-lgtm/Vesemir-Lamp/main/docs/images/pcb-bare-top.jpg) | ![bottom](https://raw.githubusercontent.com/pacholektomasz-lgtm/Vesemir-Lamp/main/docs/images/pcb-bare-bottom.jpg) |

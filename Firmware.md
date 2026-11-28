# Firmware – architektura

Firmware jest napisany w C++ na **ESP-IDF 5.5** i działa na **FreeRTOS**.
Kod: [`firmware/`](https://github.com/pacholektomasz-lgtm/Vesemir-Lamp/tree/main/firmware).

## Zadania FreeRTOS

| Zadanie | Rdzeń | Priorytet | Rola |
|---|---|---|---|
| `led` | 1 | 5 | jedyny właściciel paska WS2812 (RMT): efekty, mruganie, restart |
| `wifi_sup` | 0 | 4 | zdarzenia Wi-Fi, ponowne łączenie z back-off, sieć konfiguracyjna, portal, skan |
| `httpd` | 0 | 5 | strona WWW, API, OTA |
| `mqtt_task` | – | 5 | klient esp-mqtt |
| `dns` | 0 | 3 | DNS portalu przechwytującego |
| `console` | – | 2 | komendy przez USB |
| `Tmr Svc` | – | – | opóźniony zapis stanu LED do NVS |

```
          ┌────────── app_state (mutex) ──────────┐
 httpd ──►│ LedState: r,g,b,jasność,on,efekt      │──► nasłuchiwacze:
 mqtt  ──►│ DeviceConfig: Wi-Fi, MQTT, nazwy, MAC │     • led   (kolejka → render)
 console─►│                                       │     • mqtt  (publikacja stanu)
          └───────────────────────────────────────┘     • timer (zapis NVS po 3 s)
```

### Zasady

- **Jeden właściciel sprzętu** – tylko zadanie `led` dotyka diod; inni
  zmieniają stan, a `led` dostaje komunikat w kolejce i rysuje kolejną klatkę.
- **Wspólny stan pod mutexem** – `app_state` zwraca kopie, nikt nie trzyma
  wskaźników do globalnych zmiennych.
- **Krótkie handlery zdarzeń** – obsługa zdarzeń Wi-Fi/IP działa w systemowym
  zadaniu `sys_evt` (mały stos), więc tylko ustawia flagi; całą pracę wykonuje
  `wifi_sup`.
- **Nic nie blokuje serwera WWW** – skan Wi-Fi jest asynchroniczny, restart
  po OTA wykonuje zadanie `led` po wysłaniu odpowiedzi.
- **Mniej zapisów do flash** – zmiany koloru/jasności są zapisywane do NVS
  3 s po ostatniej zmianie.

## Moduły

| Plik | Rola |
|---|---|
| `main.cpp` | start, potwierdzenie obrazu OTA po 60 s |
| `app_state.*` | stan LED + konfiguracja, mutex, nasłuchiwacze |
| `storage.*` | NVS – przestrzenie `lamp`, `wifi`, `mqtt`, `settings` |
| `ws2812.*` | sterownik WS2812 na RMT (10 MHz, enkoder „simple”) |
| `led_control.*` | zadanie LED i efekty |
| `wifi_manager.*` | STA + sieć konfiguracyjna (AP+STA) |
| `captive_dns.*` | serwer DNS portalu |
| `web_server.*` | `esp_http_server`, szablony, uwierzytelnianie, OTA, upload |
| `mqtt_manager.*` | MQTT, discovery Home Assistant (schemat JSON) |
| `console.*` | konsola szeregowa |
| `web/index.html`, `web/ota.html` | strony wbudowane w firmware |

## Efekty

| Efekt | Opis | Klatka |
|---|---|---|
| STATIC | stały kolor × jasność | – |
| FIRE | czerwień z losowym migotaniem i żółtymi iskrami | 28–75 ms |
| SLOW_FIRE | głębsza czerwień, rzadsze iskry | 120–230 ms |
| RAINBOW | jedna dioda biegnie po kole barw | 95 ms |
| ROLLING_YELLOW | żółta fala z „ogonem” | 120 ms |
| RANDOM_GREEN | płynący zielony gradient | 65 ms |

## Pamięć flash (4 MB)

| Partycja | Offset | Rozmiar | |
|---|---|---|---|
| nvs | 0x9000 | 20 KB | ustawienia |
| otadata | 0xE000 | 8 KB | wybór aktywnej aplikacji |
| app0 / app1 | 0x10000 / 0x150000 | 2 × 1,25 MB | OTA A/B |
| spiffs | 0x290000 | 1,4 MB | własny `index.html` |
| coredump | 0x3F0000 | 64 KB | zrzut po awarii |

## OTA i powrót do poprzedniej wersji

Nowy obraz po OTA startuje w stanie „do weryfikacji”. Jest potwierdzany
dopiero po **60 s** poprawnej pracy. Jeśli firmware wpadnie w pętlę restartów
wcześniej, bootloader przy kolejnym starcie wraca do poprzedniej wersji.

## Konfiguracja kompilacji (`idf.py menuconfig` → *Vesemir lamp*)

| Opcja | Domyślnie |
|---|---|
| GPIO danych WS2812 | 38 |
| Liczba diod | 8 |
| Domyślna sieć Wi-Fi (SSID/hasło) | puste |
| SSID / hasło sieci konfiguracyjnej | `esp32-lamp` / puste (otwarta) |
| IP sieci konfiguracyjnej | `192.168.0.1` |
| Użytkownik / hasło administratora | `admin` / **wymagane** |
| Czas bez Wi-Fi do startu AP | 30 s |
| Opóźnienie zapisu LED | 3000 ms |

# Interfejs WWW

Strona jest wbudowana w firmware i serwowana przez lampę (`http://<ip-lampy>/`).
Przełączniki u góry: **PL / EN** oraz **Jasny / Ciemny** (domyślnie zgodnie
z ustawieniami przeglądarki, wybór jest zapamiętywany).

| Zakładka | |
|---|---|
| **Światło** | podgląd, suwaki R/G/B i jasności (zmiany na żywo), gotowe kolory, własny kolor, efekty |
| **Wi-Fi** | sieci w pobliżu, SSID, hasło (puste = bez zmian dla tej samej sieci) |
| **MQTT** | serwer, port, temat bazowy, użytkownik, hasło (puste = bez zmian) |
| **Urządzenie** | nazwa, nazwa MQTT (client ID), nazwa w HA, własny MAC |
| **Aktualizacja** | wgranie firmware (`.bin`) i własnego `index.html` |

Pola, które edytujesz, mają pomarańczową ramkę i nie są nadpisywane przez
odświeżanie stanu (co 2 s), dopóki ich nie zapiszesz.

Zapasowa strona OTA, niezależna od `index.html`: **`/ota`**.

## Logowanie

Zapis MQTT i ustawień urządzenia, OTA i wgrywanie strony wymagają
**HTTP Basic auth** – użytkownik `admin` (domyślnie) i hasło ustawione
w `menuconfig` przy budowaniu. Sterowanie światłem nie wymaga logowania.

## API HTTP

| Metoda | Ścieżka | Parametry | Auth |
|---|---|---|---|
| GET | `/state` | – (JSON ze stanem) | – |
| POST | `/setmode` | `mode` = STATIC, FIRE, SLOW_FIRE, RAINBOW, ROLLING_YELLOW, RANDOM_GREEN | – |
| POST | `/preset` | `r`, `g`, `b` | – |
| POST | `/saveled` | `r`, `g`, `b`, `brightness`, `led_enabled` | – |
| POST | `/toggleled` | – | – |
| POST | `/savewifi` | `ssid`, `pass` | ✔ (poza siecią konfiguracyjną) |
| POST | `/savemqtt` | `mqtt_server`, `mqtt_port`, `mqtt_topic`, `mqtt_user`, `mqtt_password`, `mqtt_password_clear` | ✔ |
| POST | `/savesettings` | `device_name`, `mqtt_device_name`, `ha_device_name`, `custom_mac` | ✔ |
| POST | `/update` | plik firmware (surowe dane lub multipart) | ✔ |
| POST | `/uploadindex` | plik `index.html` (surowe dane lub multipart) | ✔ |
| GET | `/ota` | zapasowa strona OTA | ✔ |

Formularze: `application/x-www-form-urlencoded` lub `multipart/form-data`.

Przykład:

```bash
curl http://192.168.1.50/state
curl -X POST -d "mode=FIRE" http://192.168.1.50/setmode
curl -X POST -d "r=255&g=90&b=0" http://192.168.1.50/preset
curl -u admin:HASLO --data-binary @build/VesemirIDF.bin \
     -H "Content-Type: application/octet-stream" http://192.168.1.50/update
```

## Własny `index.html`

Plik wgrany przez **Aktualizacja → Interfejs WWW** trafia do SPIFFS i ma
pierwszeństwo przed wbudowanym. Strona może używać znaczników zastępowanych
przez lampę, np. `%DEVICE_NAME%`, `%R%`, `%G%`, `%B%`, `%BRIGHT%`,
`%MODE_NAME%`, `%WIFI_OPTIONS%`, `%MQTT_TOPIC%`, `%BUILD_DATE_TIME%`.
Hasła nigdy nie są wstawiane do strony.

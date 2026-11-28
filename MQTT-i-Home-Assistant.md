# MQTT i Home Assistant

Konfiguracja: zakładka **MQTT** na stronie lampy. Zmiany działają od razu,
bez restartu (klient MQTT łączy się ponownie).

## Home Assistant

Lampa publikuje **MQTT discovery** w schemacie **JSON**:

- temat: `homeassistant/light/vesemir_<mac>/config` (retained)
- `supported_color_modes: ["rgb"]`, `brightness: true`, lista efektów
- dostępność przez `<temat>/availability` (`online` / `offline`, LWT)

W HA pojawia się jedno urządzenie z encją światła: włącz/wyłącz, **jasność**,
**kolor** i **efekty**. Jeśli kafelek na pulpicie nie pokazuje jasności,
dodaj w edycji karty funkcję *Jasność światła*.

## Tematy

`<temat>` = temat bazowy z zakładki MQTT (domyślnie `vesemir/<mac>`).

| Temat | Kierunek | Treść |
|---|---|---|
| `<temat>/set` | → lampa | JSON (Home Assistant), np. `{"state":"ON","brightness":120,"color":{"r":255,"g":0,"b":0},"effect":"FIRE"}` |
| `<temat>/set/power` | → lampa | `ON` / `OFF` / `1` / `0` |
| `<temat>/set/color` | → lampa | `R,G,B`, np. `255,90,0` |
| `<temat>/set/brightness` | → lampa | `0`–`255` |
| `<temat>/set/mode` | → lampa | `STATIC`, `FIRE`, `SLOW_FIRE`, `RAINBOW`, `ROLLING_YELLOW`, `RANDOM_GREEN` |
| `<temat>/get/state` | → lampa | cokolwiek – lampa publikuje stan |
| `<temat>/state/json` | ← lampa | `{"state":"ON","brightness":255,"color_mode":"rgb","color":{...},"effect":"STATIC","mode":"STATIC"}` |
| `<temat>/state/power` | ← lampa | `ON` / `OFF` |
| `<temat>/state/color` | ← lampa | `R,G,B` |
| `<temat>/state/brightness` | ← lampa | `0`–`255` |
| `<temat>/state/mode` | ← lampa | nazwa efektu |
| `<temat>/availability` | ← lampa | `online` / `offline` |

Wszystkie tematy stanu są *retained*.

## Przykłady

```bash
mosquitto_pub -h 192.168.1.10 -u USER -P HASLO -t vesemir/aabbccddeeff/set \
  -m '{"state":"ON","brightness":80,"effect":"SLOW_FIRE"}'

mosquitto_sub -h 192.168.1.10 -u USER -P HASLO -t 'vesemir/aabbccddeeff/state/#' -v
```

Automatyzacja HA – ciepłe światło o zachodzie:

```yaml
automation:
  - alias: Vesemir o zachodzie
    trigger: { platform: sun, event: sunset }
    action:
      - service: light.turn_on
        target: { entity_id: light.vesemir }
        data: { rgb_color: [255, 120, 20], brightness: 120 }
```

## Uwagi

- Hasło MQTT puste w formularzu = bez zmian; do usunięcia służy pole
  *Usuń zapisane hasło*.
- Temat bazowy nie może zawierać `#` ani `+`.
- Po zmianie nazwy w HA lub MAC lampa publikuje nowe discovery – starą encję
  usuń w HA ręcznie.

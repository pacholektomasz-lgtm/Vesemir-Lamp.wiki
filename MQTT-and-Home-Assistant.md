# MQTT and Home Assistant

Configuration: the **MQTT** tab on the lamp's page. Changes take effect
immediately, without a restart (the MQTT client reconnects).

## Home Assistant

The lamp publishes **MQTT discovery** using the **JSON schema**:

- topic: `homeassistant/light/vesemir_<mac>_rgb/config` (retained)
- on every connect the lamp clears discovery configs of older firmware
  versions, so Home Assistant removes those entities by itself
- `supported_color_modes: ["rgb"]`, `brightness: true`, effect list
- availability through `<topic>/availability` (`online` / `offline`, LWT)

Home Assistant shows one device with a light entity: on/off, **brightness**,
**colour** and **effects**. If a dashboard tile does not show brightness, add
the *Light brightness* feature when editing the card.

## Topics

`<topic>` = base topic from the MQTT tab (default `vesemir/<mac>`).

| Topic | Direction | Payload |
|---|---|---|
| `<topic>/set` | → lamp | JSON (Home Assistant), e.g. `{"state":"ON","brightness":120,"color":{"r":255,"g":0,"b":0},"effect":"FIRE"}` |
| `<topic>/set/power` | → lamp | `ON` / `OFF` / `1` / `0` |
| `<topic>/set/color` | → lamp | `R,G,B`, e.g. `255,90,0` |
| `<topic>/set/brightness` | → lamp | `0`–`255` |
| `<topic>/set/mode` | → lamp | `STATIC`, `FIRE`, `SLOW_FIRE`, `RAINBOW`, `ROLLING_YELLOW`, `RANDOM_GREEN` |
| `<topic>/get/state` | → lamp | anything – the lamp publishes its state |
| `<topic>/state/json` | ← lamp | `{"state":"ON","brightness":255,"color_mode":"rgb","color":{...},"effect":"STATIC","mode":"STATIC"}` |
| `<topic>/state/power` | ← lamp | `ON` / `OFF` |
| `<topic>/state/color` | ← lamp | `R,G,B` |
| `<topic>/state/brightness` | ← lamp | `0`–`255` |
| `<topic>/state/mode` | ← lamp | effect name |
| `<topic>/availability` | ← lamp | `online` / `offline` |

All state topics are *retained*.

## Examples

```bash
mosquitto_pub -h 192.168.1.10 -u USER -P PASSWORD -t vesemir/aabbccddeeff/set \
  -m '{"state":"ON","brightness":80,"effect":"SLOW_FIRE"}'

mosquitto_sub -h 192.168.1.10 -u USER -P PASSWORD -t 'vesemir/aabbccddeeff/state/#' -v
```

Home Assistant automation – warm light at sunset:

```yaml
automation:
  - alias: Vesemir at sunset
    triggers:
      - trigger: sun
        event: sunset
    actions:
      - action: light.turn_on
        target: { entity_id: light.vesemir }
        data: { rgb_color: [255, 120, 20], brightness: 120 }
```

## Notes

- An empty MQTT password field means "unchanged"; use *Remove stored
  password* to clear it.
- The base topic must not contain `#` or `+`.
- After changing the Home Assistant name or the MAC, the lamp publishes new
  discovery data – remove the old entity in Home Assistant by hand.

# Vesemir Lamp

Vesemir to okrągła płytka (Ø ok. 60 mm) z mikrokontrolerem **ESP32-S3** i ośmioma
diodami **WS2812B**, zaprojektowana jako „serce” lampy. Lampa łączy się z domową
siecią Wi-Fi, ma własną stronę WWW, rozmawia z **Home Assistant** przez MQTT
i aktualizuje się przez sieć.

![Lampa](https://raw.githubusercontent.com/pacholektomasz-lgtm/Vesemir-Lamp/main/docs/images/lamp.jpg)

## Jak to działa – w jednym akapicie

Lampa jest zasilana z USB-C. ESP32-S3 steruje łańcuchem 8 diod WS2812B przez
peryferium RMT, a całość działa na **FreeRTOS** (ESP-IDF 5.5): osobne zadania
odpowiadają za światło, Wi-Fi, serwer WWW, MQTT i konsolę. Ustawienia (kolor,
jasność, efekt, Wi-Fi, MQTT, nazwa) są zapisywane w pamięci NVS i przetrwają
wyłączenie zasilania. Jeśli lampa nie może połączyć się z Wi-Fi, po 30 s
uruchamia własną sieć `esp32-lamp`, w której telefon sam otwiera stronę
konfiguracji.

## Spis treści

| Strona | O czym |
|---|---|
| [[Sprzęt|Sprzet]] | płytka, zasilanie, ESP32-S3, diody, złącza, piny |
| [[Pierwsze uruchomienie|Pierwsze-uruchomienie]] | podłączenie do Wi-Fi z telefonu |
| [[Interfejs WWW|Interfejs-WWW]] | strona lampy, API HTTP |
| [[MQTT i Home Assistant|MQTT-i-Home-Assistant]] | tematy, discovery, przykłady |
| [[Firmware – architektura|Firmware]] | zadania FreeRTOS, moduły, przepływ danych |
| [[Budowanie i wgrywanie|Budowanie-i-wgrywanie]] | ESP-IDF, VS Code, USB, OTA |
| [[Konsola szeregowa|Konsola-szeregowa]] | komendy przez USB |
| [[Rozwiązywanie problemów|Rozwiazywanie-problemow]] | najczęstsze kłopoty |

## Najważniejsze funkcje

- kolor RGB, jasność 0–255, efekty: **Stały, Ogień, Wolny ogień, Tęcza,
  Żółta fala, Zielony nurt**
- strona WWW w lampie – PL/EN, jasny i ciemny motyw, działa bez internetu
- Home Assistant: jedna encja światła z jasnością, kolorem i efektami
- OTA przez przeglądarkę z automatycznym powrotem do poprzedniej wersji
- wgrywanie po USB-C bez zworek i przycisków
- zapis ustawień do flash z opóźnieniem (oszczędza pamięć przy przesuwaniu suwaków)

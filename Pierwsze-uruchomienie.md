# Pierwsze uruchomienie

## 1. Zasilanie

Podłącz lampę kablem USB-C do ładowarki lub komputera. Diody zaświecą
ostatnio zapisanym kolorem (fabrycznie ciepły pomarańcz 255,120,20).

## 2. Sieć konfiguracyjna `esp32-lamp`

Jeśli lampa nie ma zapisanej sieci Wi-Fi albo nie może się z nią połączyć
przez **30 s**:

- mrugnie 5 × na czerwono,
- uruchomi otwartą sieć **`esp32-lamp`** (adres lampy **`192.168.0.1`**),
- nadal będzie próbowała łączyć się z zapisaną siecią w tle.

## 3. Konfiguracja z telefonu

1. Połącz telefon z siecią `esp32-lamp`.
2. Telefon powinien sam pokazać **„Zaloguj się w sieci”** i otworzyć stronę
   lampy (portal przechwytujący). Jeśli nie – otwórz `http://192.168.0.1`.
3. Zakładka **Wi-Fi** → wybierz sieć z listy, wpisz hasło → **Zapisz i połącz**.
4. Lampa mrugnie 5 × na niebiesko, uruchomi się ponownie, a po połączeniu
   mrugnie 5 × na zielono.

Adres lampy w domowej sieci znajdziesz w routerze (nazwa hosta = nazwa
urządzenia) albo w konsoli USB (komenda `status`).

> W sieci konfiguracyjnej zapis Wi-Fi nie wymaga hasła administratora
> (okno portalu w telefonie nie potrafi go wyświetlić). Wszystkie pozostałe
> ustawienia, OTA i wgrywanie strony wymagają loginu `admin` i hasła
> ustawionego przy budowaniu firmware.

## 4. Gdy lampa jest już w sieci

- sieć `esp32-lamp` wyłącza się sama po ok. minucie stabilnego połączenia
  (jeśli nikt nie jest do niej podłączony),
- po utracie Wi-Fi na 30 s sieć konfiguracyjna wraca automatycznie – zapisane
  dane Wi-Fi **nie są kasowane**.

## Kolory mrugania

| Kolor | Znaczenie |
|---|---|
| 5 × zielony | połączono z Wi-Fi |
| 5 × czerwony | brak Wi-Fi, start sieci `esp32-lamp` |
| 5 × niebieski | zapisano Wi-Fi, restart |
| 4 × turkusowy | zapisano ustawienia urządzenia, restart |
| 2 × niebieski | OTA zakończone, restart |

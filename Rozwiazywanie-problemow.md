# Rozwiązywanie problemów

### Strona `192.168.0.1` się nie otwiera (telefon połączony z `esp32-lamp`)

Telefon uznał sieć za „bez internetu” i wysyła ruch przez dane komórkowe.
Poczekaj na powiadomienie *Zaloguj się w sieci* albo wybierz *Pozostań
połączony* / wyłącz chwilowo dane komórkowe.

### Lampa nie łączy się z Wi-Fi

- sprawdź, czy sieć jest 2,4 GHz (ESP32-S3 nie obsługuje 5 GHz),
- hasło WPA musi mieć 8–63 znaki,
- po 30 s bez Wi-Fi wraca sieć `esp32-lamp` – zapisane dane nie znikają.

### Brak jasności w Home Assistant

Lampa używa schematu JSON z `supported_color_modes: ["rgb"]`. Jeśli
kafelek nie ma suwaka – dodaj funkcję *Jasność światła* w edycji karty.
Usuń stare, niedostępne urządzenia Vesemir z poprzednich wersji firmware.

### Lampa restartuje się w kółko

1. Podłącz USB-C i otwórz monitor (`idf.py -p COM4 monitor`).
2. Szukaj `Guru Meditation`, `stack overflow`, `assert failed` i `Backtrace`.
3. Wgraj poprawny firmware po USB – zworka BOOT nie jest potrzebna
   (patrz [[Budowanie i wgrywanie|Budowanie-i-wgrywanie]]).

Po OTA bootloader sam wróci do poprzedniej wersji, jeśli nowa padnie
w ciągu 60 s.

### `waiting for download` w konsoli

Chip czeka w trybie pobierania (zworka BOOT założona albo reset przez USB
z ustawionym DTR). Zdejmij zworkę lub:

```bash
python -m esptool --chip esp32s3 -p COM4 --before no_reset --after hard_reset run
```

### `Could not open COMx, the port is busy`

Port trzyma inny program (PuTTY, monitor portu, druga sesja `idf.py`).
Zamknij go i spróbuj ponownie.

### Build kończy się błędem o haśle administratora

To celowe – ustaw hasło: `idf.py menuconfig` → *Vesemir lamp* →
*Web admin password*.

### Zapomniane hasło administratora

Hasło jest częścią firmware – zbuduj firmware z nowym hasłem i wgraj go po USB.

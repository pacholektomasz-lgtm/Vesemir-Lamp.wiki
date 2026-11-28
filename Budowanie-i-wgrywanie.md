# Budowanie i wgrywanie

## Wymagania

- **ESP-IDF 5.5** (instalator Espressif lub rozszerzenie *ESP-IDF* w VS Code)
- kabel USB-C do lampy

## Budowanie

```bash
git clone https://github.com/pacholektomasz-lgtm/Vesemir-Lamp.git
cd Vesemir-Lamp/firmware
idf.py set-target esp32s3
idf.py menuconfig      # Vesemir lamp -> Web admin password
idf.py build
```

Build **celowo nie przejdzie**, dopóki nie ustawisz hasła administratora –
publiczne domyślne hasło pozwoliłoby każdemu w sieci wgrać własny firmware.

### VS Code

1. Otwórz folder `firmware` w VS Code z rozszerzeniem Espressif ESP-IDF.
2. Na pasku stanu wybierz target **esp32s3** i port COM lampy.
3. *ESP-IDF: SDK Configuration Editor* → *Vesemir lamp* → hasło.
4. *ESP-IDF: Build*, *Flash*, *Monitor*.

## Wgrywanie po USB – bez zworek

Złącze USB-C lampy to wbudowany w ESP32-S3 **USB-Serial-JTAG**. Narzędzie
`esptool` samo przełącza przez nie chip w tryb pobierania, więc:

```bash
idf.py -p COM4 flash monitor
```

działa bez zakładania zworki BOOT – **także gdy firmware wpadł w pętlę
restartów**, bo przełączenie wykonuje sprzęt i ROM, a nie aplikacja.

Jeśli chip zostanie w trybie pobierania (w konsoli `boot:0x0 ... waiting for
download`), uruchom firmware bez dotykania płytki:

```bash
python -m esptool --chip esp32s3 -p COM4 --before no_reset --after hard_reset run
```

### Zworka BOOT (P1) – ostateczność

Gdy USB nie odpowiada wcale (np. inny firmware wyłączył USB-Serial-JTAG):
zewrzyj BOOT0 z GND na złączu P1, podłącz zasilanie, wgraj firmware,
zdejmij zworkę i zresetuj.

## Aktualizacja przez sieć (OTA)

1. `idf.py build` → plik `build/VesemirIDF.bin`.
2. Strona lampy → **Aktualizacja** → wybierz plik → **Wgraj firmware**
   (lub zapasowa strona `http://<ip>/ota`).
3. Login `admin` + Twoje hasło.
4. Lampa mrugnie 2 × na niebiesko i uruchomi się z nową wersją.

Po OTA nowy firmware ma **60 s** na udowodnienie, że działa – inaczej
bootloader wraca do poprzedniej wersji.

Z linii poleceń:

```bash
curl -u admin:HASLO --data-binary @build/VesemirIDF.bin \
     -H "Content-Type: application/octet-stream" http://<ip>/update
```

## Migracja ze starego firmware Arduino (VesemirOTAv5)

- partycja NVS i klucze są te same → Wi-Fi, MQTT i ustawienia LED zostają,
- partycja `spiffs` (dawniej LittleFS) zostanie sformatowana przy pierwszym
  starcie – do czasu wgrania własnej strony działa wbudowana,
- stary firmware używał TinyUSB (inny port COM) – **pierwsze** wgranie
  wymaga zworki BOOT, kolejne już nie.

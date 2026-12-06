# EVE AutoLogi – wydania

Gotowe wydania programu EVE AutoLogi: automat dla alta logistycznego w EVE Online (Windows).
Kod źródłowy nie jest publiczny. Pliki do pobrania są w zakładce **Releases**.

> **Uwaga (EULA):** CCP zabrania automatyzacji rozgrywki. Używanie grozi banem konta. Używasz na własne ryzyko.

## Co robi

- trzyma capchain z liderem logi (pierwsza pozycja na Watch List): `F4` stale podaje mu capa, lidera nigdy nie odlokowuje;
- podąża za liderem (Keep at Range, domyślna odległość, także bez locka przez Watch List; Warp to Member, gdy lider jest poza gridem);
- pilnuje propa (`Alt+F1`) i hardenera (`Ctrl+F1`);
- reaguje na broadcasty floty: `needs shield` → `F1`–`F3`, `needs capacitor` → `F5`; lockuje pilota z menu broadcastu i odlokowuje poprzednie cele;
- gdy brakuje mu capa (game log EVE), wysyła broadcast **Need Capacitor**;
- w czasie warpu nic nie robi.

## Wymagania

- Windows, klient EVE w oknie, skala UI i rozmiar okna jak przy kalibracji (okno 1832×972, ekran 125 %);
- [Tesseract OCR](https://github.com/UB-Mannheim/tesseract/wiki) w `C:\Program Files\Tesseract-OCR\` (inna ścieżka: `TESSERACT=` w ini);
- otwarte okna: Watch List z liderem, Fleet na zakładce Broadcasts, Selected Item;
- logowanie gry do pliku (`Dokumenty\EVE\logs\Gamelogs`, w EVE domyślnie włączone).

## Uruchomienie

Pobierz `AutoLogi.exe` i (opcjonalnie) `autologi.ini` do jednego folderu i uruchom EXE.

```
AutoLogi.exe               praca
AutoLogi.exe --observe     tylko obserwacja, nic nie klika
AutoLogi.exe --calibrate   zapisuje calibrate.png i stan modułów
```

Stop: **Num2** albo plik `STOP` obok EXE. Pauza: **Num3**. Log: `autologi.log` obok EXE.

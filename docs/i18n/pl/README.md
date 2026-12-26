[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Jednoplikowy, przenośny stoper milisekundowy bez zależności dla Windows. Plik exe o rozmiarze 11 KB uruchamia się podwójnym kliknięciem i wymaga jedynie wbudowanego .NET Framework 4.x.

## Główne funkcje

- Wyświetlanie milisekund (HH:MM:SS.mmm) oparty na Stopwatch / QueryPerformanceCounter, odświeżany co 8 ms
- Start / Pauza / Wznawianie bez utraty narastającego czasu
- Rejestrowanie okrążeń z czasem międzyrzędowym i łącznym, najnowsze okrążenie na górze
- Reset podczas pauzy; automatyczny zapis do timer-data.json przy akcjach i zamknięciu

## Szybki start

Pobierz `PreciseTimer.exe` z [Releases](https://github.com/ZTOLH/precise-timer/releases) i kliknij go dwukrotnie.
Zbuduj ze źródeł przy użyciu wbudowanego kompilatora C# w Windows (bez SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Uruchom testy zachowania: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (wypisuje `ALL_CHECKS_PASSED`).

## Wymagania systemowe

Windows 10 / 11 (32/64-bit) z .NET Framework 4.x (wbudowany od Windows 10 1803).

## Uwagi

- Dane okrążeń są zapisywane w `timer-data.json` obok pliku exe; unikaj katalogów tylko do odczytu, np. `C:\Program Files`.
- Zegar nie biegnie, gdy okno jest zamknięte; po ponownym otwarciu przywraca ostatni upłynięty czas w stanie pauzy.

## Licencja i autorstwo

[MIT](../../../LICENSE) © ZTOLH

---

Szczegóły, zrzuty ekranu i uwagi techniczne znajdziesz w [Pełna dokumentacja po chińsku](../../../README.md)


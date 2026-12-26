[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · **Deutsch** · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer — Millisekunden-Stoppuhr

Eine Single-File, portable und abhängigkeitsfreie Millisekunden-Stoppuhr für Windows. Die 11 KB große EXE startet per Doppelklick und benötigt nur das mitgelieferte .NET Framework 4.x.

## Hauptfunktionen

- Millisekundenanzeige (HH:MM:SS.mmm) über Stopwatch, Aktualisierung alle 8 ms
- Start / Pause / Fortsetzen ohne Verlust der bisherigen Zeit
- Rundenanzeige mit Zwischen- und Gesamtzeit, neueste Runde oben
- Zurücksetzen im Pausenzustand; automatische Speicherung in timer-data.json

## Schnellstart

`PreciseTimer.exe` aus [Releases](https://github.com/ZTOLH/precise-timer/releases) herunterladen und per Doppelklick starten.
Aus dem Quellcode mit dem integrierten Windows-C#-Compiler bauen (kein SDK nötig):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Verhaltenstest: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (gibt `ALL_CHECKS_PASSED` aus).

## Systemanforderungen

Windows 10 / 11 (32/64 Bit) mit .NET Framework 4.x (seit Windows 10 1803 enthalten).

## Hinweise

- Rundendaten liegen in `timer-data.json` neben der EXE; schreibgeschützte Ordner wie `C:\Program Files` vermeiden.
- Bei geschlossenem Fenster läuft die Zeit nicht; beim erneuten Öffnen wird pausiert fortgesetzt.

## Lizenz und Nachweise

[MIT](../../../LICENSE) © ZTOLH

---

Alle Details, Screenshots und technische Hinweise finden Sie in [Vollständige chinesische Dokumentation](../../../README.md)

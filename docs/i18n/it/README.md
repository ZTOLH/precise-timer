[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · **Italiano** · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer — cronometro a millisecondi

Un cronometro a millisecondi per Windows a file singolo, portatile e senza dipendenze. L'exe da 11 KB si avvia con un doppio clic e richiede solo il .NET Framework 4.x già presente nel sistema.

## Funzionalità principali

- Visualizzazione ai millisecondi (HH:MM:SS.mmm) tramite Stopwatch, aggiornata ogni 8 ms
- Avvia / Pausa / Riprendi senza perdere il tempo accumulato
- Giri con tempo parziale e totale, il più recente in cima
- Reimposta durante la pausa; salvataggio automatico in timer-data.json

## Avvio rapido

Scarica `PreciseTimer.exe` da [Releases](https://github.com/ZTOLH/precise-timer/releases) e fai doppio clic.
Compila dal sorgente con il compilatore C# integrato di Windows (nessun SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Verifica comportamentale: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (stampa `ALL_CHECKS_PASSED`).

## Requisiti

Windows 10 / 11 (32/64 bit) con .NET Framework 4.x (incluso da Windows 10 1803).

## Note

- I dati sono salvati in `timer-data.json` accanto all'exe; evita cartelle senza permessi di scrittura come `C:\Program Files`.
- Il tempo non scorre a finestra chiusa; alla riapertura riprende in pausa.

## Licenza e crediti

[MIT](../../../LICENSE) © ZTOLH

---

Per dettagli completi, screenshot e note tecniche, consultare [Documentazione completa in cinese](../../../README.md)

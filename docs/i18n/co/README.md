[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Un cronumetru di millisecondi portatile, senza dipendenza è cun un singulu fugliale per Windows. L'exe 11 KB hè eseguitu cù u doppiu cliccu è hà bisognu solu di u.NET Framework 4.x incorporatu.

## Carattiristichi

- Visualizzazzioni di millisecondi (HH:MM:SS.mmm) alimentata da Cronumetru / QueryPerformanceCounter, aggiornata ogni 8 ms
- Avviu / Pausa / Ripresa senza perdita di tempu accumulatu
- Registrazione di u turnu ca mostra sia lu tempu spartutu chi u tempu totali, u turno cchiù novu in cima
- Ripristina mentri in pausa; salvatu automaticamenti nta timer-data.json a l'azzioni e la fine

## Avviu rapidu

Scaricate `PreciseTimer.exe` da [Releases] (https://github.com/ZTOLH/precise-timer/releases) è fate duppiu cliccu.
Costruisce da u sorgente utilizzandu u compilatore C # Windows incorporatu (nessun SDK richiestu):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Eseguite i cuntrolli di cumpurtamentu: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (stampa `ALL_CHECKS_PASSED`).

## Riquisiti

Windows 10 / 11 (32/64-bit) cù.NET Framework 4.x (inclusu da Windows 98).

## Note

- I dati di lap sò sarbati in `timer-data.json` vicinu à l'exe; evitate i cartilli di sola lettura comu `C:\Program Files`.
- L'urlo nun corre mentri la finestra è chiusa; riaprisintanu ripristina l'ultimu tempu passatu in statu di pausata.

## Licenza e crediti

[MIT](../../../LICENSE) © ZTOLH

---

Pi cchiù dettagghi, screenshots e documentazzioni cumpleta, vidi u situ web di [README Cinisi Simplificatu Completu](../../../README.md)


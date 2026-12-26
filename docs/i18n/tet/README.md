[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Cronómetru milisegundu ida ho relasaun zero, portavel no iha arquivu-ida de'it ba Windows. Exe ne'ebé boot liu 11 KB halai bainhira mak halo duplu-klik no presiza deit.NET Framework 4.x integradu.

## Karakterístika

- Mudansa milisegundu (HH:MM:SS.mmm) powered by Stopwatch / QueryPerformanceCounter, refreshed every 8 ms
- Inicia / Pauza / Kontinua la lakon tempu ne'ebé akumuladu
- Rejistu volta hatudu tempu divizadu no total, volta foun liu iha leten
- Reset bainhira iha pausa; salva-an ba timer-data.json kona-ba asaun no sai

## Inísiu Rápidu

Hahú `PreciseTimer.exe` husi [Releases](https://github.com/ZTOLH/precise-timer/releases) no hakotu-klik dala rua.
Kompila husi fonte uza Windows C# compilador integradu (la presiza SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Executa verificasaun komportamentu: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (prints `ALL_CHECKS_PASSED`).

## Requirements

Windows 10 / 11 (32/64-bit) ho.NET Framework 4.x (inklui husi Windows 2018).

## Nota

- Dadus lap sei salva iha `timer-data.json` besik ba exe; evita pasta leitura-de'it hanesan `C:\Program Files`.
- Relógiu la'o bainhira janela fechadu; re-abertura restabelese tempu ikus liu ne'ebé pasa iha estado pauza.

## Lisensiamentu & Kreditu

[MIT](../../../LICENSE) © ZTOLH

---

Para hetan de'it detalhes, screenshots no documentasaun kompletu, hare [Full Simplified Chinese README](../../../README.md)


[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Chiqapa pacha

Mä sapa archivor, portable, cero dependencia millisegundo cronómetro Windows ukataki. 11 KB exe ukax mä doble clic ukampikiw sarnaqi ukatx.NET Framework 4.x ukakiw wakisispa.

## Características

- Millisegundo uñachayiri (HH:MM:SS.mmm) ukampi ch'amanchata Stopwatch / QueryPerformanceCounter, sapa 8 ms machaqaru tukuyañataki
- Qalltaña / Jist'aqaña / Mayampi luraña jan kuna pacha chhaqtañani
- Lap grabación uka taypi pacha, ukhamarak tiempo total, lap qhipaxa nayraru
- Pausa uksanx mayamp sayt ' ayma; pachamama-datas.json ukar imaña, lurawinaka ukat mistuñataki

## Inicio Rápido

`PreciseTimer.exe` uksat apaqasma [Releases](https://github.com/ZTOLH/precise-timer/releases) ukatx pä kutiw ch'iqintayasma.
Jani SDK wakichata Windows C# wakichäwimpi (jan kuna SDK wakichäwi wakisiri)
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Amtawi uñakipawinaka: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (prints `ALL_CHECKS_PASSED`).

## Requerimientos

Windows 10 / 11 (32/64-bit).NET Framework 4.x ukamp (Windows 10 1803 ukhatpach mantatawa).

## Nota

- Lap datax `timer-data.json` ukan imatawa, exe jak'ana; jan `C:\Program Files` ukjamak ullañatakik folderanak utjpati.
- Uka ventana jist'antatäki ukjax janiw pacharux puriniti; wasitat jist'arasinx qhipa pachan pausa satak ukankxi.

## Licencia & Créditos

[MIT]LICENSE) © ZTOLH

---

Jaqenak jan walt'äwinx, pantallas ukat documentación completat uñjirïta. [Chino simplificado README](../../../README.md)


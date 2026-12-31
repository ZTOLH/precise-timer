[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Un archivo-mp, portatil, cero-dependencia milisegundos cronómetro Windows. El exe de 11 KB ejecuta en doble clic y solo necesita el integrado.NET Framework 4.x.

## Características

- Millisegundos arunak uñacht'äwi (HH:MM:SS.mmm) Stopwatch/QueryPerformanceCounter-ax uñt'ayata, 8 ms maranwa arust'ata
- Inicio / Pausa / Reanudar janiw tiempo acumulado jakkiti
- Lap recording ukax tiempo de intervalo ukat total tiempot uñacht'ayata, lap tuqinjamaw top
- Restablecer mientras está pausado; guarda automáticamente timer-data.json archivon acciones y salida

## Inicio Rápido

T'aqhesi `PreciseTimer.exe` [Releases](https://github.com/ZTOLH/precise-timer/releases) ukat tuqinch'a.
Build fuentes utilizando el compilador integrado de Windows C# (no SDK requerido):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Executa pruebas de comportamiento: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (imprime `ALL_CHECKS_PASSED`).

## Requerimientos

Windows 10 / 11 (32/64-bit) ukatakix.NET Framework 4.x (Windows 1803 ukats uka jan walt'äwinakx).

## Nota

- Lap datos mantatäniwa `timer-data.json` exe ukaruw; jan walt'ayiri read-only carpetas ukatx `C:\Program Files`.
- Relojax janiw ch'amañcht'ati jan walt'ayiri khitinaka; ukaw purt'atajj lurayjja, aka tiempox päch'askiwa.

## Licencia & Créditos

[MIT](../../../LICENSE) © ZTOLH

---

Jaqenak jan walt'äwinx, pantallas ukat documentación completat uñjirïta. [Chino simplificado README](../../../README.md)


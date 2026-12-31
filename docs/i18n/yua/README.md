[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Le archivo exe 11 KB ku ejecuta ti' le doble clic yéetel yaan u necesitar únicamente le.NET Framework 4.x incorporado, ba'ale' je'el k'a'abet jump'éel versión x86 utia'al ejecutarlo.

## Características

- Exhibición ti' milisegundos (HH:MM:SS.mmm) alimentada tumen Stopwatch / QueryPerformanceCounter, actualizada cada 8 ms
- Inicio / Pausa / Reanudar yéetel le pérdida u tiempo acumulado
- Grabación vueltas u muestra le tiempo dividido yéetel le tiempo total, le vuelta más reciente ti' le parte superior
- Reset mientras se pausa; auto-guarda a timer-data.json en las acciones y salida

## Inicio rápido

Descargar `PreciseTimer.exe` ti' [Releases] (https://github.com/ZTOLH/precise-timer/releases) yéetel u beetik doble clic.
Construir desde fuente utilizando le compilador Windows C # incorporado (no SDK requerido):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Ejecutar comprobaciones u comportamiento: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (imprime `ALL_CHECKS_PASSED`).

## Requisitos

Windows 10 / 11 (32/64 bits) yéetel.NET Framework 4.x (incluido desde Windows 8).

## Notas

- Le datos le lap se almacenan ti' `timer-data.json` al lado del exe; evitar carpetas solo lectura tales como `C:\Program Files`.
- Le reloj ma' ku ts'áabal wa le ventana ku cerrada; siibal u apertura restaura le último tiempo transcurrido ti' le estado pausado.

## Licencia & Créditos

[MIT](../../../LICENSE) © ZTOLH

---

Para u ma'alo'ob detalles, capturas pantalla yéetel documentación completa, consulte le [Chino simplificado completo README](../../../README.md)


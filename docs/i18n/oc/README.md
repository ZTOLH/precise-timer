[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PrèciseTimer

Un cronometre de blocatge d'un fichièr, portable e de dependéncia zèro per Windows.

## Caracteristicas

- Displej de millisecondas (HH:MM:SS.mmm) alimentat per Stopwatch / QueryPerformanceCounter, actualizats cada 8 ms
- Començament / Pausa / Reviure sens pèrda de temps acumulat
- Recèrca de torn mostrant tant lo temps divisat coma lo temps total, lo darrièr torn en naut
- Reset pendent pausa; salva automaticament a timer-data.json sus las accions e sortida

## Començament rapid

Descargar `PreciseTimer.exe` de [Reliases](https://github.com/ZTOLH/precise-timer/releases) e doblar clicatz sus el.
Construir a partir de la font utilizant lo compilator C# de Windows integrat (sens SDK requisit):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Exercir de verificacions comportamentalas: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (impressions `ALL_CHECKS_PASSED`).

## Requèstas

Windows 10 / 11 (32/64-bit) amb.NET Framework 4.x (inclusit dempuèi Windows 10 1803).

## Notas

- Las donadas de lap son amagadas en `timer-data.json` al costat de l'exe; evita las cartuchas solament legudas coma `C:\Program Files`.
- L'orologio s'acòrda pas pendent que la finèla es tancada; se reobriguèt, tornèt a aver lo temps passat en pausa.

## Licéncia e credits

[MIT](../../../LICENSE) © ZTOLH

---

Per mai de detalhs, caps d'escrans e documentacion complèta, véder lo [Completa README chinesa simplificada](../../../README.md)


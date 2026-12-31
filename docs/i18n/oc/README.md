[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Precizator

Un fichièr unic, portable, cronometratge de milisegonda sens dependéncia per Windows.

## Caracteristicas

- Display de milisegonda (HH:MM:SS.mmm) alimentat per Stopwatch / QueryPerformanceCounter, actualizat cada 8 ms
- Començar / Pausar / Continuar sens pèrda de temps acumulat
- Enregistrament del torn mostrant lo temps total e lo temps divisat, lo darrièr torn en naut
- Reset pendent una pausa; salva automaticament a timer-data.json sus las accions e sortida

## Començament rapid

Descargar `PreciseTimer.exe` de [Releases](https://github.com/ZTOLH/precise-timer/releases) e clicatz dos còps dessus.
Crear a partir de la font utilizant lo compilador C# de Windows (sens SDK necessari):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Executar de verificacions comportamentalas: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (estampa `ALL_CHECKS_PASSED`).

## Requèstas

Windows 10 / 11 (32/64-bit) amb.NET Framework 4.x (inclusit dempuèi Windows 10 1803).

## Notas

- Las donadas de virada son emmagazinadas dins `timer-data.json` a costat de l'exe; evitatz los dossièrs de sola lectura coma `C:\Program Files`.
- Lo relòtge fonciona pas pendent que la fenèstra es tancada; reobrir torna l'ora passada en pausa.

## Licéncia e credits

[MIT] (LICENSE) © ZTOLH

---

Per mai de detalhs, caps d'escrans e documentacion complèta, véder lo [Completa README chinesa simplificada](../../../README.md)


[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Temporitzador precís

Un cronòmetre de mil·lisegons portàtil, d'un sol arxiu per a Windows. L'exe de 11 KB s'executa amb un doble clic i només necessita el.NET Framework 4.x incorporat.

## Característiques

- Display de mil·lisegons (HH:MM:SS.mmm) alimentat per Stopwatch / QueryPerformanceCounter, actualitzat cada 8 ms
- Inici / Pausa / Reanudació sense pèrdua de temps acumulat
- Registrament de voltes que mostra el temps dividit i el temps total, la volta més recent a dalt
- Reset mentre està en pausa; guarda automàticament a timer-data.json en les accions i sortida

## Un començament ràpid

Descarrega `PreciseTimer.exe` des de [Releases] ((https://github.com/ZTOLH/precise-timer/releases) i fes doble clic.
Construir des de l'origen utilitzant el compilador C # incorporat a Windows (no es requereix SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Executar comprovacions de comportament: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (imprimeix `ALL_CHECKS_PASSED`).

## Requisits

Windows 10 / 11 (32/64 bits) amb.NET Framework 4.x (inclòs des de Windows 10 1803).

## Notes

- Les dades de la volta s'emmagatzemen en `timer-data.json` al costat de l'exe; evitar carpetes només per a lectura com `C:\Program Files`.
- El rellotge no funciona mentre la finestra està tancada; reobrir-la restableix l'últim temps passat en estat de pausa.

## Licència i crèdits

[MIT](../../../LICENSE) © ZTOLH

---

Per més detalls, captures d'escrí i documentació completa, consulteu el [Completa lectura simplificada xinesa](../../../README.md)


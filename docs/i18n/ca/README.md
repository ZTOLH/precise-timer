[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Un rellotge de parada de mil·lins de seccions de zero dependència per a Windows.

## Característiques

- Display de mil·lisegundes (HH:MM:SS.mmm) alimentat per Stopwatch / QueryPerformanceCounter, actualitzat cada 8 ms
- Inici / Pausa / Reiniciació sense pèrdua de temps acumulat
- Gravació de torn mostrant tant el temps dividit com el temps total, la rodada més recent en la part superior
- Reset mentre es posa en pausa; salva automàticament a timer-data.json sobre accions i sortida

## Un començament ràpid

Descarrega `PreciseTimer.exe` de [Releases](https://github.com/ZTOLH/precise-timer/releases) i fai doble clic.
Construir des de la font utilitzant el compilador Windows C# incorporat (no es requereix SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Exercir controls de comportament: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (impreses `ALL_CHECKS_PASSED`).

## Requisits

Windows 10 / 11 (32/64 bits) amb.NET Framework 4.x (inclosos des de Windows 10 1803).

## Notes

- Les dades de l'àrea són emmagatzemades en `timer-data.json` al costat de l'exe; evita carregadors només per llegir com `C:\Program Files`.
- L'horari no corre mentre la finestra està tancada; tornar a obrir restaure el passat temps en estat pausat.

## Licència i crèdits

[MIT](../../../LICENSE) © ZTOLH

---

Per més detalls, captures d'escrí i documentació completa, consulteu el [Completa lectura simplificada xinesa](../../../README.md)


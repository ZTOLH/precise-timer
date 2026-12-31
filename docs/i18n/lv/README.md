[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PrecīsaCikls

Viens faila, portālais, bez atkarībām milisekundes mērītājs Windows sistēmā. 11 KB.exe tiek pārveidots uz dubults nospiediena un nepieciešams tikai iekļautais.NET Framework 4.x.

## Īpaši

- Milisekundu displejs (HH:MM:SS.mmm), veidots ar Stopwatch / QueryPerformanceCounter, atjaunojams katru 8 ms
- Sākt / Pārtraukt / Turpināt bez zaudējuma akumulētā laika
- Lap sniekošanas datu uzrakstīšana ar abiem saskaitītajiem laika intervāliem un kopējo laiku, jaunākā lap uz augšu
- Atiestatīšana pārtraukšanas laikā; automātiski saglabā tiek ierakstīts datu failā timer-data.json uz darbību un izietu

## Spiediet ātri

Lejupielādēt `PreciseTimer.exe` no [Izdevumi](https://github.com/ZTOLH/precise-timer/releases) un dubults nospiediet to.
Izmantojiet iekļauto Windows C# kompilatoru (nevajadzīgs SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Pārbaudiet darbību: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (izdrukā `ALL_CHECKS_PASSED`).

## Prasības

Windows 10 / 11 (32/64 bit) ar.NET Framework 4.x (iekļauts no Windows 10 1803).

## Piezīmes

- Lap datu saglabā tiek uzrakstīts `timer-data.json` pārējā vietā.exe; izvairīties no nesakarīgu kārtu, piemēram `C:\Program Files`.
- Cikls nepieciešams, kad loga ir aizvērts; atvēršanas atjauno uzrāda pēdējo izgājumu pašreizējā stāvoklī.

## Licences & Kredīti

[MIT](../../../LICENSE) © ZTOLH

---

Vairāk informācijas, ekrāna attēlus un pilnu dokumentāciju [Vispārējais vienkāršots ķīniešu skaitlis](../../../README.md)


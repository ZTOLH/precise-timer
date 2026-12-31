[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Igihe cy'ikibonezamvugo

A-file imwe, portable, zero-gushingiraho millisecond stopwatch ya Windows. 11 KB exe ikora kuri double-click kandi ikeneye gusa yubatswe muri.NET Framework 4.x.

## Imirimo

- Ikigaragaza miliyisekondi (HH: MM: SS.mmm) gitegekwa na Stopwatch / QueryPerformanceCounter, gihuzwa buri masegonda 8
- Gutangira / Guhagarika / Gukomeza nta gutakaza igihe cyakusanyijwe
- Gufata amajwi y'urugendo rwerekana igihe cy'amacakubiri n'igihe cyose, igare rishya riri hejuru
- Gusubizaho mugihe uhagaze; ibika byikora kuri timer-data.json kubikorwa no gusohoka

## Gutangira vuba

Kuramo `PreciseTimer.exe` kuri [Releases] ((https://github.com/ZTOLH/precise-timer/releases) hanyuma ukande kabiri.
Kubaka uhereye kumoko ukoresheje Windows C # yabakiriwe (nta SDK isabwa):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Kora igenzura ryimyitwarire: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (yandika `ALL_CHECKS_PASSED`).

## Ibyo usabwa

Windows 10 / 11 (32/64-bit) hamwe na.NET Framework 4.x (ishyizwe mu byiciro kuva Windows 10 1803).

## Ibimenyetso

- Amakuru ya lap abikwa muri `timer-data.json` iruhande rwa exe; wirinde ububiko bwo gusoma gusa nka `C:\Program Files`.
- Isaha ntikora mugihe idirishya rifunze; kongera gufungura byongera igihe cyahise muburyo bwo guhagarara.

## Imirimo y'ubucuruzi

[MIT]{LICENSE} © ZTOLH

---

Niba ushaka ibindi bisobanuro, amashusho ya screenshot n'inyandiko yuzuye, reba [Gusoma mu rurimi rw'igishinwa cyoroheje](../../../README.md)


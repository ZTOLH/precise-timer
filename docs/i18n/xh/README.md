[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Ixesha elichanekileyo

Ifayile enye, ephathekayo, engenamathemba emi-millisecond stopwatch yeWindows. I-11 KB exe isebenza ngokucofa kabini kwaye ifuna kuphela eyakhelwe-ngaphakathi.NET Framework 4.x.

## Iimpawu

- Umboniso we-millisecond (HH:MM:SS.mmm) onikwe amandla yiStopwatch / QueryPerformanceCounter, ihlaziywa rhoqo nge-8 ms
- Qalisa / Misa / Qhubeka ngaphandle kokuphulukana nexesha eliqokelelweyo
- Ukurekhodwa kwee-lap kubonisa zombini ixesha eliqhekekileyo kunye nexesha elipheleleyo, i-lap yakutshanje phezulu
- Ukusetha kwakhona ngelixa kumisiwe; igcina ngokuzenzekelayo kwi-timer-data.json kwizenzo kunye nokuphuma

## Qalisa Ngokukhawuleza

Khuphela i-`PreciseTimer.exe` kwi [Releases] ((https://github.com/ZTOLH/precise-timer/releases) uze ucofe kabini kuyo.
Yakha ukusuka kumthombo usebenzisa eyakhelwe-ngaphakathi kwiWindows C # compiler (akukho SDK efunekayo):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Qhuba iimvavanyo zokuziphatha: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (prints `ALL_CHECKS_PASSED`).

## Iimfuno

I-Windows 10 / 11 (32/64-bit) kunye ne.NET Framework 4.x (ifakiwe ukususela kwi-Windows 10 1803).

## Amanqaku

- Idatha yelap igcinwe kwi-`timer-data.json` ecaleni kwe-exe; thintela iifolda zokufunda kuphela ezifana ne-`C:\Program Files`.
- Iwotshi ayisebenzi xa ifestile ivaliwe; ukuvula kwakhona kubuyisela ixesha lokugqibela elidlulileyo kwimeko yokumisa.

## Iilayisensi & iikhredithi

[MIT] ((LICENSE) © ZTOLH

---

Ukuze ufumane iinkcukacha ezingakumbi, imifanekiso yesikrini kunye namaxwebhu apheleleyo, bona [INDLELA Yokufunda IsiTshayina EYONKE](../../../README.md)


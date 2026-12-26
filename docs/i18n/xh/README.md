[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Ixesha elichanekileyo

I-Exe ye-11 KB isebenza ngokucofa kabini kwaye idinga kuphela i-.NET Framework 4.x eyakhelweyo.

## Iimpawu

- Ukuboniswa kwemizuzwana emibini (HH:MM:SS.mmm) enikwe amandla yi-Stopwatch / QueryPerformanceCounter, ihlaziywa rhoqo kwi-8 ms
- Qalisa / Misa / Qala ngaphandle kokulahlekelwa lixesha
- Ukuqoshwa komjikelo okubonisa ixesha elihlukanisiweyo kunye nexesha elipheleleyo, umjikelo omtsha phezulu
- Ukucwangcisa kwakhona ngelixa umise; ugcina ngokuzenzekelayo kwi-timer-data.json kwimisebenzi kunye nokuphuma

## Qalisa Ngokukhawuleza

Khuphela i-`PreciseTimer.exe` kwi [Releases](https://github.com/ZTOLH/precise-timer/releases) uze ucofe kabini kuyo.
Yakha kumthombo usebenzisa i-Windows C # compiler eyakhelweyo (akukho SDK ifunekayo):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Qhuba iimvavanyo zokuziphatha: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (printa i-`ALL_CHECKS_PASSED`).

## Iimfuno

I-Windows 10 / 11 (32/64-bit) ene.NET Framework 4.x (ebandakanyiwe ukususela kwi-Windows 10 1803).

## Amanqaku

- Idatha yelap igcinwa kwi`timer-data.json` ecaleni kwe-exe; kuphephe iifolda zokufunda kuphela ezifana ne`C:\Program Files`.
- Ixesha aliqhubeki ngelixa iwindow ivaliwe; ukuvula kwakhona kubuyisela ixesha elidluleyo lihleli.

## Iilayisensi & iikhredithi

[MIT](../../../LICENSE) © ZTOLH

---

Ukuze ufumane iinkcukacha ezingakumbi, imifanekiso yesikrini kunye namaxwebhu apheleleyo, bona [INDLELA Yokufunda IsiTshayina EYONKE](../../../README.md)


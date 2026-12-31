[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Waqtiga saxda ah

Hal-fayl, la qaadan karo, milisegond oo aan ku tiirsaneyn Windows. 11 KB exe wuxuu ku shaqeeyaa labo jeer oo kaliya wuxuu u baahan yahay.NET Framework 4.x.

## Muuqaalada

- Muujinta milisegondka (HH: MM: SS.mmm) oo ay ku shaqeeyaan saacadda Stopwatch / QueryPerformanceCounter, cusbooneysiinta 8 ms kasta
- Bilow / hakin / dib u bilaabid iyada oo aan lumin waqtiga la ururiyey
- Diiwaanka wareega oo muujinaya waqtiga kala qeybsan iyo waqtiga guud, wareegga ugu dambeeya dusha sare
- Dib u bilaabida xiligii la joojinayey; si toos ah ugu kaydinta timer-data.json ficillada iyo ka bixitaanka

## Bilowga degdegga ah

Ka soo degso `PreciseTimer.exe` bogga [Releases](https://github.com/ZTOLH/precise-timer/releases) kadibna laba jeer guji.
Ka dhis ilkaha adoo isticmaalaya Windows C# compiler-ka la dhisay (looma baahna SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Samee baaritaanka habdhaqanka: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (daabacaadda `ALL_CHECKS_PASSED`).

## Shuruudaha

Windows 10 / 11 (32/64-bit) oo leh.NET Framework 4.x (oo lagu daray tan iyo Windows 10 1803).

## Xogta

- Xogta wareega waxaa lagu kaydiyaa `timer-data.json` oo ku xigta exe; iska ilaali faylalka akhriska kaliya sida `C:\Program Files`.
- Saacaddu ma socoto inta daaqadda la xiray; dib u furida waxay soo celineysaa waqtigii ugu dambeeyay ee dhacay xaalad hakad ah.

## Liisanka & Lacagta

[MIT](../../../LICENSE) © ZTOLH

---

Wixii faahfaahin dheeraad ah, sawirada shaashadda iyo dukumiintiyada buuxa ka eeg [QAADDIIQKA Shiinaha oo Fududahay](../../../README.md)


[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Waqtiga saxda ah

Saacadda joojinta ee hal fayl, qaadi karo oo aan lahayn wax ku xiranida milliseconds ee Windows. 11 KB exe waxay ku shaqeysaa laba-gujinta waxayna u baahan tahay kaliya.NET Framework 4.x.

## Muuqaalada

- Muuqaalka millisecond (HH:MM:SS.mmm) oo ay ku shaqeeyaan Stopwatch / QueryPerformanceCounter, oo la cusbooneysiiyo 8 ms kasta
- Bilow / Jooji / Dib u bilaabid waqti aan lumin
- Diiwaangelinta wareega oo muujineysa waqti kala go'an iyo waqtiga guud, wareegga ugu dambeeyay ee kor ku xusan
- Dib u dejinta inta lagu jiro joojinta; si otomaatig ah u badbaadiyaa timer-data.json ee ficillada iyo bixitaanka

## Bilowga degdegga ah

Download `PreciseTimer.exe` ka [Releases](https://github.com/ZTOLH/precise-timer/releases) oo riix double.
Ka dhiso isha adoo adeegsanaya Windows C # compiler-ka (ma baahna SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Samee baaritaano habdhaqan: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (daabacaadda `ALL_CHECKS_PASSED`).

## Shuruudaha

Windows 10 / 11 (32/64-bit) oo leh.NET Framework 4.x (oo laga soo bilaabo Windows 10 1803).

## Xogta

- Macluumaadka lap waxaa lagu keydiyaa `timer-data.json` oo ku xigta exe; ka fogow faylasha akhriska kaliya sida `C:\Program Files`.
- Saacaddu ma shaqeyso inta daaqadda la xiray; dib u furitaanka ayaa soo celineysa waqtiga ugu dambeeyay ee ku dhacay xaalad joojin ah.

## Liisanka & Lacagta

[MIT](../../../LICENSE) © ZTOLH

---

Wixii faahfaahin dheeraad ah, sawirada shaashadda iyo dukumiintiyada buuxa ka eeg [QAADDIIQKA Shiinaha oo Fududahay](../../../README.md)


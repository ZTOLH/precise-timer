[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# නිශ්චිත කාලසටහන

11 KB exe එක දෙවරක් ක්ලික් කිරීමෙන් ධාවනය වන අතර අවශ් ය වන්නේ.NET Framework 4.x පමණි.

## විශේෂාංග

- මිලි තත්පර තිරය (HH:MM:SS.mmm) ස්ටොප් වොච් / ප් රශ්න කිරීමේ ක් රියාකාරිත්ව කවුන්ටරය මගින් බල ගැන්වීම, සෑම 8 ms කට වරක් නවීකරණය වේ
- ආරම්භය / විරාමයක් / නැවත ආරම්භ කිරීම
- වටය සටහන් කිරීමෙන් කොටස් කාලය සහ මුළු කාලය පෙන්නුම් කරයි, ඉහළට නවතම වටය
- නැවත සකසන්න; ක් රියාකාරකම් සහ පිටවීමේදී ස්වයංක් රීයව timer-data.json වෙත සුරකින්න

## ඉක්මන් ආරම්භයක්

[Releases](https://github.com/ZTOLH/precise-timer/releases වෙතින් `PreciseTimer.exe` බාගන්න සහ එය දෙවරක් ක්ලික් කරන්න.
වින්ඩෝස් C# සම්පාදකයේ නිර්මාණය (SDK අවශ් ය නොවේ):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
හැසිරීම පරීක්ෂා කරන්න: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` මුද් රණය කරයි).

## අවශ් යතා

වින්ඩෝස් 10 / 11 (32/64-bit) සහිත.NET Framework 4.x (වින්ඩෝස්10 1803 සිට ඇතුළත් කර ඇත).

## සටහන්

- Lap දත්ත exe අසල `timer-data.json` තුළ ගබඩා කර ඇත; `C:\Program Files` වැනි කියවීමට පමණක් ඇති ෆෝල්ඩර වලින් වළකින්න.
- ජනේලය වසා ඇති අතර ඔරලෝසුව ක් රියාත්මක නොවේ; නැවත විවෘත කිරීම අවසන් වරට නතර වූ කාලය නැවත ලබා දෙයි.

## බලපත් ර සහ ණය

[MIT](../../../LICENSE) © ZTOLH

---

වැඩි විස්තර, තිර රූප සහ සම්පූර්ණ ලේඛනගත කිරීම් සඳහා [සම්පූර්ණ සරල චීන කියවන්නා](../../../README.md)


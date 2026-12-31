[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# නිශ්චිත ටයිමරය

Windows සඳහා තනි ගොනුවක්, අතේ ගෙන යා හැකි, ශුන් ය-අවශ් යතාවයෙන් යුත් මිලි තත්පර ස්ටොප් ඔරලෝසුවක්. 11 KB exe ද්විත්ව ක්ලික් කිරීමෙන් ධාවනය වන අතර අවශ් ය වන්නේ.NET Framework 4.x පමණි.

## විශේෂාංග

- මිලි තත්පර සංදර්ශකය (HH:MM:SS.mmm) ස්ටොප් ඔරලෝසු / QueryPerformanceCounter මගින් බල ගැන්වෙන අතර සෑම 8 ms කට වරක් යාවත්කාලීන වේ
- ආරම්භය / විරාමය / නැවත අරඹන්න
- වටය පටිගත කිරීමේ කාලය සහ මුළු කාලය, නවතම වටය ඉහළින්
- නැවත සකසන්න; ක් රියාවන් සහ පිටවීමේදී timer-data.json වෙත ස්වයංක් රීයව සුරකින්න

## ඉක්මන් ආරම්භයක්

`PreciseTimer.exe` බාගන්න [Releases](https://github.com/ZTOLH/precise-timer/releases) එකෙන් සහ ඒක දෙවරක් ක්ලික් කරන්න.
මූලාශ් රයෙන් Windows C# සම්පාදකය භාවිතා කරමින් ගොඩනඟන්න (SDK අවශ් ය නොවේ):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
හැසිරීම පරීක්ෂා කරන්න: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` මුද් රණය කරයි).

## අවශ් යතා

වින්ඩෝස් 10 / 11 (32/64-බිට්) සමඟ.NET රාමුව 4.x (වින්ඩෝස් 10 1803 සිට ඇතුළත් කර ඇත).

## සටහන්

- ලැප් දත්ත ගබඩා කරන්නේ `timer-data.json` එකේ exe එක ළඟ. කියවන්න විතරයි ෆෝල්ඩර වල ඉන්න එපා, හරියට `C:\Program Files` වගේ.
- කවුළුව වසා ඇති විට ඔරලෝසුව ක් රියා නොකරයි; නැවත විවෘත කිරීමෙන් නතර වූ තත්වයේ අවසාන කාලය නැවත ලබා ගත හැකිය.

## බලපත් ර සහ ණය

[MIT] (LICENSE) © ZTOLH

---

වැඩි විස්තර, තිර රූප සහ සම්පූර්ණ ලේඛනගත කිරීම් සඳහා [සම්පූර්ණ සරල චීන කියවන්නා](../../../README.md)


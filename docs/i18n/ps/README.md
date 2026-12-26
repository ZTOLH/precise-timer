[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ټاکل شوی مهال

د وینډوز لپاره یو واحد فایل، وړیا، صفر-اعتماد ملی ثانیه سټاپ واچ. د 11 KB exe په دوه ځله کلیک کوي او یوازې د جوړ شوي NET چوکاټ 4.x ته اړتیا لري.

## ځانګړتياوې

- د ملی ثانیو ښودنه (HH: MM: SS.mmm) د Stopwatch / QueryPerformanceCounter لخوا ځواکمن ، هر 8 ms تازه شوی
- پیل / توقف / د جمع شوي وخت له لاسه ورکولو پرته دوام ورکړئ
- د پړاو ثبت چې دواړه وخت او ټول وخت ښيي، په سر کې نوی پړاوه
- بیا تنظیم کړئ پداسې حال کې چې وقف شوی؛ د عملونو او وتلو لپاره timer-data.json ته اتومات ساتي

## چټک پېل

له [پرېښودو] (https://github.com/ZTOLH/precise-timer/releases) `PreciseTimer.exe` ډاونلوډ او دوه ځله کلیک وکړئ.
د سرچینې څخه جوړ کړئ چې په وینډوز کې C # کمپایلر کاروي (نه SDK اړتیا):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
چلند چکونه: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (پرینټونه `ALL_CHECKS_PASSED`).

## اړتياوې

د وینډوز 10 / 11 (32/64-bit) سره. د NET چوکاټ 4.x (د Windows 1803 څخه شامل شوي).

## يادښتونه

- د پړاو معلومات په `timer-data.json` ته د exe سره ساتل کیږي؛ لکه `C:\Program Files` یوازې-د لوست پوښۍ مخنیوی.
- .کله چې کړکۍ بنده وي، ګړيال نه چليږي؛ بيا پرانيستل په ځنډول شوي حالت کې تېر شوی وروستي وخت بيازېرمل کيږي

## منښتليک او شکريه

© ZTOLH [MIT](../../../LICENSE)

---

د نورو معلوماتو لپاره، screenshots او بشپړ اسناد، وګورئ [بشپړ ساده چينايي README](../../../README.md)


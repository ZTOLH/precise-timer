[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

שעון עצר ברמת מילי שניות לקובץ יחיד, נייד וללא תלויות עבור Windows. קובץ ה־exe בגודל 11 KB נפתח בלחיצה כפולה וזקוק רק ל־.NET Framework 4.x המובנה.

## תכונות עיקריות

- תצוגת מילי שניות (HH:MM:SS.mmm) המבוססת על Stopwatch / QueryPerformanceCounter, מתרעננת כל 8 מ״ש
- התחלה / השהיה / המשך ללא אובדן הזמן המצטבר
- תיעוד הקפות עם זמן פיצול וזמן כולל, ההקפה האחרונה למעלה
- איפוס בזמן השהיה; שמירה אוטומטית ל־timer-data.json בפעולות ובסגירה

## התחלה מהירה

הורידו את `PreciseTimer.exe` מ־[Releases](https://github.com/ZTOLH/precise-timer/releases) ולחצו עליו לחיצה כפולה.
בנו מהמקור באמצעות מהדר C# המובנה של Windows (אין צורך ב־SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
הריצו בדיקות התנהגות: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (מדפיס `ALL_CHECKS_PASSED`).

## דרישות מערכת

Windows 10 / 11 (32/64 סיביות) עם .NET Framework 4.x (מובנה החל מ־Windows 10 1803).

## הערות

- נתוני ההקפות נשמרים ב־`timer-data.json` לצד ה־exe; הימנעו מתיקיות לקריאה בלבד כמו `C:\Program Files`.
- השעון אינו פועל כל עוד החלון סגור; בפתיחה מחדש משוחזר הזמן האחרון במצב השהיה.

## רישיון וקרדיטים

[MIT](../../../LICENSE) © ZTOLH

---

לכל הפרטים, צילומי מסך והערות טכניות ראו ב [תיעוד מלא בסינית](../../../README.md)


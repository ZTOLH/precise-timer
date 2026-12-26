[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · **עברית** · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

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

[MIT](LICENSE) © ZTOLH

---

לכל הפרטים, צילומי מסך והערות טכניות ראו ב [תיעוד מלא בסינית](README.md)


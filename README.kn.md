[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · **ಕನ್ನಡ** · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer — ನಿಖರ ಮಿಲ್ಲಿಸೆಕೆಂಡ್ ಟೈಮರ್

Windows ಗಾಗಿ ಒಂದೇ ಫೈಲ್, ಪೋರ್ಟಬಲ್, ಯಾವುದೇ ಅವಲಂಬನೆಯಿಲ್ಲದ ಮಿಲ್ಲಿಸೆಕೆಂಡ್ ಸ್ಟಾಪ್‌ವಾಚ್. 11 KB ಯ exe ಡಬಲ್-ಕ್ಲಿಕ್‌ನಲ್ಲಿ ಚಲಿಸುತ್ತದೆ ಮತ್ತು ಸಿಸ್ಟಮ್‌ನಲ್ಲಿರುವ .NET Framework 4.x ಮಾತ್ರ ಅಗತ್ಯವಿದೆ.

## ಪ್ರಮುಖ ವೈಶಿಷ್ಟ್ಯಗಳು

- Stopwatch / QueryPerformanceCounter ಆಧಾರಿತ ಮಿಲ್ಲಿಸೆಕೆಂಡ್ ಪ್ರದರ್ಶನ (HH:MM:SS.mmm), ಪ್ರತಿ 8 ms ಗೆ ನವೀಕರಣ
- ಪ್ರಾರಂಭ / ವಿರಾಮ / ಮುಂದುವರಿಸು ಸಂಗ್ರಹವಾದ ಸಮಯ ಕಳೆಯುವುದಿಲ್ಲ
- ಲ್ಯಾಪ್ ದಾಖಲೆಯಲ್ಲಿ ವಿಭಾಗದ ಸಮಯ ಮತ್ತು ಒಟ್ಟು ಸಮಯ ಎರಡೂ ಕಾಣಿಸುತ್ತವೆ, ಹೊಸ ಲ್ಯಾಪ್ ಮೇಲಿನಲ್ಲಿ
- ವಿರಾಮ ಸ್ಥಿತಿಯಲ್ಲಿ ಮರುಹೊಂದಿಸು; ಪ್ರತಿ ಕ್ರಿಯೆ ಮತ್ತು ಮುಚ್ಚುವಾಗ timer-data.json ಗೆ ಸ್ವಯಂಚಾಲಿತ ಉಳಿತಾಯ

## ತ್ವರಿತ ಪ್ರಾರಂಭ

[Releases](https://github.com/ZTOLH/precise-timer/releases) ನಿಂದ `PreciseTimer.exe` ಡೌನ್‌ಲೋಡ್ ಮಾಡಿ ಡಬಲ್-ಕ್ಲಿಕ್ ಮಾಡಿ.
Windows ನ ಅಂತರ್ನಿರ್ಮಿತ C# ಕಂಪೈಲರ್‌ನಿಂದ ಮೂಲದಿಂದ ನಿರ್ಮಿಸಿ (SDK ಅಗತ್ಯವಿಲ್ಲ):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
ನಡವಳಿಕೆ ಪರಿಶೀಲನೆ: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (`ALL_CHECKS_PASSED` ಮುದ್ರಿಸುತ್ತದೆ).

## ಸಿಸ್ಟಮ್ ಅವಶ್ಯಕತೆಗಳು

.NET Framework 4.x ಜೊತೆ Windows 10 / 11 (32/64-ಬಿಟ್; Windows 10 1803 ರಿಂದ ಅಂತರ್ನಿರ್ಮಿತ).

## ಟಿಪ್ಪಣಿಗಳು

- ಲ್ಯಾಪ್ ಡೇಟಾ exe ಪಕ್ಕದ `timer-data.json` ನಲ್ಲಿ ಉಳಿಯುತ್ತದೆ; `C:\Program Files` ನಂತಹ ಕೇವಲ-ಓದುವ ಫೋಲ್ಡರ್ ತಪ್ಪಿಸಿ.
- ಗಿಡು ಹತ್ತಿರವಾಗಿದ್ದಾಗ ಗಡಿಯಾರ ಚಲಿಸುವುದಿಲ್ಲ; ಮತ್ತೆ ತೆರೆದಾಗ ಕೊನೆಯ ಸಂಗ್ರಹಿತ ಸಮಯ ವಿರಾಮ ಸ್ಥಿತಿಯಲ್ಲಿ ಮರಳುತ್ತದೆ.

---

ಸಂಪೂರ್ಣ ವಿವರ, ಸ್ಕ್ರೀನ್‌ಶಾಟ್ ಮತ್ತು ತಾಂತ್ರಿಕ ಟಿಪ್ಪಣಿಗಳಿಗಾಗಿ ನೋಡಿ [ಸಂಪೂರ್ಣ ಚೀನೀ ದಸ್ತಾವೇಜು](README.md)


[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · **मराठी** · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer — अचूक मिलीसेकंद टायमर

Windows साठी एकच फाइल, पोर्टेबल, शून्य-अवलंबित्व मिलीसेकंद स्टॉपवॉच. 11 KB चा exe डबल-क्लिकवर चालतो आणि फक्त सिस्टममधील .NET Framework 4.x आवश्यक आहे.

## मुख्य वैशिष्ट्ये

- Stopwatch / QueryPerformanceCounter वर आधारित मिलीसेकंद प्रदर्शन (HH:MM:SS.mmm), दर 8 ms नी ताजे
- सुरू / थांबवा / पुन्हा सुरू; थांबवल्यानंतर जमा झालेला वेळ नष्ट होत नाही
- लॅप नोंदीत स्प्लिट वेळ व एकूण वेळ दोन्ही दिसतात, नवीनतम लॅप सर्वात वर
- थांबलेल्या स्थितीत रीसेट; प्रत्येक कृतीवर व बंद करताना timer-data.json मध्ये स्वयंचलित जतन

## झटपट सुरुवात

[Releases](https://github.com/ZTOLH/precise-timer/releases) मधून `PreciseTimer.exe` डाउनलोड करा आणि डबल-क्लिक करा.
Windows च्या अंतर्निहित C# कंपायलरने स्रोतातून बिल्ड करा (SDK लागत नाही):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
वर्तणूक तपासा: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (`ALL_CHECKS_PASSED` छापते).

## सिस्टम आवश्यकता

Windows 10 / 11 (32/64-बिट), .NET Framework 4.x सह (Windows 10 1803 पासून अंतर्निहित).

## टिपा

- लॅप डेटा exe जवळ `timer-data.json` मध्ये जतन होतो; `C:\Program Files` सारख्या केवळ-वाचन फोल्डर टाळा.
- विंडो बंद असताना घड्याळ चालत नाही; पुन्हा उघडल्यावर शेवटचा जमा वेळ थांबलेल्या स्थितीत परत येतो.

---

संपूर्ण तपशील, स्क्रीनशॉट आणि तांत्रिक माहितीसाठी पहा [संपूर्ण चीनी दस्तऐवज](README.md)


[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · **नेपाली** · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer

Windows का लागि एकल-फाइल, पोर्टेबल र निर्भरतारहित मिल्लिसेकेन्ड स्टपवाच। 11 KB को exe डबल-क्लिकले खुल्छ र केवल निर्मित .NET Framework 4.x चाहिन्छ।

## मुख्य विशेषताहरू

- Stopwatch / QueryPerformanceCounter मा आधारित मिल्लिसेकेन्ड प्रदर्शन (HH:MM:SS.mmm), हरेक 8 मा अद्यावधिक
- सुरु / रोक / जारी राख्दा संचित समय हराँदैन
- विभाजित समय र कुल समयसहित ल्याप रेकर्ड, नवीनतम ल्याप माथि
- रोकिएको बेला रिसेट; कार्य र बन्द गर्दा timer-data.json मा स्वतः सुरक्षित

## छिटो सुरुवात

[Releases](https://github.com/ZTOLH/precise-timer/releases) बाट `PreciseTimer.exe` डाउनलोड गरी डबल-क्लिक गर्नुहोस्।
Windows को निर्मित C# कम्पाइलर प्रयोग गरी स्रोतबाट निर्माण गर्नुहोस् (SDK आवश्यक छैन):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
व्यवहार जाँच चलाउनुहोस्: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (`ALL_CHECKS_PASSED` देखाउँछ)।

## प्रणाली आवश्यकताहरू

.NET Framework 4.x भएको Windows 10 / 11 (32/64-बिट)। Windows 10 1803 देखि निर्मित।

## नोटहरू

- ल्याप डाटा exe को छेउको `timer-data.json` मा सुरक्षित हुन्छ; `C:\Program Files` जस्तो केवल-पढ्ने फोल्डरबाट बच्नुहोस्।
- विन्डो बन्द हुँदा घडी चल्दैन; फेरि खोल्दा अन्तिम बितेको समय रोकिएको अवस्थामा पुनर्स्थापित हुन्छ।

## इजाजतपत्र र श्रेय

[MIT](LICENSE) © ZTOLH

---

पूर्ण विवरण, स्क्रिनसट र प्राविधिक नोटहरूका लागि हेर्नुहोस् [पूर्ण चिनियाँ कागजात](README.md)


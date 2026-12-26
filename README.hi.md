[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · **हिन्दी** · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer — सटीक टाइमर

Windows के लिए एकल-फ़ाइल, पोर्टेबल, शून्य-निर्भरता मिलीसेकंड स्टॉपवॉच। 11 KB का exe डबल-क्लिक पर चलता है और केवल अंतर्निहित .NET Framework 4.x की आवश्यकता होती है।

## मुख्य विशेषताएँ

- Stopwatch / QueryPerformanceCounter आधारित मिलीसेकंड प्रदर्शन (HH:MM:SS.mmm), हर 8 ms में ताज़ा
- स्टार्ट / पॉज़ / रिज़्यूम; पॉज़ के बाद संचित समय नहीं खोता
- लैप रिकॉर्ड में स्प्लिट समय और कुल समय दोनों दिखते हैं, नवीनतम लैप सबसे ऊपर
- पॉज़ अवस्था में रीसेट; क्रियाओं और बंद करने पर timer-data.json में स्वतः सहेजता है

## त्वरित आरंभ

[Releases](https://github.com/ZTOLH/precise-timer/releases) से `PreciseTimer.exe` डाउनलोड करें और डबल-क्लिक करें।
Windows के अंतर्निहित C# कंपाइलर से स्रोत से बिल्ड करें (SDK आवश्यक नहीं):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
व्यवहार जाँच चलाएँ: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (`ALL_CHECKS_PASSED` प्रिंट होता है)।

## सिस्टम आवश्यकताएँ

Windows 10 / 11 (32/64-बिट), .NET Framework 4.x सहित (Windows 10 1803 से अंतर्निहित)।

## नोट्स

- लैप डेटा exe के पास `timer-data.json` में रखा जाता है; `C:\Program Files` जैसे केवल-पढ़ने वाले फ़ोल्डर से बचें।
- विंडो बंद रहने पर घड़ी नहीं चलती; पुनः खोलने पर अंतिम संचित समय पॉज़ अवस्था में लौट आता है।

---

पूर्ण विवरण, स्क्रीनशॉट और तकनीकी जानकारी के लिए देखें [पूर्ण चीनी दस्तावेज़](README.md)


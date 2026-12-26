[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

पूर्ण विवरण, स्क्रीनशॉट और तकनीकी जानकारी के लिए देखें [पूर्ण चीनी दस्तावेज़](../../../README.md)


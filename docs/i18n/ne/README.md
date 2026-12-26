[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

[MIT](../../../LICENSE) © ZTOLH

---

पूर्ण विवरण, स्क्रिनसट र प्राविधिक नोटहरूका लागि हेर्नुहोस् [पूर्ण चिनियाँ कागजात](../../../README.md)


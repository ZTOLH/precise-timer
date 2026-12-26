[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · **ភាសាខ្មែរ** · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer

នាឡិកាឈប់មួយឯកសារ ចល័តបាន គ្មានអាស្រ័យភាព សម្រាប់ Windows វាស់ដល់មីល្លីវិនាទី។ ឯកសារ exe ទំហំ 11 KB បើកដោយចុចពីរដង ហើយត្រូវការតែ .NET Framework 4.x ដែលមានស្រាប់។

## មុខងារសំខាន់ៗ

- បង្ហាញមីល្លីវិនាទី (HH:MM:SS.mmm) ដោយប្រើ Stopwatch / QueryPerformanceCounter ធ្វើបច្ចុប្បន្នភាពរៀងរាល់ 8 ms
- ចាប់ផ្ដើម / ផ្អាក / បន្តដោយមិនបាត់បង់ពេលវេលាដែលបានប្រមូល
- កត់ត្រាជុំនីមួយៗ ជាមួយពេលដាច់ដោយឡែក និងពេលសរុប ជុំចុងក្រោយនៅលើឆ្ពោះ
- កំណត់ឡើងវិញពេលផ្អាក; រក្សាទុកដោយស្វ័យប្រវត្តិទៅ timer-data.json ពេលធ្វើសកម្មភាព និងពេលបិទ

## ចាប់ផ្តើមរហ័ស

ទាញយក `PreciseTimer.exe` ពី [Releases](https://github.com/ZTOLH/precise-timer/releases) ហើយចុចពីរដង។
បង្កើតពីប្រភពដោយប្រើកម្មវិធីចងក្រង C# ដែលមានស្រាប់ក្នុង Windows (មិនចាំបាច់ SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
ដំណើរការពិនិត្យឥរិយាបថ: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (បង្ហាញ `ALL_CHECKS_PASSED`)។

## តម្រូវការប្រព័ន្ធ

Windows 10 / 11 (32/64 ប៊ីត) ជាមួយ .NET Framework 4.x (មានស្រាប់តាំងពី Windows 10 1803)។

## កំណត់ចំណាំ

- ទិន្នន័យជុំត្រូវរក្សាទុកក្នុង `timer-data.json` ក្បែរ exe។ ជៀសវាងថតឯកសារអានតែដូចជា `C:\Program Files`។
- នាឡិកាមិនដំណើរការពេលបង្អួចបិទទេ។ ពេលបើកវិញ នឹងស្ដារពេលវេលាចុងក្រោយក្នុងស្ថានភាពផ្អាក។

## អាជ្ញាប័ណ្ណ និងការទទួលស្គាល់

[MIT](LICENSE) © ZTOLH

---

សម្រាប់ព័ត៌មានលម្អិត រូបភាពអេក្រង់ និងកំណត់ចំណាំបច្ចេកទេស សូមមើល [ឯកសារភាសាចិនពេញលេញ](README.md)


[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

[MIT](../../../LICENSE) © ZTOLH

---

សម្រាប់ព័ត៌មានលម្អិត រូបភាពអេក្រង់ និងកំណត់ចំណាំបច្ចេកទេស សូមមើល [ឯកសារភាសាចិនពេញលេញ](../../../README.md)


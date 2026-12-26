[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# درست وقت

ونڊوز لاءِ هڪ واحد فائل ، پورٽيبل ، صفر انحصار واري ملين سيڪنڊن جي اسٽاپ واچ. 11 KB exe ڊبل ڪلڪ سان هلندي آهي ۽ صرف ان ۾ تعمير ٿيل.NET Framework 4.x جي ضرورت هوندي آهي.

## خاصيتون

- ملين سيڪنڊن ڊسپلي (HH:MM:SS.mmm) اسٽاپ واچ / ڪوري پرفارمنس ڪائونٽر سان هلندڙ ، هر 8 ms تي تازه ڪاري ڪئي وئي
- شروع / Pause / ٻيهر شروع ڪرڻ جي وقت جو ڪو به نقصان نه
- ٽرپ رڪارڊ ٻنهي جي تقسيم وقت ۽ ڪل وقت ڏيکاري، مٿي تي تازو دور
- جڏهن ته روڪي رھيو آھي ري سيٽ؛ timer-data. json تي خودڪار بچائي ۽ عملن تي exit

## جلدي شروع

[Releases](https://github.com/ZTOLH/precise-timer/releases کان `PreciseTimer.exe` ڊائون لوڊ ڪريو ۽ ان تي ٻه ڀيرا ڪلڪ ڪريو.
تعمير ڪريو ماخذ کان استعمال ڪندي Windows C # ڪمپيلر (ڪو ايس ڊي ڪي جي ضرورت ناهي):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
رويي جي چڪاس کي هلائي: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (پرنٽ `ALL_CHECKS_PASSED`).

## ضرورتون

ونڊوز 10 / 11 (32/64-bit) سان گڏ. اين ٽي فريم ورڪ 4.x (Windows 10 1803 کان شامل).

## نوٽ

- Lap ڊيٽا exe جي ڀرسان `timer-data.json` ۾ محفوظ آهي؛ صرف پڙهڻ واري فولڊر کان پاسو ڪريو جهڙوڪ `C:\Program Files`.
- جڏهن ته ونڊو بند آهي، ڪلاڪ نه هلندو آهي؛ ٻيهر کولڻ سان آخري وقت ختم ٿي ويو آهي.

## لائسنس ۽ ڪريڊٽ

[MIT](../../../LICENSE) © ZTOLH

---

وڌيڪ تفصيل، اسڪرين شاٽ ۽ مڪمل دستاويز لاءِ ڏسو [مڪمل آسان ٿيل چيني README](../../../README.md)


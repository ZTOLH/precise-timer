[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# صحيح ٽائمر

ونڊوز لاءِ هڪ واحد فائل ، پورٽيبل ، صفر انحصار ملسي سيڪنڊ اسٽاپ واچ. 11 KB exe ڊبل ڪلڪ تي هلندو آهي ۽ صرف بلٽ ان.NET فريم ورڪ 4.x جي ضرورت هوندي آهي.

## خاصيتون

- ملين سيڪنڊ ڊسپلي (HH: MM: SS. mmm) اسٽاپ واچ / QueryPerformanceCounter سان طاقتور ، هر 8ms کي تازو ڪيو ويو
- شروع / رڪاوٽ / گڏيل وقت جي نقصان کان سواء جاري
- lap recording ڏيکاري ٿي ٻئي وقت ۽ مجموعي وقت ، سڀ کان نئون دور مٿي
- ريسٽ جڏهن روڪيو ويو؛ خودڪار طريقي سان ٽائمر-ڊيٽا. json تي عمل ۽ نڪرڻ تي محفوظ ڪندو آهي

## جلدي شروع

`PreciseTimer.exe` کي ڊائونلوڊ ڪريو [Releases](https://github.com/ZTOLH/precise-timer/releases) ۽ ان تي ڊبل ڪلڪ ڪريو.
بلٽ ان ونڊوز سي # ڪمپائلر استعمال ڪندي ماخذ کان تعمير ڪريو (ڪو SDK گهربل ناهي):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
رويي جي چڪاس هلايو: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (پرنٽ `ALL_CHECKS_PASSED`).

## ضرورتون

ونڊوز 10 / 11 (32/64-bit) سان. NET فريم ورڪ 4.x (ونڊوز 10 1803 کان شامل).

## نوٽ

- Lap ڊيٽا `timer-data.json` ۾ محفوظ ٿيل آهي exe جي اڳيان؛ صرف پڙهڻ وارا فولڊر کان بچو جهڙوڪ `C:\Program Files`.
- جڏهن ونڊو بند آهي ته ڪلاڪ نه هلندو آهي؛ ٻيهر کولڻ آخري وقت کي روڪي واري حالت ۾ بحال ڪري ٿو.

## لائسنس ۽ ڪريڊٽ

[MIT] ((LICENSE) © زولھ

---

وڌيڪ تفصيل، اسڪرين شاٽ ۽ مڪمل دستاويز لاءِ ڏسو [مڪمل آسان ٿيل چيني README](../../../README.md)


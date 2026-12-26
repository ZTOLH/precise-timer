[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Windows အတွက် ဖိုင်တစ်ဖိုင်တည်း၊ သယ်ဆောင်ရလွယ်ပြီး မှီခိုမှုကင်းသော မီလီစက္ကန့် နာရီ။ 11 KB exe ကို နှစ်ခေါက်နှိပ်၍ ဖွင့်နိုင်ပြီး မူရင်းပါ .NET Framework 4.x သာ လိုအပ်သည်။

## အဓိက လုပ်ဆောင်ချက်များ

- Stopwatch / QueryPerformanceCounter ကို အခြေခံသော မီလီစက္ကန့်ပြသမှု (HH:MM:SS.mmm)၊ 8 ms တိုင်း အပ်ဒိတ်လုပ်သည်
- စတင် / ခဏရပ် / ပြန်စ လုပ်ဆောင်ရာတွင် စုပြီးသောအချိန် မဆုံးရှုံးပါ
- အကွေ့တစ်ခုချင်းစီကို အပိုင်းအချိန်နှင့် စုစုပေါင်းအချိန်တို့ဖြင့် မှတ်တမ်းတင်ပြီး နောက်ဆုံးအကွေ့က အပေါ်ဆုံးတွင် ပြသသည်
- ခဏရပ်ထားချိန်၍ ပြန်လည်သတ်မှတ်နိုင်သည်။ လုပ်ဆောင်ချက်နှင့် ပိတ်ချိန်တိုင်း timer-data.json သို့ အလိုအလျောက် သိမ်းဆည်းသည်

## အမြန်စတင်ရန်

[Releases](https://github.com/ZTOLH/precise-timer/releases) မှ `PreciseTimer.exe` ကို ဒေါင်းလိုဒ်ရယူပြီး နှစ်ခေါက်နှိပ်ပါ။
Windows မူရင်း C# compiler ဖြင့် အရင်းအမြစ်မှ တည်ဆောက်ပါ (SDK မလိုအပ်ပါ):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
အမူအကျင့်စစ်ဆေးမှု လုပ်ဆောင်ပါ: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (`ALL_CHECKS_PASSED` ကို ပြသသည်)။

## စနစ်လိုအပ်ချက်များ

.NET Framework 4.x ပါဝင်သော Windows 10 / 11 (32/64-bit)။ Windows 10 1803 မှစ၍ မူရင်းပါဝင်သည်။

## မှတ်ချက်များ

- အကွေ့ဒေတာကို exe နံဘေးရှိ `timer-data.json` တွင် သိမ်းသည်။ `C:\Program Files` ကဲ့သို့ ဖတ်ရုံသာဖိုလ်ဒါများကို ရှောင်ပါ။
- ဝင်းဒိုးပိတ်ထားချိန်တွင် နာရီမလည်ပါ။ ပြန်ဖွင့်သောအခါ နောက်ဆုံးကုန်ဆုံးချိန်ကို ခဏရပ်အခြေအနေဖြင့် ပြန်လည်ရရှိစေသည်။

## လိုင်စင်နှင့် ကျေးဇူးတင်စကား

[MIT](../../../LICENSE) © ZTOLH

---

အသေးစိတ်၊ ဖန်သားပြင်ဓာတ်ပုံနှင့် နည်းပညာမှတ်ချက်များအတွက် ကြည့်ပါ [အပြည့်အစုံ တရုတ်စာရွက်စာတမ်း](../../../README.md)


[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ନିର୍ଦ୍ଦିଷ୍ଟ ସମୟ

ୱିଣ୍ଡୋସ ପାଇଁ ଏକକ ଫାଇଲ, ପୋର୍ଟେବଲ୍, ଶୂନ୍ୟ ନିର୍ଭରଶୀଳତା ମିଲି ସେକେଣ୍ଡ୍ ଷ୍ଟପୱାଚ୍ _ 11 KB exe ଡବଲ୍ କ୍ଲିକ୍ ସହିତ ଚାଲୁଥାଏ ଏବଂ କେବଳ ବିଲ୍ଟ-ଇନ୍.NET ଫ୍ରେମୱାର୍କ 4.x ଆବଶ୍ୟକ କରେ _

## ବିଶେଷତା

- ମିଲି ସେକେଣ୍ଡ୍ ଡିସପ୍ଲେ (HH:MM:SS.mmm) ଷ୍ଟପୱାଚ୍ / କ୍ୱେରିପରଫର୍ମାନ୍ସ କାଉଣ୍ଟର ଦ୍ୱାରା ପରିଚାଳିତ, ପ୍ରତି 8 ms ରେ ନବୀକରଣ
- ଆରମ୍ଭ / ବିରତି / ପୁନଃଚାଳନ କରନ୍ତୁ _ କୌଣସି ଧାର୍ଯ୍ୟ ସମୟ ନଷ୍ଟ ନକରି
- ଉଭୟ ଭାଗ ସମୟ ଏବଂ ସମୁଦାୟ ସମୟ ଦେଖାଉଥିବା ରନ ରେକର୍ଡିଂ, ଶୀର୍ଷରେ ନୂତନତମ ରାଉଣ୍ଡ
- ଅଟକିଥିବା ସମୟରେ ରିସେଟ୍ କରନ୍ତୁ; ଟାଇମର୍-ଡାଟା.ଜସନକୁ ଆପେଆପେ ସେଭ୍ କରେ

## ଶୀଘ୍ର ଆରମ୍ଭ

[Releases](https://github.com/ZTOLH/precise-timer/releases ରୁ `PreciseTimer.exe` ଡାଉନଲୋଡ୍ କରନ୍ତୁ ଏବଂ ଏହାକୁ ଦ୍ବି-କ୍ଲିକ୍ କରନ୍ତୁ।
ୱିଣ୍ଡୋସ C# କମ୍ପାଇଲର ବ୍ୟବହାର କରି ଉତ୍ସରୁ ନିର୍ମାଣ କରନ୍ତୁ (କିଛି SDK ଆବଶ୍ୟକ ନାହିଁ):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
ଆଚରଣ ଯାଞ୍ଚ କରନ୍ତୁ: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` ଛପା)

## ଆବଶ୍ୟକତା

.NET Framework 4.x ସହିତ Windows 10 / 11 (32/64-bit) (Windows 10 1803 ରୁ ଅନ୍ତର୍ଭୁକ୍ତ) ।

## ନୋଟ

- ଲାପ ଡାଟା exe ପାଖରେ `timer-data.json` ରେ ଷ୍ଟୋର ହୋଇଥାଏ; ଯେପରି `C:\Program Files` ଭଳି କେବଳ ପଢିବା ପାଇଁ ଥିବା ଫୋଲଡରକୁ ଏଡ଼ାଇ ଦିଅନ୍ତୁ ।
- ୱିଣ୍ଡୋ ବନ୍ଦ ଥିବା ସମୟରେ ଘଣ୍ଟା ଚାଲୁ ନଥାଏ; ପୁନଃ ଖୋଲିବା ଦ୍ୱାରା ଶେଷ ସମୟର ଅବଧିକୁ ପୁନଃସ୍ଥାପନ କରାଯାଇଥାଏ।

## ଲାଇସେନ୍ସ ଓ କ୍ରେଡିଟ୍

[MIT](../../../LICENSE) © ZTOLH

---

ଅଧିକ ସୂଚନା, ସ୍କ୍ରିନଶଟ୍ ଏବଂ ସମ୍ପୂର୍ଣ୍ଣ ଦସ୍ତାବିଜ ପାଇଁ ଦେଖନ୍ତୁ [ସରଳୀକୃତ ଚାଇନିଜ୍ ରିଡମ୍](../../../README.md)


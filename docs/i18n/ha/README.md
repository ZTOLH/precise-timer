[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer — Agogon Millisecond Mai Daidaito

Agogon ƙara daidaito na millisecond mai fayil ɗaya, wanda za a iya ɗauka, ba tare da wani abu da ya dogara da shi ba don Windows. Fayil ɗin exe na 11 KB yana aiki da danna sau biyu kuma yana buƙatar .NET Framework 4.x da ke cikin tsarin kawai.

## Manyan Siffofi

- Nuna millisecond (HH:MM:SS.mmm) ta amfani da Stopwatch / QueryPerformanceCounter, yana sabuntawa kowace 8 ms
- Fara / Dakata / Ci gaba ba tare da rasa lokacin da aka tara ba
- Rikodin zagaye yana nuna lokacin sashe da jimla tare, sabon zagaye a saman
- Sake saiti yayin da yake tsaye; yana adana kai tsaye zuwa timer-data.json lokacin aiki da rufewa

## Fara Da Sauri

Sauke `PreciseTimer.exe` daga [Releases](https://github.com/ZTOLH/precise-timer/releases) sannan danna sau biyu.
Gina daga tushe da mai haɗa C# da ke cikin Windows (ba a buƙatar SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Duba halayen shirin: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (yana buga `ALL_CHECKS_PASSED`).

## Abubuwan Da Ake Bukata

Windows 10 / 11 (32/64-bit) tare da .NET Framework 4.x (an haɗa shi tun Windows 10 1803).

## Bayanan Kula

- Bayanan zagaye ana adana su a `timer-data.json` kusa da exe; guji manyan fayiloli masu karatu kawai kamar `C:\Program Files`.
- Agogon baya aiki lokacin da taga ta rufe; sake buɗewa yana dawo da lokacin ƙarshe a yanayin tsayawa.

---

Don cikakkun bayanai, hotunan allo da bayanan fasaha, duba [Cikakken Takardar Sinanci](../../../README.md)


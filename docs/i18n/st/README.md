[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Nako e Nepahetseng

E na le faele e le 'ngoe, e nkehang habonolo, ea ho emisa nako ea milliseconds bakeng sa Windows. 11 KB exe e matha ka ho penya habeli mme e hloka feela.NET Framework 4.x e kenyelelitsoeng.

## Likarolo

- Pontšo ea millisecond (HH:MM:SS.mmm) e tsamaisoa ke Stopwatch / QueryPerformanceCounter, e nchafatsoa ka metsotsoana e meng le e meng e 8
- Qala / Khaotsa / Qala hape ntle le ho lahleheloa ke nako e bokelletsoeng
- Ho rekota ha potoloho ho bonts'a nako e arotsoeng le nako eohle, potoloho ea morao-rao ka holimo
- Reset ha e ntse e emisoa; Auto-saves ho timer-data.json ka liketso le ho tsoa

## Qala ka Potlako

Khoasolla `PreciseTimer.exe` ho [Liphatlalatso](https://github.com/ZTOLH/precise-timer/releases) ebe u tobetsa habeli.
Haha ho tloha mohloling o sebelisa e hahiloeng-in Windows C # sebapadi (ha ho SDK hlokahala):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Etsa liteko tsa boitšoaro: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (e hatisa `ALL_CHECKS_PASSED`).

## Litlhoko

Windows 10 / 11 (32/64-bit) e nang le.NET Framework 4.x (e kenyelelitsoe ho tloha ka Windows 10 1803).

## Litokomane

- Lintlha tsa Lap li bolokiloe ho `timer-data.json` haufi le exe; qoba lifaele tse balang feela tse kang `C:\Program Files`.
- Oache ha e sebetse ha fensetere e koetsoe; ho bula hape ho khutlisa nako ea ho qetela e fetileng ka boemo bo emeng.

## Laesense & Likoloto

[MIT](../../../LICENSE) © ZTOLH

---

Bakeng sa lintlha tse eketsehileng, litšoantšo tsa skrini le litokomane tse feletseng, sheba [README e Feletseng ea Sechaena se Bonolo](../../../README.md)


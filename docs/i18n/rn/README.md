[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Igihe co kwiyumvira

Ni isaha y'ikiringo c'iminuta icenda y'amasaha, igendanwa, idakoreshwa mu gihe c'iminota mikeyi.

## Ibimenyetso

- Iyerekanwa ry'amasegonda (HH:MM:SS.mmm) rifise ubushobozi bwa Stopwatch / QueryPerformanceCounter, rigasubirwamwo buri 8 ms
- Gutangura / Guhagarika / Gutangura ata gihe c'ukugwiza
- Amashusho y'umuganura yerekana umwanya wagabanije n'igihe cose, umuganura mushasha uri hejuru
- Gusubizaho igihe uhagaze; gukiza mu buryo bw'igitoro ku gihe-data.json ku bikorwa no ku kuva

## Gutangura ningoga

Nuce ukuraho `PreciseTimer.exe` kuri [Releases](https://github.com/ZTOLH/precise-timer/releases) maze ugakome incuro zibiri.
Niwubaka uvuye ku musoko ukoresheje icuma co guherura c'urwego rwa Windows C# (nta SDK ikenewe):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Gukurikirana inyifato: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (rungika `ALL_CHECKS_PASSED`).

## Ibisabwa

Windows 10 / 11 (32/64-bit) ifise.NET Framework 4.x (yarimwo kuva muri Windows 10 1803).

## Amanota

- Amakuru y'ikibanza ca `timer-data.json` arazigamwa iruhande ya exe; wirinde ama folders asomwa gusa nka `C:\Program Files`.
- Iyo isaha ifunze, ntiyigenda; iyo yasubiye kwugurura iratuma igihe ca nyuma kimaze guhera kiba carahagaze.

## Urutonde rw'ibitabu vy'umutsindo

[MIT](../../../LICENSE) © ZTOLH

---

Ushaka kumenya n'ibindi, amafoto y'icaduka be n'ibitabu vy'ido n'ido, raba [INKURU Y'IGICHINESE YORONDIWE mu buryo bworoshe](../../../README.md)


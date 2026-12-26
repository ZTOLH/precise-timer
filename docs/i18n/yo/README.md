[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Àkókò Tí Ó Ṣe Pàtàkì

Oju-iwe kan, ti o ni gbigbe, ti ko ni igbẹkẹle milliseconds fun Windows. 11 KB exe n ṣiṣẹ lori tẹ lẹmeji ati pe o nilo nikan.NET Framework 4.x ti a fi sinu.

## Àwọn Àmì

- Ifihan milimita (HH:MM:SS.mmm) ti o ni agbara nipasẹ Stopwatch / QueryPerformanceCounter, ti a ṣe imudojuiwọn ni gbogbo 8 ms
- Ṣiṣeto / Pause / Bẹrẹ̀ láìní ìparun àkókò tí ó ti ń pọ̀
- Àkọsílẹ̀ ìyípadà tó fi àkókò pín-in àti àkókò àpapọ̀ hàn, ìyípadà tuntun ló wà ní òkè
- Ṣeto pada nigba ti paused; Auto-fipamọ si timer-data.json lori awọn iṣe ati jade kuro

## Ẹsẹ̀kẹsẹ̀ Yí Iṣẹ́ Dání

Ṣe ìlépa `PreciseTimer.exe` láti [Releases](https://github.com/ZTOLH/precise-timer/releases) kí o sì tẹ̀ lé e.
Ṣiṣẹ lati orisun nipa lilo agbekalẹ Windows C # compiler (ko si SDK nilo):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Ṣiṣẹ awọn iṣayẹwo ihuwasi: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (ti o tẹ `ALL_CHECKS_PASSED`).

## Àwọn Ohun Tí A Nílò

Windows 10 / 11 (32/64-bit) pẹlu.NET Framework 4.x (ti a ti fi sinu lati Windows 10 1803).

## Àwọn àlàyé

- A máa ń fi àwọn ìsọfúnni tó wà nínú àtẹ̀sílẹ̀ náà pa mọ́ sínú `timer-data.json` lẹ́gbẹ̀ẹ́ exe; má ṣe lo àwọn fọ́tò tí a lè kà nìkan bí `C:\Program Files`.
- Àwòrán náà kò lè ṣiṣẹ́ nígbà tí wọ́n bá ti pa wénìfẹ̀ẹ́; téèyàn bá tún ṣí i, ó máa ń jẹ́ kó rí ìgbà tó kọjá lọ́nà tó dúró.

## Ètò àti Àǹfààní

[ÀWỌN](../../../LICENSE) © ZTOLH

---

Fún ìsọfúnni síwájú sí i, àwọn àwòrán àpapọ̀ àti ìwé tó kún fún ẹ̀rí, wo [ÀWỌN Ẹ̀SÍ TÓ WÒ DÁKÙTÚ Lórí èdè Ṣáínà](../../../README.md)


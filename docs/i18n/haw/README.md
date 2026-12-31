[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

He faila hoʻokahi, ka mea lawe lima, ke kū'ē i nā milliseconds no Windows. Hoʻokō ʻia ka 11 KB exe ma kahi kaomi-kaomi a pono wale nō ka NET Framework 4.x i kūkulu ʻia.

## Nā Hiʻohiʻona

- Ka hōʻike milisecond (HH: MM: SS.mmm) i hoʻoulu ʻia e Stopwatch / QueryPerformanceCounter, hou ʻia kēlā me kēia 8 ms
- Hoʻomaka / Pau / Hou me ka ʻole o ka nalowale o ka manawa i hoʻopaʻa ʻia
- Hoʻoili lap e hōʻike ana i ka manawa hoʻokae a me ka manawa holomua, ka lā hou loa ma luna
- Hoʻohou i ka wā hoʻopau; e mālama mau ana i ke kauoha-data.json ma nā hana a me ka hōʻea

## Ka hoʻomaka wikiwiki

Hoʻoiho `PreciseTimer.exe` mai [Releases] (https://github.com/ZTOLH/precise-timer/releases) a kaomi ʻelua iā ia.
Hoʻokumu mai ka pūnaehana e hoʻohana ana i ka Windows C # compiler (ʻaʻohe SDK e pono ai):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Hoʻokō i nā hōʻike hoʻomanawanui: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (hopu `ALL_CHECKS_PASSED`).

## Nā pono

Windows 10 / 11 (32/64-bit) me ka.NET Framework 4.x (i hoʻohui ʻia mai ka Windows 2018).

## Nā Mana

- Hoʻouna ʻia ka ʻike lap i `timer-data.json` ma kahi o ka exe; e pale aku i nā pūnāwai heluhelu wale nō, pēlā no ka `C:\Program Files`.
- ʻAʻole e holo ka hola i ka wā i pani ai ka papahele; ke wehe hou nei, ho'ōla ia i ka manawa hope loa i hala ma ka moku'āina pau.

## Kaʻana like & Credits

[MIT](../../../LICENSE) © ZTOLH

---

No nā kiko'ī hou aʻe, screenshots a me ka palapala piha, e nānā i [Full Chinese hoʻohālike README](../../../README.md)


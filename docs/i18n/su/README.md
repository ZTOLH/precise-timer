[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Hiji-file, portabel, nol-dependensi millisecond stopwatch pikeun Windows. The 11 KB exe ngalir dina ganda-klik jeung ngan perlu diwangun-di.NET kerangka 4.x.

## Fitur-fitur

- Tampilan milidetik (HH:MM:SS.mmm) didukung ku Stopwatch / QueryPerformanceCounter, diresmikeun unggal 8 ms
- Mimitian / pause / neruskeun tanpa leungitna accumulated waktu
- Rékaman lap némbongkeun duanana waktu dibagi jeung total waktu, lap panganyarna di luhur
- Reset bari paused; otomatis nyimpen ka timer-data.json dina lampah jeung kaluar

## Mimiti Gancang

Ngundeur `PreciseTimer.exe` ti [Releases](https://github.com/ZTOLH/precise-timer/releases) jeung klik dua kali eta.
Ngawangun tina sumber ngagunakeun diwangun-di Windows C # compiler (no SDK diperlukeun):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Ngajalankeun pariksa paripolah: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (nyitak `ALL_CHECKS_PASSED`).

## Syarat

Windows 10 / 11 (32/64-bit) kalawan.NET Framework 4.x (kaasup saprak Windows 10 1803).

## Catetan

- Data lap disimpen dina `timer-data.json` di gigireun exe; hindarkeun read-only folder saperti `C:\Program Files`.
- Jam teu ngajalankeun bari jandela ditutup; muka deui mulihkeun waktu nu kaliwat panungtungan dina kaayaan jeda.

## Lisénsi & Kredit

[MIT](../../../LICENSE) © ZTOLH

---

Pikeun leuwih jéntré, screenshots jeung dokuméntasi lengkep, tingali [Bacaan Basa Cina Nu Dibasajankeun](../../../README.md)


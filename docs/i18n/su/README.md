[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Hiji-file, portabel, nol-dependence millisecond stopwatch pikeun Windows. 11 KB exe ngajalankeun dina klik ganda sarta ngan merlukeun diwangun-di.NET Framework 4.x.

## Fitur-fitur

- tampilan millisecond (HH:MM:SS.mmm) Powered by Stopwatch / QueryPerformanceCounter, refreshed unggal 8 ms
- Dimimitian / Pause / Ngabalikan tanpa kaleungitan waktos anu akumulasi
- Rekaman lap némbongkeun duanana waktu dibagi jeung total waktu, lap panganyarna di luhur
- Reset bari di pause; otomatis nyimpen ka timer-data.json dina tindakan jeung kaluar

## Mimiti Gancang

Unduh `PreciseTimer.exe` ti [Rilis](https://github.com/ZTOLH/precise-timer/releases) jeung klik ganda.
Ngawangun ti sumber ngagunakeun built-in Windows C # compiler (no SDK diperlukeun):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Ngajalankeun cek paripolah: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (cetakan `ALL_CHECKS_PASSED`).

## Syarat

Windows 10 / 11 (32/64-bit) kalawan.NET Framework 4.x (dibales ti Windows 10 1803).

## Catetan

- Data lap disimpen dina `timer-data.json` gigireun exe; ulah folder-only maca kayaning `C:\Program Files`.
- Jam teu ngajalankeun bari jandela ditutup; muka deui mulihkeun waktu panungtungan di kaayaan pause.

## Lisénsi & Kredit

[MIT](../../../LICENSE) © ZTOLH

---

Pikeun leuwih jéntré, screenshots jeung dokuméntasi lengkep, tingali [Bacaan Basa Cina Nu Dibasajankeun](../../../README.md)


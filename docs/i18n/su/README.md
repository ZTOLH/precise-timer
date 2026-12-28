[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Stopwot di satu file, portabel, tanpa ketergantungan, untuk millisecond di Windows. Eksekuisi 11 KB bisa dijalankan dengan double-click dan hanya membutuhkan.NET Framework 4.x yang sudah terinstal.

## Fitur-fitur

- Tampilan milidetik (HH:MM:SS.mmm) berbasis Stopwatch / QueryPerformanceCounter, diperbarui setiap 8 ms
- Mulai / Jeda / Lanjut tanpa kehilangan waktu yang telah dikumpulkan
- Catatan lap menunjukkan waktu split dan total waktu, dengan lap terbaru di atas
- Reset saat jeda; otomatis disimpan ke timer-data.json saat tindakan dan keluar

## Mimiti Gancang

Unduh `PreciseTimer.exe` dari [Releases](https://github.com/ZTOLH/precise-timer/releases) lalu double-click file tersebut.
Bangun dari sumber menggunakan kompiler C# bawaan Windows (tidak perlu SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Jalankan pemeriksaan perilaku: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (mencetak `ALL_CHECKS_PASSED`).

## Syarat

Windows 10 / 11 (32/64-bit) dengan.NET Framework 4.x (termasuk sejak Windows 10 versi 1803).

## Catetan

- Data lap disimpan di `timer-data.json` di samping eksekuisi; hindari folder yang tidak bisa dibaca seperti `C:\Program Files`.
- Jam tidak berjalan saat jendela tertutup; membuka kembali akan mengembalikan waktu yang telah berlalu dalam keadaan jeda.

## Lisénsi & Kredit

[MIT](../../../LICENSE) © ZTOLH

---

Pikeun leuwih jéntré, screenshots jeung dokuméntasi lengkep, tingali [Bacaan Basa Cina Nu Dibasajankeun](../../../README.md)


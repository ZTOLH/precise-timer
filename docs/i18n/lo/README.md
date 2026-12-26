[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

ໂມງ stopwatch ຫນຶ່ງໄຟລ໌, ສາມາດບັນຈຸໄດ້, ບໍ່ມີການຂຶ້ນກັບພັນສອງວິນາທີ ສໍາ ລັບ Windows. exe 11 KB ດໍາ ເນີນດ້ວຍການກົດສອງຄັ້ງແລະພຽງແຕ່ຕ້ອງການ.NET Framework 4.x ທີ່ສ້າງຂື້ນໃນຕົວເອງ.

## ຄຸນລັກສະນະ

- ຫນ້າ ຈໍ Millisecond (HH:MM:SS.mmm) ໂດຍໃຊ້ເຄື່ອງ Stopwatch / QueryPerformanceCounter, ປັບປຸງທຸກໆ 8 ms
- ເລີ່ມຕົ້ນ / ຢຸດຕິການ / ເລີ້ມຕົ້ນໂດຍບໍ່ມີການສູນເສຍເວລາທີ່ສົມບູນ
- ການບັນທຶກຮອບທີ່ສະແດງທັງເວລາແບ່ງອອກແລະເວລາລວມ, ຮອບ ໃຫມ່ ສຸດເທິງ
- ການຕັ້ງຄ່າຄືນ ໃຫມ່ໃນຂະນະທີ່ຢຸດ; ປະຫຍັດອັດຕະໂນມັດກັບ timer-data.json ກ່ຽວກັບການກະ ທໍາ ແລະອອກ

## ເລີ່ມຕົ້ນໄວ

ດາວໂຫລດ `PreciseTimer.exe` ຈາກ [Releases](https://github.com/ZTOLH/precise-timer/releases) ແລະກົດສອງຄັ້ງມັນ.
ສ້າງຈາກແຫຼ່ງໂດຍໃຊ້ເຄື່ອງດັດແປງ Windows C # ທີ່ສ້າງຂື້ນ (ບໍ່ ຈໍາ ເປັນຕ້ອງມີ SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
ດໍາ ເນີນການກວດສອບພຶດຕິ ກໍາ: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (ພິມ `ALL_CHECKS_PASSED`).

## ຄວາມຕ້ອງການ

Windows 10 / 11 (32/64-bit) ກັບ.NET Framework 4.x (ລວມຕັ້ງແຕ່ Windows 10 1803).

## ບັນທຶກ

- ຂໍ້ມູນ Lap ແມ່ນເກັບຮັກສາໄວ້ໃນ `timer-data.json` ຢູ່ຂ້າງ exe; ຫຼີກລ້ຽງໂຟນເດີທີ່ອ່ານເທົ່ານັ້ນເຊັ່ນ: `C:\Program Files`.
- ໂມງບໍ່ແລ່ນໃນຂະນະທີ່ປ່ອງຢ້ຽມປິດ; ການເປີດຄືນຟື້ນຄືນເວລາທີ່ຜ່ານມາໃນສະພາບຢຸດເຊົາ.

## ໃບອະນຸຍາດ & ກູ້ຢືມ

[MIT](../../../LICENSE) © ZTOLH

---

ສໍາລັບລາຍລະອຽດເພີ່ມເຕີມ, ຮູບພາບຈໍແລະເອກະສານທີ່ເຕັມໄປດ້ວຍ, ເບິ່ງ [README ຈີນທີ່ງ່າຍດາຍເຕັມ](../../../README.md)


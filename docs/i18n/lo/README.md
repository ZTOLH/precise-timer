[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

ໂມງຊົ່ວໂມງ millisecond ແບບໂຟນດາວໂຫຼດດຽວ, ສາມາດນໍາໄປໃຊ້ໄດ້, ບໍ່ມີການຂຶ້ນກັບໃດໆສໍາລັບ Windows. exe 11 KB ແລ່ນດ້ວຍການຄລິກສອງຄັ້ງແລະພຽງແຕ່ຕ້ອງການ.NET Framework 4.x ທີ່ສ້າງໄວ້ເທົ່ານັ້ນ.

## ຄຸນລັກສະນະ

- ການສະແດງ millisecond (HH: MM: SS.mmm) ໂດຍໃຊ້ລະບົບ Stopwatch / QueryPerformanceCounter, ປັບປຸງ ໃຫມ່ ທຸກໆ 8 ms
- ເລີ່ມ / ຢຸດເຊົາ / ສືບຕໍ່ໂດຍບໍ່ມີການສູນເສຍເວລາສະສົມ
- ການບັນທຶກຮອບທີ່ສະແດງທັງເວລາແບ່ງແລະເວລາລວມ, ຮອບ ໃຫມ່ ທີ່ສຸດຢູ່ເທິງ
- Reset ໃນຂະນະທີ່ຢຸດ; auto-saves ກັບ timer-data.json ກ່ຽວກັບການກະທໍາແລະອອກຈາກ

## ເລີ່ມຕົ້ນໄວ

ດາວໂຫລດ `PreciseTimer.exe` ຈາກ [Releases](https://github.com/ZTOLH/precise-timer/releases) ແລະຄລິກສອງຄັ້ງໃສ່ມັນ.
ສ້າງຈາກແຫຼ່ງໂດຍໃຊ້ Windows C# compiler ທີ່ສ້າງເຂົ້າມາ (ບໍ່ຕ້ອງການ SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
ດໍາເນີນການກວດສອບພຶດຕິ ກໍາ: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (ພິມ `ALL_CHECKS_PASSED`).

## ຄວາມຕ້ອງການ

Windows 10 / 11 (32/64-bit) ກັບ.NET Framework 4.x (ລວມຕັ້ງແຕ່ Windows 10 1803).

## ບັນທຶກ

- ຂໍ້ມູນ Lap ຖືກເກັບໄວ້ໃນ `timer-data.json` ຂ້າງ exe; ຫຼີກລ້ຽງແຟ້ມອ່ານເທົ່ານັ້ນເຊັ່ນ: `C:\Program Files`.
- ໂມງບໍ່ໄດ້ແລ່ນໃນຂະນະທີ່ປ່ອງຢ້ຽມຖືກປິດ; ການເປີດຄືນ ໃຫມ່ ຈະຟື້ນຟູເວລາທີ່ຜ່ານໄປສຸດທ້າຍໃນສະຖານະການຢຸດເຊົາ.

## ໃບອະນຸຍາດ & ກູ້ຢືມ

[MIT] ((LICENSE) © ZTOLH

---

ສໍາລັບລາຍລະອຽດເພີ່ມເຕີມ, ຮູບພາບຈໍແລະເອກະສານທີ່ເຕັມໄປດ້ວຍ, ເບິ່ງ [README ຈີນທີ່ງ່າຍດາຍເຕັມ](../../../README.md)


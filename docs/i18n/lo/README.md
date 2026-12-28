[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

ພື້ນທີ່ເປັນໄລຍະເຄື່ອງທີ່ມີຂະໜາດດຽວ, ຄົບຖ້າ, ການໃຊ້ບໍ່ຕ້ອງການ, ເພື່ອເບິ່ງເວລາທີ່ມີຄຸນສົງຄາມໃນ Windows. ການເຮັດໃຫ້ເປັນໄລຍະເຄື່ອງ 11 KB ທີ່ສາມາດເຮັດໄດ້ໂດຍການເຂົ້າໃຈແລະຕ້ອງການເທິງ.NET Framework 4.x ທີ່ຖືກເຊື່ອມຕໍ່ມາ.

## ຄຸນລັກສະນະ

- ການເບິ່ງເວລາໃນເຄື່ອງທີ່ມີຄຸນສົງຄາມ (HH:MM:SS.mmm) ທີ່ຖືກສະເພາະໂດຍ Stopwatch / QueryPerformanceCounter, ການປິ້ນແລ້ວທັງໝົດ 8 ms
- ການເລີ່ມຕົ້ນ / ການຢູ່ໃນສະຖານທີ່ / ການເລີ່ມຕົ້ນອີກຄັ້ງ, ມັນບໍ່ມີການສົ່ງເຂົ້າໃນເວລາທີ່ຖືກເຮັດ
- ການຄົ້ນຫາຂອງເຄື່ອງທີ່ມີຄຸນສົງຄາມທີ່ສະແດງເຖິງເວລາທີ່ເກີດຂຶ້ນແລະເວລາທີ່ມີຄຸນສົງຄາມທັງໝົດ, ການຄົ້ນຫາທີ່ໃຊ້ໃນເວລາທີ່ສຸດຢູ່ເທິງ
- ການຕັ້ງຄ່າໃນເວລາທີ່ຢູ່ໃນສະຖານທີ່; ການບັນທຶກອອກມາເອງໃນ timer-data.json ໃນການເຮັດການປະຕິບັດແລະການອອກຈາກໂປຣແກຣມ

## ເລີ່ມຕົ້ນໄວ

ກຳລັງລ້ຽງ `PreciseTimer.exe` ຈາກ [Releases](https://github.com/ZTOLH/precise-timer/releases) ແລະເຮັດໃຫ້ເຂົ້າໃຈມັນ.
ການສ້າງໂດຍເອີ້ນໃນເຄື່ອງຈັບຂອງ Windows C# (ບໍ່ຕ້ອງການ SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
ການເຮັດການສະແດງຄວາມຄິດ: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (ພົບ `ALL_CHECKS_PASSED`).

## ຄວາມຕ້ອງການ

Windows 10 / 11 (32/64-bit) ທີ່ມີ.NET Framework 4.x (ຖືກເຊື່ອມຕໍ່ມາແລ້ວຕົ້ນຈາກ Windows 10 1803).

## ບັນທຶກ

- ການບັນທຶກຂອງເຄື່ອງທີ່ມີຄຸນສົງຄາມຖືກບັນທຶກໃນ `timer-data.json` ທີ່ຢູ່ກ່ອນເຄື່ອງຈັບ; ກະລຸນາເຮັດໃຫ້ບໍ່ມີເຂົ້າໃຈທີ່ເປັນເອກະລາດເຊິ່ງເປັນ `C:\Program Files`.
- ການເຮັດໃຫ້ເຄື

## ໃບອະນຸຍາດ & ກູ້ຢືມ

[MIT](../../../LICENSE) © ZTOLH

---

ສໍາລັບລາຍລະອຽດເພີ່ມເຕີມ, ຮູບພາບຈໍແລະເອກະສານທີ່ເຕັມໄປດ້ວຍ, ເບິ່ງ [README ຈີນທີ່ງ່າຍດາຍເຕັມ](../../../README.md)


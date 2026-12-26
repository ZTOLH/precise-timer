[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer — นาฬิกาจับเวลามิลลิวินาทีแม่นยำ

นาฬิกาจับเวลามิลลิวินาทีแบบไฟล์เดียว พกพาได้ ไม่มี dependency สำหรับ Windows ไฟล์ exe ขนาด 11 KB เปิดด้วยการดับเบิลคลิก และต้องการเพียง .NET Framework 4.x ที่มีอยู่ในระบบ

## ฟีเจอร์หลัก

- แสดงผลระดับมิลลิวินาที (HH:MM:SS.mmm) ใช้ Stopwatch / QueryPerformanceCounter รีเฟรชทุก 8 ms
- เริ่ม / หยุดชั่วคราว / ดำเนินการต่อ โดยไม่สูญเสียเวลาที่สะสมไว้
- บันทึกรอบแสดงทั้งเวลาช่วงและเวลารวม พร้อมรอบล่าสุดอยู่ด้านบนสุด
- รีเซ็ตได้ขณะหยุดชั่วคราว บันทึกอัตโนมัติลง timer-data.json ทุกครั้งที่ทำงานและเมื่อปิด

## เริ่มต้นอย่างรวดเร็ว

ดาวน์โหลด `PreciseTimer.exe` จาก [Releases](https://github.com/ZTOLH/precise-timer/releases) แล้วดับเบิลคลิก
สร้างจากซอร์สด้วยคอมไพเลอร์ C# ที่มีใน Windows (ไม่ต้องมี SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
ทดสอบพฤติกรรม: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (พิมพ์ `ALL_CHECKS_PASSED`)

## ความต้องการของระบบ

Windows 10 / 11 (32/64-bit) พร้อม .NET Framework 4.x (มีมาตั้งแต่ Windows 10 1803)

## ข้อควรระวัง

- ข้อมูลรอบเก็บใน `timer-data.json` ข้างไฟล์ exe หลีกเลี่ยงโฟลเดอร์อ่านอย่างเดียวเช่น `C:\Program Files`
- ขณะปิดหน้าต่างนาฬิกาจะไม่เดิน เมื่อเปิดใหม่จะกู้เวลาสะสมล่าสุดในสถานะหยุดชั่วคราว

---

ดูรายละเอียด ภาพหน้าจอ และหมายเหตุทางเทคนิคได้ที่ [เอกสารภาษาจีนฉบับเต็ม](../../../README.md)


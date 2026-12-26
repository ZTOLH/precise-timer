[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · **ไทย** · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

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

ดูรายละเอียด ภาพหน้าจอ และหมายเหตุทางเทคนิคได้ที่ [เอกสารภาษาจีนฉบับเต็ม](README.md)


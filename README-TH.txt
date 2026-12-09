Souksan Property v2 — แยกข้อมูล
ใช้ Firebase โปรเจกต์ usb1-a6129 เดิม ไม่เปลี่ยน config.js ที่ใช้งานอยู่
ลูกค้า: souksan_customers; ตั้งค่า: souksan_config/app; ผู้บันทึก: souksan_recorders (คงรายชื่อที่สร้างใน Souksan v1)
ไม่อ่านหรือเขียน customers, staff, config/app ของเว็บ L-N

1. สำรอง Rules และข้อมูลเดิมก่อน
2. Firebase > Firestore > Rules วางโค้ดใน FIRESTORE-RULES-GUIDE.txt เฉพาะส่วน rules_version เป็นต้นไป แล้ว Publish
3. GitHub repository Souksan-Property เดิม (ไม่ใช่ L-N) อัปโหลดทับ app.js และ index.html จาก ZIP เวอร์ชัน 2 เท่านั้น แล้ว Commit changes
4. เมื่อ GitHub Pages deploy สำเร็จ กด Ctrl+F5
5. ทดสอบข้อมูลสมมติ เพิ่มชื่อผู้บันทึก เพิ่มโครงการ เพิ่มลูกค้า แก้ไขสถานะจอง/ขาย ตรวจยอดรายงาน และตรวจเว็บ L-N

ลูกค้าและการตั้งค่าที่เคยบันทึกผ่าน v1 ยังอยู่ในตารางเดิม ไม่มีการคัดลอกหรือลบอัตโนมัติ
ชื่อผู้บันทึกที่เพิ่มผ่าน Souksan v1 ยังคงอยู่
Anonymous ไม่จำกัดเฉพาะพนักงาน แม้ไม่ทราบลิงก์ก็อาจเข้าถึงข้อมูลใหม่ได้ ควรใช้การยืนยันตัวตนหรืออนุมัติอุปกรณ์ก่อนใช้งานข้อมูลจริง
กฎเดิมของ L-N ยังอนุญาตผู้มีอีเมลที่ไม่มีรายชื่อ staff ตามเงื่อนไขเดิม ควรตรวจสอบเพิ่มเติม
ตรวจสอบ syntax และเส้นทาง Firestore ในไฟล์แล้ว ยังไม่ได้ทดสอบ Firebase จริง

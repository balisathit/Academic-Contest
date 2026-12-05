# หน้าเว็บระบบแข่งขันสัปดาห์วิทยาศาสตร์ 2569 (แยกจาก Apps Script)

หน้าเว็บชุดนี้เรียกข้อมูลจาก Apps Script ผ่าน `config.js` (API_URL) ไม่มีแถบ "สร้างโดยผู้ใช้ Google Apps Script"

## ขึ้น GitHub Pages
1. สร้าง repository ใหม่ (Public) เช่น `scienceweek`
2. Add file › Upload files › ลากไฟล์ทั้งหมดในโฟลเดอร์นี้ (รวม `.nojekyll`) › Commit
3. Settings › Pages › Branch: `main` / root › Save → รอ 1–2 นาที ได้ลิงก์ `https://ชื่อบัญชี.github.io/scienceweek/`
4. ไปที่ชีท ตั้งค่า › แถว "ที่อยู่หน้าเว็บ" ใส่ลิงก์ข้อ 3 แล้วกด ล้างแคช
   - ลิงก์กรรมการ / รหัสห้อง / เข้าแทนห้อง ที่สร้างใหม่จะชี้ไปหน้าเว็บนี้
   - ลิงก์ Apps Script เดิมจะพาไปหน้าใหม่ให้อัตโนมัติ (ถ้าต้องการเปิดแบบเดิมเติม `?gas=1`)

## หน้า
index.html สมัคร · judge.html กรรมการ · admin.html ศูนย์ควบคุม · announce.html คิวประกาศ · board.html จอ · links.html รวมลิงก์
ลิงก์แบบเดิม `?page=judge&t=...` ใช้ได้ (index.html พาไปหน้าที่ถูกต้องเอง)

## ถ้าทำ "เวอร์ชันใหม่" ใน Apps Script
ลิงก์ /exec ไม่เปลี่ยน ไม่ต้องแก้ config.js — แก้เฉพาะเมื่อสร้างการทำให้ใช้งานได้ "ใหม่" (ลิงก์ใหม่)

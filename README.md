# แบบทดสอบหลังเรียน - Fillable HTML

โฟลเดอร์นี้เป็นเว็บ static สำหรับอัปขึ้น Netlify, GitHub Pages หรือเปิดไฟล์ `index.html` ในเครื่องได้โดยตรง

## ไฟล์สำคัญ

- `index.html` หน้าเว็บหลัก
- `style.css` รูปแบบหน้าจอ
- `script.js` ระบบกรอกคำตอบ บันทึก ตรวจทาน และ export
- `assets/` ภาพต้นฉบับแต่ละหน้า
- `source.docx` ไฟล์ Word ต้นฉบับที่ใช้ดึงภาพ

## วิธีอัปขึ้น Netlify

1. เข้า [Netlify Drop](https://app.netlify.com/drop)
2. ลากทั้งโฟลเดอร์ `fillable-doc-web` ไปวาง
3. Netlify จะสร้างลิงก์เว็บให้ทันที

## วิธีอัปขึ้น GitHub Pages

1. สร้าง repository ใหม่
2. อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้
3. เปิด Settings > Pages
4. เลือก Deploy from branch และเลือก branch หลัก

คำตอบของผู้ใช้จะถูกบันทึกใน browser ของเครื่องนั้นด้วย `localStorage`

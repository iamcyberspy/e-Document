# 📋 คู่มือการติดตั้ง — ระบบ e-Document ลงนามดิจิทัล

## ไฟล์ที่ได้รับ
| ไฟล์ | หน้าที่ |
|------|---------|
| `Code.gs` | Backend (Google Apps Script) — รับข้อมูล, บันทึก Drive & Sheets |
| `Index.html` | Frontend UI — ฟอร์ม, Canvas, ลายเซ็น |

---

## ขั้นตอนที่ 1 — เตรียม Google Sheets

1. เปิด [Google Sheets](https://sheets.google.com) → สร้าง Spreadsheet ใหม่
2. ตั้งชื่อ Spreadsheet ตามต้องการ (เช่น `ระบบลงนามดิจิทัล`)
3. **ไม่ต้องสร้าง Sheet เพิ่ม** — ระบบจะสร้าง Sheet ชื่อ `SignedDocuments` อัตโนมัติ พร้อม Header

---

## ขั้นตอนที่ 2 — เตรียม Google Drive Folder (ทางเลือก)

> ถ้าต้องการเก็บไฟล์ในโฟลเดอร์เฉพาะ:

1. เปิด [Google Drive](https://drive.google.com) → สร้าง Folder ใหม่ (เช่น `เอกสารลงนาม`)
2. เปิด Folder นั้น → ดู **URL** ในเบราว์เซอร์  
   ตัวอย่าง: `https://drive.google.com/drive/folders/`**`1ABC...xyz`**
3. คัดลอก ID ส่วนท้าย (ตัวอักษรหลัง `/folders/`) ไว้ใช้ในขั้นถัดไป

---

## ขั้นตอนที่ 3 — เพิ่มโค้ดใน Apps Script

1. จาก Google Sheets ที่สร้างไว้ → คลิกเมนู **ส่วนขยาย (Extensions)** → **Apps Script**
2. Apps Script Editor จะเปิดขึ้นมา
3. **ไฟล์ Code.gs:**
   - คลิกไฟล์ `Code.gs` ที่มีอยู่แล้ว (หรือสร้างใหม่)
   - ลบโค้ดเดิมออกทั้งหมด
   - วางโค้ดจากไฟล์ `Code.gs` ที่ได้รับ
   - แก้ไขค่า `DRIVE_FOLDER_ID` (บรรทัดที่ 14):
     ```javascript
     // ถ้าต้องการเก็บในโฟลเดอร์:
     const DRIVE_FOLDER_ID = "1ABC...xyz";   // ← ใส่ Folder ID ตรงนี้
     
     // ถ้าต้องการเก็บใน Root Drive:
     const DRIVE_FOLDER_ID = "";   // ← ปล่อยว่าง
     ```

4. **ไฟล์ Index.html:**
   - คลิก **"+"** (เพิ่มไฟล์) → เลือก **HTML**
   - ตั้งชื่อว่า `Index` (ไม่ต้องใส่ .html — Apps Script เพิ่มให้อัตโนมัติ)
   - วางโค้ดจากไฟล์ `Index.html` ที่ได้รับ

5. กด **Ctrl+S** หรือคลิกไอคอน 💾 เพื่อบันทึก

---

## ขั้นตอนที่ 4 — Deploy เป็น Web App

1. คลิกปุ่ม **"Deploy"** (มุมขวาบน) → **"New deployment"**
2. คลิกไอคอน ⚙️ ข้าง Select type → เลือก **"Web app"**
3. ตั้งค่าดังนี้:

   | การตั้งค่า | ค่าที่ใช้ |
   |-----------|----------|
   | Description | `v1.0` (หรืออะไรก็ได้) |
   | Execute as | **Me** (ตัวเอง) |
   | Who has access | **Anyone** (ทุกคน) หรือ **Anyone within your organization** |

4. คลิก **"Deploy"**
5. ระบบจะขอ **Permission** → คลิก **"Authorize access"** → เลือก Google Account → คลิก **"Allow"**
6. คัดลอก **Web app URL** ที่ได้ → นำไปแชร์ผู้ใช้งานได้เลย ✅

---

## ขั้นตอนที่ 5 — ทดสอบการใช้งาน

1. เปิด Web app URL ที่ได้จาก Deploy
2. กรอก **ชื่อเอกสาร** และ **ชื่อผู้ลงนาม**
3. อัปโหลดไฟล์ PDF หรือรูปภาพ
4. วาดลายเซ็นบนเอกสาร
5. กด **"บันทึกเอกสารลงนาม"**
6. ตรวจสอบผลลัพธ์ใน Google Sheets Sheet ชื่อ `SignedDocuments`

---

## โครงสร้างข้อมูลใน Google Sheets

| คอลัมน์ A | คอลัมน์ B | คอลัมน์ C | คอลัมน์ D |
|-----------|-----------|-----------|-----------|
| วันที่และเวลา | ชื่อเอกสาร / เรื่อง | ชื่อผู้ลงนาม | ลิงก์ไฟล์ลงนาม |
| 30/03/2026 10:35:00 | หนังสือขออนุมัติ | นายสมชาย ใจดี | https://drive.google.com/... |

---

## การอัปเดตโค้ด

เมื่อต้องการแก้ไขโค้ดในภายหลัง:
1. แก้ไขโค้ดใน Apps Script Editor
2. คลิก **Deploy** → **Manage deployments**
3. คลิก ✏️ Edit → เปลี่ยน Version เป็น **"New version"** → **Deploy**

---

## หมายเหตุสำคัญ

- ไฟล์ที่บันทึกใน Drive จะเป็น **รูปภาพ .png** เสมอ (รวมกรณีที่อัปโหลด PDF)
- PDF.js อ่านเฉพาะ **หน้าแรก** ของ PDF เท่านั้น
- ขนาดไฟล์แนะนำ: ไม่เกิน **10 MB** ต่อครั้ง เพื่อประสิทธิภาพที่ดี
- ควรตั้งค่า **Who has access = Anyone within your organization** สำหรับใช้งานภายในองค์กร

---

*สร้างด้วย Google Apps Script + PDF.js + SweetAlert2 + Tailwind CSS*

<div align="center">

# 🛠️ ระบบบันทึกและคิดค่าแรงคนงาน (Wage Management System)

**เว็บแอปจัดการค่าแรงคนงานรายวัน กระดานสั่งงาน วิเคราะห์ต้นทุน และศูนย์พิมพ์เอกสารไซต์งาน**  
*Supabase Cloud Edition • Google Drive Auto-Backup • Offline PC Support*

[![Version](https://img.shields.io/badge/version-v3.11-2563EB?style=for-the-badge)](https://github.com/Artimis2nd/Web-Work-v3/commits/main)
[![Live App](https://img.shields.io/badge/Live_App-GitHub_Pages-10B981?style=for-the-badge&logo=github)](https://artimis2nd.github.io/Web-Work-v3/)
[![Database](https://img.shields.io/badge/Backend-Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
[![Backup](https://img.shields.io/badge/Backup-Google_Drive-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)](docs/GOOGLE_DRIVE_BACKUP_SETUP.md)
[![Stack](https://img.shields.io/badge/Stack-HTML5_%7C_Tailwind_%7C_Vanilla_JS-F59E0B?style=for-the-badge)](#tech-stack)

[🚀 เปิดใช้งานหน้าเว็บจริง](https://artimis2nd.github.io/Web-Work-v3/) • [📖 คู่มือการใช้งาน](docs/USER_MANUAL.md) • [⚙️ ตั้งค่า Supabase](supabase/SETUP_GUIDE.md) • [☁️ ตั้งค่า Google Drive Backup](docs/GOOGLE_DRIVE_BACKUP_SETUP.md)

</div>

---

## 📌 ภาพรวมโปรเจกต์ (Overview)

**Web-Work v3** เป็นเว็บแอปพลิเคชันแบบ Static (ไม่ต้องตั้งเซิร์ฟเวอร์ Backend) ที่ออกแบบมาสำหรับงานไซต์ก่อสร้างและงานโรงหล่อ พัฒนาต่อยอดจากระบบ Google Sheets เดิมมาสู่ **Supabase (PostgreSQL + Cloud Storage)** เพื่อให้บันทึกใบงานจากมือถือหน้างานและสรุปยอดพิมพ์เอกสารที่ออฟฟิศได้พร้อมกันแบบเรียลไทม์ พร้อมระบบสำรองข้อมูลแพ็กเกจ `.zip` ลง **PC + Google Drive** อัตโนมัติ และระบบล้างบันทึกตามช่วงวันที่เพื่อคืนพื้นที่คลาวด์

---

## ✨ ฟีเจอร์หลัก (Key Features)

### 1. 📋 บันทึกใบงานรายวันและคำนวณค่าแรงอัตโนมัติ
* บันทึกชั่วโมงทำงานปกติ (หาร 8 ชม.), ค่าล่วงเวลา OT (×2), และงานเหมาจ่าย
* คำนวณยอดคิดลูกค้า (+20%) อัตโนมัติ พร้อมกฎยกเว้นรายบุคคลและงานเหมา
* แนบและบีบอัดรูปถ่ายหน้างานด้วย Canvas อัตโนมัติก่อนอัปโหลดขึ้น **Supabase Storage**

### 2. 📌 กระดานสั่งงาน ติดตามความคืบหน้า และวิเคราะห์ต้นทุน (Job Orders & Costing)
* สั่งงานพร้อม **รายการงานย่อย (Sub-items)**, ไทม์ไลน์ปัญหา/วิธีแก้ไข, และ KPI สรุป 5 สถานะ
* **รองรับรูปจาก iPhone/iOS (`.heic` / `.heif`)** — แปลงเป็น `.jpg` อัตโนมัติทันทีในเบราว์เซอร์ด้วย `heic2any` เพื่อให้เปิดดูได้ทุกอุปกรณ์
* คำนวณต้นทุนค่าแรงจริง, ยอดคิดลูกค้า, วันทำงานจริง และจำนวนแรงงาน (Man-Days) ต่อชิ้นงาน พร้อมระบบ **Accumulated Snapshot** คงยอดสะสมข้ามงวด
* หน้า **คลังงานงวดเก่า (`tasks-archive.html`)** สำหรับย้อนดูงานที่ปิดครบ 100% จากงวดก่อนๆ

### 3. 🖨️ ศูนย์พิมพ์เอกสารและรายงานครบชุด (Print Center & Reports)
* **Print Center (`print-center.html`)**: รวมการพิมพ์ภาพรวมงาน, รายงานสถานะและค่าแรง, รายงานค่าแรงรายวัน และรายงานภาพถ่ายหน้างานขนาด A4
* **ภาพรวมรอบวันทำงาน (`overview.html`)**: ปฏิทิน 2 เดือนแบบปีไทย + คำนวณวันทำงานต่อเนื่องแยกตามไซต์งาน
* **รายงานสรุปครบมุมมอง**: รายบุคคล (`report.html`), รายวัน/ไซต์ (`pivot-report.html`), ต้นทุนตามชิ้นงาน (`task-cost-report.html`), และสรุปความคืบหน้า (`task-progress-summary.html`)

### 4. 💾 ระบบสำรองข้อมูล 3 ทาง & ล้างบันทึกอัจฉริยะ (Smart Backup & Cleanup)
* **ส่งออกแพ็กเกจ `.zip` พร้อมใช้**: รวม `images/` (รูปหน้างานจริงตั้งชื่อตามวันที่/งาน), `daily_logs.csv`, `tasks_summary.csv` (เปิดใน Excel ได้ทันที) และ `backup_data.json`
* **จำโฟลเดอร์เก็บไฟล์บน PC ถาวร**: ใช้ **File System Access API** ให้เบราว์เซอร์เซฟ `.zip` ลงโฟลเดอร์เป้าหมายบนเครื่องโดยตรง ไม่ต้องคลิกเลือกโฟลเดอร์ซ้ำทุกครั้ง
* **อัปโหลดขึ้น Google Drive อัตโนมัติ**: เชื่อมต่อผ่าน Google Apps Script Web App ส่ง `.zip` เข้าโฟลเดอร์ Google Drive พร้อมเก็บลิงก์เปิดดูย้อนหลัง
* **ล้างบันทึกตามช่วงวันที่ + คืนพื้นที่ Supabase Storage**: เติมช่วงวันที่เพิ่ง Backup ให้อัตโนมัติ, แจ้งเตือนหากมีวันที่ยังไม่ได้ Backup ปนอยู่, **ปกป้องใบงานวันใหม่ที่ลูกน้องคีย์เกินงวดไว้ไม่ให้หาย**, และลบเฉพาะรูปงวดเก่าออกจาก Supabase Storage เพื่อคืนพื้นที่คลาวด์

### 5. 🖥️ ทำงานได้ทั้งโหมดออนไลน์และออฟไลน์ (Dual-Mode)
* **Cloud Mode (Supabase)**: ใช้งานร่วมกันระหว่างมือถือหน้างานและคอมพิวเตอร์ออฟฟิศ
* **Offline PC Mode**: เปิดใช้งานหรือเปิดดูไฟล์ Backup ย้อนหลังบนเครื่อง PC ได้ทันทีผ่าน `start_offline_pc.bat` (`offline_manager.py`)

---

## 🏗️ สถาปัตยกรรมและเส้นทางข้อมูล (Architecture)

```mermaid
flowchart LR
    User["📱 มือถือหน้างาน / 💻 คอมออฟฟิศ"] --> Web["🌐 Web-Work v3 (GitHub Pages)"]

    Web <-->|"REST API (ข้อมูล 5 ตาราง)"| SB_DB[("🗄️ Supabase PostgreSQL")]
    Web <-->|"Upload / Read รูปหน้างาน"| SB_ST[("🖼️ Supabase Storage (wage-images)")]

    Web -->|"Backup .zip (File System Access API)"| PC["📁 โฟลเดอร์ PC (จำตำแหน่งถาวร)"]
    Web -->|"Auto-Upload .zip (Apps Script)"| GDrive["☁️ Google Drive (Web-Work-v3-Backups)"]

    Web -.->|"ล้างบันทึกตามช่วงวัน (คืนพื้นที่)"| SB_ST
```

---

## 📁 โครงสร้างโปรเจกต์ (Project Structure)

```text
Web-Work-v3/
├── index.html                      # แดชบอร์ดหลัก, Backup (.zip + Google Drive), ล้างบันทึกอัจฉริยะ
├── daily-log.html                  # บันทึก/แก้ไขใบงานประจำวัน + คำนวณค่าแรง/OT + รูปถ่าย
├── tasks.html                      # กระดานสั่งงาน (Job Orders), งานย่อย, ไทม์ไลน์, แปลง HEIC→JPG
├── tasks-archive.html              # คลังงานที่ปิดเสร็จแล้วจากงวดก่อนๆ
├── workers.html                    # จัดการรายชื่อคนงานและอัตราค่าแรง (ล็อก PIN)
├── overview.html                   # ภาพรวมงานและปฏิทินรอบวันทำงานต่อเนื่อง
├── overview-print.html             # พิมพ์รายงานภาพรวมงาน
├── report.html                     # รายงานสรุปค่าแรงรายบุคคล
├── pivot-report.html               # รายงานสรุปยอดรวมรายวัน / แยกไซต์งาน
├── task-cost-report.html           # รายงานต้นทุนค่าแรงและจำนวนแรงงานตามชิ้นงาน
├── task-progress-summary.html      # รายงานสรุปความคืบหน้างาน
├── print-center.html               # ศูนย์รวมพิมพ์เอกสาร A4 และภาพถ่ายหน้างาน
├── summary-print.html              # พิมพ์ใบสรุปค่าแรง 3 คอลัมน์พร้อมรูปถ่าย
├── offline_manager.py              # เซิร์ฟเวอร์จำลองสำหรับโหมดออฟไลน์บน PC
├── start_offline_pc.bat            # สคริปต์เปิดใช้งานโหมดออฟไลน์บน Windows
├── assets/
│   ├── css/style.css               # ธีม "Blueprint & Ledger"
│   ├── icons/favicon.svg           # ไอคอนเว็บแอป
│   └── js/
│       ├── config.js               # ค่าเวอร์ชัน (APP_VERSION), Supabase, Google Drive และกฎค่าแรง
│       ├── api.js                  # เอนจิน Supabase REST/Storage, Google Drive Upload, Local Fallback
│       ├── utils.js                # Sidebar, Modal ตั้งค่าคลาวด์, บีบอัดรูป, ฟอร์แมตวันที่/ตัวเลข
│       ├── overview-logic.js       # อัลกอริทึมคำนวณช่วงวันทำงานต่อเนื่อง
│       └── pages/                  # สคริปต์ควบคุมการทำงานแยกตามหน้า (13 ไฟล์)
├── supabase/
│   ├── schema.sql                  # สคริปต์สร้างตารางทั้ง 5 ตาราง + RLS + Bucket wage-images
│   └── SETUP_GUIDE.md              # คู่มือสมัครและตั้งค่า Supabase
├── docs/
│   ├── USER_MANUAL.md              # คู่มือการใช้งานระบบสำหรับผู้ปฏิบัติงาน
│   └── GOOGLE_DRIVE_BACKUP_SETUP.md # คู่มือตั้งค่า Google Apps Script สำหรับ Auto-Backup ลง Drive
└── test/                           # ชุดทดสอบอัตโนมัติ (Node.js)
```

---

## 🚀 การเริ่มต้นใช้งานและตั้งค่า (Quick Start)

### 1. ใช้งานออนไลน์ทันที
เปิดลิงก์ **https://artimis2nd.github.io/Web-Work-v3/** ผ่าน Chrome, Edge หรือ Safari (มือถือ)

### 2. ตั้งค่าฐานข้อมูลคลาวด์ (Supabase)
1. นำสคริปต์ใน [`supabase/schema.sql`](supabase/schema.sql) ไปรันใน **SQL Editor** บน Supabase (ดูขั้นตอนละเอียดใน [`supabase/SETUP_GUIDE.md`](supabase/SETUP_GUIDE.md))
2. กดปุ่ม **⚙️ ตั้งค่าคลาวด์** ที่แถบเมนูซ้ายของหน้าเว็บ เพื่อกรอก `Project URL` และ `Anon Key`

### 3. ตั้งค่าอัปโหลด Backup ขึ้น Google Drive อัตโนมัติ
1. ทำตามขั้นตอนใน [`docs/GOOGLE_DRIVE_BACKUP_SETUP.md`](docs/GOOGLE_DRIVE_BACKUP_SETUP.md) เพื่อ Deploy Google Apps Script (ใช้เวลา ~3 นาที)
2. นำ **Web App URL** มาวางในหน้าต่าง **⚙️ ตั้งค่าคลาวด์** → ช่อง `Google Drive Backup URL`

### 4. รันแบบออฟไลน์บน PC (Windows)
ดับเบิลคลิกไฟล์ `start_offline_pc.bat` เพื่อเปิดใช้งานผ่าน Local Server (ต้องมี Python 3 ติดตั้งอยู่ในเครื่อง)

---

## 🔒 ความปลอดภัยและสิทธิ์การเข้าถึง

* **รหัส PIN ป้องกันการแก้ไขสำคัญ:** การจัดการรายชื่อคนงาน, โหลด Backup และล้างบันทึก ถูกล็อกด้วยรหัส PIN (ค่าเริ่มต้น: `1225`)
* **การยืนยัน 2 ชั้นตอนล้างบันทึก:** ต้องผ่านทั้ง PIN และพิมพ์คำยืนยัน `ลบ` พร้อมตรวจสอบสถานะ Backup ของทุกวันในช่วงที่เลือกก่อนดำเนินการ
* **ไม่เก็บข้อมูลลูกค้าบน GitHub:** รีโปนี้เก็บเฉพาะซอร์สโค้ดหน้าเว็บ ข้อมูลค่าแรงและรูปถ่ายทั้งหมดเก็บแยกอยู่ใน Supabase และ Google Drive ของผู้ใช้เท่านั้น

---

## 🧪 การรันชุดทดสอบ (Testing)

ต้องมี **Node.js** ติดตั้งอยู่ในเครื่อง จากนั้นรันคำสั่งทดสอบจากโฟลเดอร์หลักของโปรเจกต์:

```powershell
node test/test-utils-nav.js
node test/test-tasks-page.js
node test/test-daily-log-link.js
node test/test-overview-calendar.js
node test/test-schema.js
node test/test-task-cost-report.js
node test/test-task-progress-summary.js
```

---

## 🧰 เทคโนโลยีที่ใช้ (Tech Stack)

| หมวดหมู่ | เทคโนโลยี |
| :--- | :--- |
| **Frontend** | HTML5, Tailwind CSS (CDN), Vanilla JavaScript (ES6+) |
| **Libraries** | `JSZip` (สร้าง/แตก `.zip`), `Litepicker` (ปฏิทินเลือกช่วงวัน), `heic2any` (แปลง `.heic` → `.jpg`) |
| **Cloud Backend** | Supabase (PostgreSQL + REST API + Storage Bucket) |
| **Cloud Archive** | Google Apps Script Web App → Google Drive |
| **Hosting** | GitHub Pages |
| **Offline Mode** | Python 3 HTTP Server (`offline_manager.py`) + Browser IndexedDB / File System Access API |

---

## 📝 ประวัติการอัปเดต (Changelog)

* **`v3.11`** — เพิ่มระบบจำโฟลเดอร์เก็บไฟล์ Backup บน PC ถาวรด้วย File System Access API + IndexedDB
* **`v3.10`** — แก้ไขการคำนวณยอดค่าแรงรวมในหน้าต่างตัวอย่าง Backup (`totalNormal + totalFixed`)
* **`v3.9`** — เพิ่มระบบอัปโหลด `.zip` ขึ้น Google Drive อัตโนมัติ, อัปเกรดปุ่ม **ล้างบันทึก** ให้เลือกช่วงวันที่ + เช็กสถานะ Backup + คืนพื้นที่ Supabase Storage, และแสดงเลขเวอร์ชันแบบไดนามิกที่หัวเมนู
* **`v3.8`** — เพิ่มระบบแปลงไฟล์ `.heic` / `.heif` เป็น `.jpg` อัตโนมัติบนหน้าสั่งงาน และรองรับการอัปโหลด `Blob`/`File` ขึ้น Supabase Storage
* **`v3.7`** — จัดเรียงเมนูแถบข้าง, เพิ่มหน้า `tasks-archive.html`, เพิ่มการ์ด KPI ครบ 5 สถานะ, และระบบ Archive งานที่เสร็จเมื่อปิดงวด
* **`v3.5`** — เพิ่มหน้า **Print Center** สำหรับพิมพ์เอกสาร A4 และภาพถ่ายหน้างาน
* **`v3.0`** — ย้ายฐานข้อมูลจาก Google Sheets มาเป็น Supabase Cloud Edition + ระบบสั่งงานและวิเคราะห์ต้นทุนตามชิ้นงาน

# คู่มือตั้งค่าอัปโหลด Backup (.zip) ขึ้น Google Drive อัตโนมัติ

คู่มือนี้ใช้ **Google Apps Script (ฟรี 100%)** เพื่อรับไฟล์ `.zip` จากหน้าเว็บ `Web-Work-v3` และบันทึกเข้าโฟลเดอร์ Google Drive ของคุณโดยตรง ไม่ต้องล็อกอิน Google ซ้ำทุกครั้ง

---

## ขั้นที่ 1: สร้างโฟลเดอร์เก็บไฟล์บน Google Drive (แนะนำ)
1. เปิด https://drive.google.com
2. สร้างโฟลเดอร์ใหม่ เช่น `Web-Work-v3-Backups`
3. เปิดเข้าไปในโฟลเดอร์นั้น แล้วดู **Folder ID** จากแถบ URL ด้านบน:
   `https://drive.google.com/drive/folders/1aBcDeFgHiJkLmNoPqRsTuVwXyZ`
   *(ข้อความหลัง `/folders/` คือ **Folder ID** — หรือปล่อยว่างไว้เพื่อให้สคริปต์สร้างโฟลเดอร์ `Web-Work-v3-Backups` ให้อัตโนมัติ)*

---

## ขั้นที่ 2: วางโค้ดลงใน Google Apps Script
1. เปิด https://script.google.com → กดปุ่ม **โครงการใหม่ (New project)**
2. ตั้งชื่อโครงการว่า `Web-Work-v3 Drive Backup`
3. ลบโค้ดเดิมใน `Code.gs` ออกทั้งหมด แล้ววางโค้ดด้านล่างนี้ลงไป:

```javascript
/**
 * Web-Work-v3 — Google Drive Auto-Backup Receiver (Google Apps Script)
 */
const FOLDER_ID = ''; // วาง Folder ID ของ Google Drive (ถ้าเว้นว่างจะสร้างโฟลเดอร์ชื่อ Web-Work-v3-Backups ให้อัตโนมัติ)
const DEFAULT_FOLDER_NAME = 'Web-Work-v3-Backups';
const SECRET_TOKEN = '1225'; // รหัสลับป้องกันคนนอกอัปโหลด (ตั้งให้ตรงกับในหน้าเว็บ)

function getTargetFolder_() {
  if (FOLDER_ID && FOLDER_ID.trim() !== '') {
    return DriveApp.getFolderById(FOLDER_ID.trim());
  }
  const it = DriveApp.getFoldersByName(DEFAULT_FOLDER_NAME);
  if (it.hasNext()) return it.next();
  return DriveApp.createFolder(DEFAULT_FOLDER_NAME);
}

function jsonResponse_(obj) {
  return ContentService
    .createTextOutput(JSON.stringify(obj))
    .setMimeType(ContentService.MimeType.JSON);
}

function doGet() {
  return jsonResponse_({ ok: true, service: 'Web-Work-v3 Google Drive Backup Receiver' });
}

function doPost(e) {
  try {
    const raw = (e && e.postData && e.postData.contents) ? e.postData.contents : '{}';
    const payload = JSON.parse(raw);

    if (SECRET_TOKEN && String(payload.token || '') !== String(SECRET_TOKEN)) {
      return jsonResponse_({ ok: false, error: 'รหัสลับ (Secret Token) ไม่ถูกต้อง' });
    }

    const fileName = String(payload.fileName || ('Backup_' + new Date().toISOString().slice(0, 10) + '.zip'));
    const mimeType = String(payload.mimeType || 'application/zip');
    const base64Data = String(payload.base64Data || '');
    if (!base64Data) {
      return jsonResponse_({ ok: false, error: 'ไม่พบข้อมูลไฟล์ (base64Data)' });
    }

    const bytes = Utilities.base64Decode(base64Data);
    const blob = Utilities.newBlob(bytes, mimeType, fileName);
    const folder = getTargetFolder_();
    const file = folder.createFile(blob);

    return jsonResponse_({
      ok: true,
      fileId: file.getId(),
      fileName: file.getName(),
      fileUrl: file.getUrl(),
      folderName: folder.getName(),
      size: bytes.length
    });
  } catch (err) {
    return jsonResponse_({ ok: false, error: String(err && err.message ? err.message : err) });
  }
}
```

4. กดไอคอน **บันทึก (Ctrl + S)**

---

## ขั้นที่ 3: เผยแพร่เป็นเว็บแอป (Deploy)
1. กดปุ่มสีน้ำเงิน **ทำให้ใช้งานได้ (Deploy)** มุมขวาบน → เลือก **การทำให้ใช้งานได้รายการใหม่ (New deployment)**
2. กดรูปฟันเฟืองข้าง "เลือกประเภท" → เลือก **เว็บแอป (Web app)**
3. ตั้งค่า 2 ช่องนี้ให้ตรง:
   * **ดำเนินการในฐานะ (Execute as):** `ฉัน (Me)`
   * **ผู้ที่มีสิทธิ์เข้าถึง (Who has access):** `ทุกคน (Anyone)` *(ปลอดภัยเพราะมี `SECRET_TOKEN` ตรวจสอบทุกครั้ง)*
4. กด **ทำให้ใช้งานได้ (Deploy)** → กด **ให้สิทธิ์เข้าถึง (Authorize access)** → เลือกบัญชี Google ของคุณ → หากขึ้นหน้าเตือนให้กด **ขั้นสูง (Advanced)** → **ไปที่ Web-Work-v3 Drive Backup (ไม่ปลอดภัย)** → **อนุญาต (Allow)**
5. คัดลอก **URL ของเว็บแอป (Web app URL)** ที่ขึ้นต้นด้วย `https://script.google.com/macros/s/.../exec`

---

## ขั้นที่ 4: นำ URL มาวางในหน้าเว็บ `Web-Work-v3`
1. เปิดหน้าเว็บ `Web-Work-v3` → กดปุ่ม **⚙️ ตั้งค่าคลาวด์** ที่แถบเมนูด้านซ้าย
2. วางลิงก์ลงในช่อง **Google Drive Backup URL (Apps Script)** และกรอกรหัสลับ (`1225`) ให้ตรงกัน
3. กด **บันทึก** — จากนี้ทุกครั้งที่กด **💾 Backup ไฟล์** เว็บจะอัปโหลด `.zip` เข้าโฟลเดอร์ Google Drive ของคุณโดยอัตโนมัติครับ

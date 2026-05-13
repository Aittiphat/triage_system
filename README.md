# ระบบคัดกรองผู้ป่วย (Hospital Patient Triage System)
**Version 1.0** | PHP + MySQL + XAMPP

---

## 📁 โครงสร้างไฟล์

```
triage_system/
├── index.html              ← หน้าคัดกรองสำหรับผู้ป่วย (Mobile-friendly)
├── .htaccess               ← URL routing
├── admin/
│   └── index.html          ← Admin Dashboard
├── api/
│   └── index.php           ← REST API (JSON)
├── config/
│   └── database.php        ← Database config
└── database/
    └── triage_db.sql       ← SQL schema + ข้อมูลเริ่มต้น
```

---

## ⚡ การติดตั้ง

### ขั้นที่ 1: วาง folder ใน XAMPP
```
คัดลอกโฟลเดอร์ทั้งหมดไปที่:
C:\xampp\htdocs\triage_system\
```

### ขั้นที่ 2: สร้าง Database
1. เปิด **phpMyAdmin** → `http://localhost/phpmyadmin`
2. คลิก **Import** → เลือกไฟล์ `database/triage_db.sql`
3. คลิก **Go**

### ขั้นที่ 3: ตั้งค่า Database (ถ้าจำเป็น)
แก้ไขไฟล์ `config/database.php`:
```php
define('DB_HOST', 'localhost');
define('DB_USER', 'root');
define('DB_PASS', '');        // ใส่ password ถ้ามี
define('DB_NAME', 'triage_db');
```

### ขั้นที่ 4: เปิดใช้งาน
- **หน้าผู้ป่วย:** `http://localhost/triage_system/`
- **Admin Panel:** `http://localhost/triage_system/admin/`

---

## 🔐 Login Admin
| Username | Password  | Role  |
|----------|-----------|-------|
| admin    | admin1234 | Admin |

> ⚠️ แนะนำให้เปลี่ยนรหัสผ่านหลังติดตั้ง

---

## 🏥 แผนกเริ่มต้น

| รหัส  | ชื่อ                    | ระดับ   |
|-------|------------------------|---------|
| ER    | ห้องฉุกเฉิน             | วิกฤต   |
| OPD   | ผู้ป่วยนอก              | ปกติ    |
| ORTHO | ออร์โธปิดิกส์           | เร่งด่วน |
| CARD  | อายุรกรรมหัวใจ          | วิกฤต   |
| NEURO | อายุรกรรมระบบประสาท    | วิกฤต   |
| DERM  | โรคผิวหนัง              | ปกติ    |

---

## 🩺 วิธีการคัดกรอง (Triage Engine)

ระบบจะจับคู่อาการจาก 3 วิธี:
1. **อาการที่ผู้ป่วยเลือก** (checkbox) — คะแนนสูงสุด
2. **คีย์เวิร์ดจากอาการที่พิมพ์** — จับคู่กับ keywords ในฐานข้อมูล
3. **ชื่ออาการตรง** — ชื่ออาการ (ไทย) ปรากฏในข้อความ

แผนกที่มีคะแนนสูงสุดจะถูกแนะนำ

---

## 📱 Features

### หน้าผู้ป่วย (Mobile)
- ✅ กรอกข้อมูลส่วนตัว
- ✅ เลือกอาการจาก checklist แยกตามแผนก
- ✅ ค้นหาอาการด้วยข้อความ
- ✅ วิเคราะห์และแนะนำแผนก
- ✅ แสดงแผนกทางเลือก
- ✅ รับเลขคิวอัตโนมัติ

### Admin Dashboard
- ✅ Dashboard สถิติวันนี้
- ✅ บอร์ดคิวแบบ real-time
- ✅ จัดการสถานะผู้ป่วย
- ✅ เพิ่ม/แก้ไข/ลบ แผนก
- ✅ เพิ่ม/แก้ไข/ลบ อาการ (ย้อนหลังได้)
- ✅ ตั้งค่าระบบ (ชื่อ รพ., prefix คิว)

---

## 🔧 API Endpoints

```
GET    /api/departments           — รายการแผนก
POST   /api/departments           — เพิ่มแผนก
PUT    /api/departments/{id}      — แก้ไขแผนก
DELETE /api/departments/{id}      — ลบแผนก

GET    /api/symptoms              — รายการอาการ
POST   /api/symptoms              — เพิ่มอาการ
PUT    /api/symptoms/{id}         — แก้ไขอาการ
DELETE /api/symptoms/{id}         — ลบอาการ

POST   /api/triage                — วิเคราะห์อาการ (ไม่ต้อง login)
POST   /api/patients              — ลงทะเบียนผู้ป่วย
GET    /api/patients              — รายชื่อผู้ป่วย
PUT    /api/patients/{id}         — อัปเดตสถานะ

GET    /api/queue                 — คิวรอ
GET    /api/dashboard             — สถิติ
GET/PUT /api/settings             — การตั้งค่า

POST   /api/auth/login            — เข้าสู่ระบบ
POST   /api/auth/logout           — ออกจากระบบ
```

---

## 🛠️ Requirements
- XAMPP (Apache + PHP 7.4+ + MySQL 5.7+)
- mod_rewrite enabled (เปิดใช้แล้วใน XAMPP)

---

## 📞 Support
หากมีปัญหาการติดตั้ง ตรวจสอบ:
1. Apache และ MySQL ใน XAMPP Control Panel ต้อง **Running**
2. ไฟล์ `.htaccess` ต้องอยู่ใน root ของ project
3. ตรวจสอบ PHP error log ที่ `C:\xampp\php\logs\php_error_log`

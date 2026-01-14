# Student Management System - Layered Architecture

## 📋 Project Information
- **Student Name:** ธนภัทร นุกูล
- **Student ID:** 67543210031-0
- **Course:** ENGSE207 Software Architecture( SEC2 )

## 🏗️ Architecture Style
Layered Architecture (3-tier) ซึ่งแบ่งแยกความรับผิดชอบของโค้ดออกเป็น 3 ชั้นหลัก เพื่อความง่ายในการรักษาความปลอดภัย การทดสอบ และการบำรุงรักษา

## 📂 Project Structure
```
midterm-individual-<รหัสนักศึกษา>/
├── src/
│   ├── presentation/              # Layer 1: Presentation
│   │   ├── routes/
│   │   │   └── studentRoutes.js   # กำหนด routes
│   │   ├── controllers/
│   │   │   └── studentController.js # Handle HTTP requests/responses
│   │   └── middlewares/
│   │       └── errorHandler.js     # Error handling middleware
│   │
│   ├── business/                  # Layer 2: Business Logic
│   │   ├── services/
│   │   │   └── studentService.js   # Business logic & rules
│   │   └── validators/
│   │       └── studentValidator.js # Validation logic
│   │
│   └── data/                      # Layer 3: Data Access
│       ├── repositories/
│       │   └── studentRepository.js # Database operations
│       └── database/
│           └── connection.js       # Database connection
│
├── server.js                      # Entry point
├── package.json
├── students.db                    # SQLite database
└── README.md                      # Documentation
```


### 1. Presentation Layer (API & UI)
ทำหน้าที่เป็นส่วนหน้าสุดที่คอยรับส่งข้อมูลกับผู้ใช้
* **`public/`**: บรรจุไฟล์ Static ทั้งหมดที่รันบน Browser (HTML, CSS, JS)
    * `api.js`: ทำหน้าที่เป็น API Client คอยรับส่งข้อมูลกับ Backend
    * `app.js`: จัดการ logic ของหน้าจอ UI และการแสดงผล
* **`src/presentation/`**: จัดการฝั่ง Server-side API
    * `routes/`: กำหนดเส้นทาง URL (Endpoints) ของระบบ
    * `controllers/`: รับ Request จาก Route และประสานงานกับชั้น Business
    * `middlewares/`: ดักจับและจัดการข้อผิดพลาด (ErrorHandler)

### 2. Business Logic Layer
เปรียบเสมือน "สมอง" ของระบบที่รวบรวมกฎทางธุรกิจไว้
* **`src/business/services/`**: จัดการขั้นตอนการทำงาน (Workflow) เช่น การเช็คว่าห้ามลบนักศึกษาที่มีสถานะ Active
* **`src/business/validators/`**: ตรวจสอบความถูกต้องของข้อมูล (Validation) เช่น รหัสนักศึกษาต้องมี 10 หลัก และเกรดต้องอยู่ระหว่าง 0-4

### 3. Data Access Layer
ทำหน้าที่จัดการข้อมูลในฐานข้อมูลโดยตรง
* **`src/data/database/`**: ตั้งค่าการเชื่อมต่อ (Connection) กับ SQLite
* **`src/data/repositories/`**: บรรจุคำสั่ง SQL ทั้งหมด (SELECT, INSERT, UPDATE, DELETE) เพื่อแยก SQL ออกจาก Business Logic

## 🎯 Refactoring Summary

### ปัญหาของ Monolithic (เดิม):
**1. High Coupling:** โค้ดส่วน UI, Logic และ Database ปนกันในไฟล์เดียว ทำให้เมื่อแก้ไขจุดหนึ่งอาจกระทบส่วนอื่นได้ง่าย

**2. Hard to Maintain:** เมื่อไฟล์มีขนาดใหญ่ขึ้น การค้นหาและแก้ไขโค้ดทำได้ยากและใช้เวลานาน

**3. Difficult to Test:** ไม่สามารถทดสอบเฉพาะส่วน Business Logic ได้โดยตรง เพราะผูกติดอยู่กับ HTTP Request

**4. Code Duplication:** มีการเขียนคำสั่งเชื่อมต่อฐานข้อมูลซ้ำซ้อนในหลายๆ จุด

**5. Security Risk:** โค้ดส่วนที่ติดต่อกับผู้ใช้สามารถเข้าถึงฐานข้อมูลได้โดยตรง ไม่มีการกรองข้อมูลก่อน

### วิธีแก้ไขด้วย Layered Architecture:
**1. Presentation Layer:** แยกการจัดการ Route และ Controller ออกมาเพื่อรับข้อมูลจากผู้ใช้และส่งต่อไปยังชั้นถัดไปเท่านั้น

**2. Business Logic Layer:** สร้าง Service และ Validator เพื่อตรวจสอบเงื่อนไข เช่น รหัสนักศึกษาต้องมี 10 หลัก หรือเกรดต้องอยู่ระหว่าง 0-4

**3. Data Access Layer:** ใช้ Repository Pattern เพื่อรวมคำสั่ง SQL ไว้ที่เดียว ทำให้ชั้นอื่นไม่ต้องเขียน SQL เอง

**4. Centralized Error Handling:** ใช้ Middleware ในการดักจับข้อผิดพลาดจากทุก Layer ทำให้ Response ที่ส่งกลับไปหาผู้ใช้มีรูปแบบเดียวกัน

### ประโยชน์ที่ได้รับ:
**1. Maintainability:** โค้ดอ่านง่ายและจัดการได้เป็นส่วนๆ หากต้องการเปลี่ยนฐานข้อมูลก็แก้ไขเพียงแค่ชั้น Data Layer เท่านั้น

**2. Reusability:** สามารถนำส่วน Business Logic (Service) ไปใช้ร่วมกับ Presentation อื่นๆ ได้ (เช่น CLI หรือ Mobile App)

**3. Scalability:** ง่ายต่อการเพิ่มฟีเจอร์ใหม่ๆ โดยไม่กระทบโครงสร้างหลักของระบบ

**4. Easier Debugging:** เมื่อเกิดข้อผิดพลาด สามารถระบุได้ทันทีว่าเกิดที่ชั้นไหน (เช่น Validation Error เกิดที่ Business Layer)

**5. Enhanced Security:** ข้อมูลถูกตรวจสอบผ่านหลายชั้นก่อนจะบันทึกลงฐานข้อมูลจริง

## 🚀 How to Run

```bash
# 1. Clone repository
git clone https://github.com/MrTanapat/midterm-individual-67543210031-0

# 2. Install dependencies
npm install

# 3. Run server
npm start

# 4. Test API
# Open browser: http://localhost:3000
```

![localhost](Doc-img/localhost.png)

## 📝 API Endpoints
| Method | Endpoint | Description | Validation / Constraints |
| :--- | :--- | :--- | :--- |
| **GET** | `/api/students` | ดึงข้อมูลนักศึกษาทั้งหมด | รองรับ Query: `?status=...&major=...` |
| **GET** | `/api/students/:id` | ดึงข้อมูลนักศึกษาตาม ID | คืนค่า 404 หากไม่พบข้อมูล |
| **POST** | `/api/students` | **เพิ่มนักศึกษาใหม่** | รหัสต้องเป็นตัวเลข 10 หลักเท่านั้น |
| **PUT** | `/api/students/:id` | แก้ไขข้อมูลพื้นฐาน | `student_code`, `first_name`, `last_name`, `email`, `major` |
| **PATCH** | `/api/students/:id/gpa` | อัปเดตเกรดเฉลี่ย | ค่าต้องอยู่ระหว่าง **0.00 - 4.00** เท่านั้น |
| **PATCH** | `/api/students/:id/status` | อัปเดตสถานะนักศึกษา | `active`, `graduated`, `suspended`, `withdrawn` |
| **DELETE**| `/api/students/:id` | **ลบข้อมูลนักศึกษา** | **ห้ามลบ** นักศึกษาที่มีสถานะเป็น `active` |

#### 1. GET /api/students
![get-api](Doc-img/image-1.png)

#### 2. GET /api/students/:id
![get-byID](Doc-img/getById.png)

#### 3. POST /api/students
![Post](Doc-img/post.png)

#### 4. PUT /api/students/:id
![Put](Doc-img/put.png)

#### 5. PATCH /api/students/:id/status
![PATCH](Doc-img/put.png)
![PATCH2](Doc-img/patch2.png)

#### 6. DELETE /api/students/:id
![Delete](Doc-img/delete.png)

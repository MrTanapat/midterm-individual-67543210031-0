# Student Management System - Architecture Design

เอกสารฉบับนี้อธิบายถึงสถาปัตยกรรมของระบบจัดการนักศึกษา ซึ่งออกแบบโดยใช้หลักการ **Layered Architecture (3-Tier)** เพื่อแยกส่วนการทำงานให้ชัดเจน ง่ายต่อการบำรุงรักษาและขยายระบบในอนาคต

---

## C1 Context Diagram
แสดงภาพรวมการปฏิสัมพันธ์ระหว่างผู้ใช้กับระบบและฐานข้อมูล
```text
┌─────────────────────────────────────────────────────┐
│                                                     │
│                    System User                      │
│            (อาจารย์, เจ้าหน้าที่ทะเบียน)                      │
│                                                     │
└────────────┬────────────────────────────────────────┘
             │
             │ HTTP/JSON
             │ (CRUD Operations)
             │
             ▼
┌─────────────────────────────────────────────────────┐
│                                                     │
│             Student Management System               │
│                                                     │
│  • จัดการข้อมูลนักศึกษา (CRUD)                              │
│  • คำนวณสถิติและเกรดเฉลี่ยรวม (Avg GPA)                     │
│  • กรองนักศึกษาตาม Major/Status                         │
│  • ตรวจสอบกฎการลบนักศึกษา (Active Status Rule)           │
│                                                     │
└────────────┬────────────────────────────────────────┘
             │
             │ SQL Queries
             │
             ▼
┌─────────────────────────────────────────────────────┐
│                                                     │
│                SQLite Database                      │
│                 (students.db)                       │
│                                                     │
└─────────────────────────────────────────────────────┘
```

## C2 Container Diagram (Layered Architecture)
แสดงโครงสร้างภายในระบบที่แบ่งออกเป็น 3 เลเยอร์หลัก
```text
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT (Browser)                         │
│                      Web UI / HTTP Client                       │
└────────────┬────────────────────────────────────────────────────┘
             │
             │ HTTP/JSON (GET, POST, PUT, PATCH, DELETE)
             │
             ▼
╔════════════════════════════════════════════════════════════════╗
║                   STUDENT MANAGEMENT SYSTEM                    ║
║                    (Express.js Application)                    ║
╠════════════════════════════════════════════════════════════════╣
║                                                                ║
║  ┌───────────────────────────────────────────────────────────┐ ║
║  │            📋 PRESENTATION LAYER                          │ ║
║  │                                                           │ ║
║  │  • Routes       (studentRoutes.js)                        │ ║
║  │  • Controllers  (studentController.js)                    │ ║
║  │  • Middlewares  (errorHandler.js)                         │ ║
║  │                                                           │ ║
║  └──────────────────────┬────────────────────────────────────┘ ║
║                         │                                      ║
║                         ▼                                      ║
║  ┌───────────────────────────────────────────────────────────┐ ║
║  │            🧠 BUSINESS LOGIC LAYER                        │ ║
║  │                                                           │ ║
║  │  • Services     (studentService.js)                       │ ║
║  │  • Validators   (studentValidator.js)                     │ ║
║  │                                                           │ ║
║  │ Business Rules:                                           │ ║
║  │   ✓ รหัสนักศึกษาต้องมี 10 หลัก                            │ ║
║  │   ✓ เกรดเฉลี่ย (GPA) ต้องอยู่ระหว่าง 0.00 - 4.00          │ ║
║  │   ✓ ห้ามลบนักศึกษาที่มีสถานะเป็น 'active'                 │ ║
║  │                                                           │ ║
║  └──────────────────────┬────────────────────────────────────┘ ║
║                         │                                      ║
║                         ▼                                      ║
║  ┌───────────────────────────────────────────────────────────┐ ║
║  │            💾 DATA ACCESS LAYER                           │ ║
║  │                                                           │ ║
║  │  • Repositories (studentRepository.js)                    │ ║
║  │  • Database     (connection.js)                           │ ║
║  │                                                           │ ║
║  └──────────────────────┬────────────────────────────────────┘ ║
║                         │                                      ║
╚═════════════════════════╪══════════════════════════════════════╝
                          │
                          ▼
              ┌─────────────────────────┐
              │    SQLite Database      │
              │     (students.db)       │
              └─────────────────────────┘
```

## Responsibilities ของแต่ละ Layer
#### 1. Presentation Layer
**หน้าที่หลัก:** รับ HTTP Request จากผู้ใช้ และส่ง HTTP Response กลับไป

`studentRoutes.js`: กำหนด API Endpoints ของระบบ

`studentController.js`: สกัดข้อมูลจาก Request และเรียกใช้งานชั้น Business

`errorHandler.js`: จัดการ Error ส่วนกลางของทั้งระบบ

#### 2. Business Logic Layer
**หน้าที่หลัก:** ประมวลผลกฎทางธุรกิจ (Business Rules) และตรวจสอบความถูกต้องของข้อมูล

`studentService.js`: คำนวณสถิติ เช่น averageGPA และควบคุมลำดับการทำงาน (Orchestration)

`studentValidator.js`: ตรวจสอบเงื่อนไขข้อมูล (Validation) เช่น ความยาวรหัสนักศึกษาและช่วงของเกรด

### 3. Data Access Layer
**หน้าที่หลัก:** จัดการการเขียน/อ่านข้อมูลลงในฐานข้อมูล SQLite

`studentRepository.js`: รวมคำสั่ง SQL (SELECT, INSERT, UPDATE, DELETE) ไว้ที่เดียว

`connection.js`: จัดการการเชื่อมต่อกับฐานข้อมูลและสร้างตารางเริ่มต้น

## Data Flow: Create Student
```
Client → Controller → Service → Repository → Database
         ↓ parse     ↓ validate  ↓ SQL       ↓ insert
         ← response ← ← ← ← ← ← ← ← ← ←
```

1. Client: ส่ง POST /api/students พร้อมข้อมูล JSON ใน Body

2. Presentation: Controller รับ Request และส่งต่อให้ Service

3. Business: Service เรียก Validator ตรวจสอบรหัส 10 หลัก และเรียก Repository บันทึกข้อมูล

4. Data Access: Repository รันคำสั่ง INSERT INTO students ลงใน SQLite

5. Database: บันทึกข้อมูลและคืนค่า id ใหม่กลับมา

6. Response: ข้อมูลไหลย้อนกลับผ่านเลเยอร์ต่างๆ จน Controller ส่ง 201 Created กลับหา Client

## Summary

### Architecture Benefits
✅ **Separation of Concerns** - แยก layer ชัดเจน  
✅ **Maintainability** - แก้ไขง่าย  
✅ **Testability** - Test แยก layer ได้  
✅ **Scalability** - ขยายง่าย
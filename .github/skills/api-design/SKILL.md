---
name: api-design
description: แม่แบบและแนวทางออกแบบ API Contract, Schema, Error Codes และฐานข้อมูลสำหรับ @architect และ @dev
---
# API & Database Design Skill

ใช้เมื่อออกแบบ Endpoint ใหม่, แก้ไข Payload/Response, หรือเขียน Contract ลง Section 4 ของ `.ai-team/board.md`

## 1. แม่แบบ API Contract
```markdown
### `METHOD /api/path`
- **Auth:** Public | Bearer Token | Session Cookie | Admin
- **Request Params / Query:** `{ id: string, page?: number }`
- **Request Body:** `{ field: type }` (ระบุ required / optional และ validation rule)
- **Success Response (`200` / `201`):** `{ ... }`
- **Errors:**
  - `400` Invalid input (field validation failed)
  - `401` Missing or invalid auth
  - `403` Forbidden
  - `404` Resource not found
  - `409` Conflict / duplicate
```

## 2. กติกาออกแบบ API
- **Naming:** ใช้ REST resource เป็นคำนามพหูพจน์ (`/api/users`, `/api/keys`), ใช้ HTTP method ให้ตรงความหมาย
- **Validation:** ตรวจ type, range, length และ enum ที่ boundary เสมอ ห้ามเชื่อ payload จาก client
- **Pagination:** Endpoint ที่คืนเป็น list ต้องกำหนด `limit` / `offset` (หรือ cursor) และค่าสูงสุด
- **Consistent Errors:** คืน error ในรูปแบบเดียวกันทั้งระบบ และห้ามส่ง stack trace หรือ internal DB error ออกไป

## 3. กติกาออกแบบ Database
- ระบุ `Table`, `PK/FK`, `Data Type`, `NOT NULL / UNIQUE / CHECK Constraint`
- กำหนด **Composite Index** ตาม Query Pattern จริง (เรียงคอลัมน์ equality → range/sort)
- ระวัง **N+1 Query** (ใช้ join/batch fetch) และหลีกเลี่ยง lock นานใน transaction
- Shared types ที่ทั้ง Backend และ Frontend ใช้ร่วมกัน ให้ยกเป็นของ `@dev` แล้วระบุไว้ใน API Contract

---
name: security-audit
description: Checklist ตรวจช่องโหว่ความปลอดภัย OWASP, Auth, Injection, SSRF และ Secrets สำหรับ @security
---
# Security Audit Skill

ใช้เมื่อสแกนความปลอดภัยของไฟล์ที่ถูกติ๊ก `[x]` ใน `.ai-team/board.md`

## 1. Auth & Access Control
- Route ที่ต้องล็อกอินมี auth middleware ครบทุกตัวไหม
- มีช่องโหว่ **IDOR** (ผู้ใช้แก้ `id` เพื่อเข้าถึง/แก้ไขข้อมูลของคนอื่น) ไหม
- มีการเช็คสิทธิ์/role ฝั่ง server ทุกครั้ง (ไม่เชื่อแค่ฝั่ง client) ไหม

## 2. Injection & Input Validation
- **SQL Injection:** ใช้ parameterized query / prepared statement ทุกจุดหรือไม่
- **XSS:** มีการ render HTML ดิบ (`innerHTML`, `dangerouslySetInnerHTML`) หรือไม่
- **Command / Path Traversal:** มีการนำ input ไปต่อ string ใน shell command หรือ file path โดยไม่ sanitize หรือไม่
- **SSRF:** URL ที่รับจากผู้ใช้ถูก validate scheme/host และบล็อก private/metadata IP (`169.254.169.254`, `127.0.0.1`, RFC1918) หรือไม่

## 3. Secrets & Data Exposure
- มี API key, password, token, private key hardcode อยู่ในโค้ดหรือไม่
- Error response หรือ log เปิดเผย stack trace, secret, หรือข้อมูลส่วนบุคคล (PII) เกินจำเป็นหรือไม่

## 4. Transport & Config
- CORS origin จำกัดเฉพาะโดเมนที่อนุญาตหรือไม่ (ระวัง `*` คู่กับ credentials)
- Cookie/JWT ตั้ง `HttpOnly`, `Secure`, `SameSite` เหมาะสมหรือไม่
- Endpoint สำคัญ (login, export, proxy) มี rate limit หรือ lockout หรือไม่

## 5. รูปแบบการรายงานลง `board.md`
```markdown
- [ ] [Critical|High|Medium|Low] path/to/file:line — ปัญหาและสถานการณ์ที่ถูกโจมตีได้ — วิธีแก้ → @owner
```
เรียงจาก `Critical` → `Low` และระบุ `@owner` ตาม File Ownership เสมอ

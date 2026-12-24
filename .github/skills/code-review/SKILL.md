---
name: code-review
description: Checklist ตรวจคุณภาพโค้ด Readability, Maintainability, Performance และ Pattern Consistency สำหรับ @reviewer
---
# Code Review Skill

ใช้เมื่อรีวิวไฟล์ที่ถูกติ๊ก `[x]` ใน `.ai-team/board.md` (**ไม่ทำซ้ำ**งาน `@security` และ `@qa`)

## 1. Readability & Structure
- ฟังก์ชันสั้นและทำหน้าที่เดียวหรือไม่ (Single Responsibility)
- ชื่อตัวแปร/ฟังก์ชันสื่อความหมายชัดเจน ไม่มี magic number หรือ logic ซ้อนลึกเกินไป

## 2. Maintainability & DRY
- มีโค้ดซ้ำซ้อนที่ควรแยกเป็น helper / shared function / reusable component หรือไม่
- มีการผูกมัด (coupling) แน่นเกินไป หรือแก้เกินขอบเขตของ task หรือไม่

## 3. Pattern Consistency
- ทำตาม naming, โครงสร้างโฟลเดอร์, error handling และ response format เดิมของโปรเจกต์หรือไม่
- มี dead code, unused import หรือ comment `// TODO` ที่ทิ้งค้างไว้หรือไม่

## 4. Performance
- มี **N+1 query**, loop ซ้อนที่ไม่จำเป็น, หรือดึงข้อมูลจาก DB/API เกินความต้องการหรือไม่
- ฝั่ง Frontend มี re-render เกินจำเป็นหรือขาด dependency ใน hook หรือไม่

## 5. Typing & Error Handling
- มีการใช้ `any` หรือ type assertion ที่ไม่ปลอดภัยหรือไม่
- มี missing null/undefined guard หรือ `catch {}` ว่างที่กลืน error หรือไม่

## 6. รูปแบบการรายงานลง `board.md`
```markdown
- [ ] [Must-fix|Should-fix|Nit] path/to/file:line — ปัญหาและผลกระทบ — วิธีแก้ที่แนะนำ → @owner
```
- **`Must-fix`:** บั๊กเชิงโครงสร้าง, performance ร้ายแรง, ผิด contract/pattern หลัก (บังคับแก้ใน Phase 4)
- **`Should-fix`:** ปรับแล้วดูแลง่ายขึ้นชัดเจน
- **`Nit`:** ข้อเสนอแนะเล็กน้อยด้าน style / naming

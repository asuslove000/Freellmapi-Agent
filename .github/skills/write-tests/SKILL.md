---
name: write-tests
description: แนวทางเขียนและรัน Unit/Integration Test ครอบคลุม Edge Cases และ Root Cause Analysis สำหรับ @qa
---
# Write & Run Tests Skill

ใช้เมื่อทำงานหมวด `[Tests]` หรือเขียน test ครอบคลุมไฟล์ที่ถูกติ๊ก `[x]` ใน `.ai-team/board.md`

## 1. กรณีทดสอบที่ต้องครอบคลุม
- **Happy Path:** input ปกติได้ output/status ตรงตาม API Contract
- **Boundary Values:** `null`, `undefined`, `""`, array ว่าง `[]`, ค่า `0`, ติดลบ, ค่ามากสุด/max length
- **Error & Exception Paths:** input ผิด format, auth ไม่ผ่าน, dependency throw error, timeout

## 2. Isolation & Determinism
- Mock dependency ภายนอก (network, third-party API, DB จริง, clock/เวลา, random)
- Test ต้องรันซ้ำกี่ครั้งก็ได้ผลเหมือนเดิม และไม่พึ่งลำดับการรันของ test อื่น

## 3. การรันจริง & วิเคราะห์ Root Cause
- **รันคำสั่ง test จริงทุกครั้ง** ห้ามสรุปว่าผ่านโดยไม่ได้รัน
- เมื่อ test พัง: ไล่ data flow ทีละขั้นจนเจอต้นเหตุจริงก่อนรายงาน (อย่าเดาจากบรรทัด error อย่างเดียว)

## 4. รูปแบบการรายงานลง `board.md`
- ผ่านทั้งหมด → ติ๊ก `[x]` ที่งาน `[Tests]` และระบุคำสั่ง test + จำนวนที่ผ่าน/ทั้งหมด
- ไม่ผ่าน → บันทึกใน `QA Failures`:
```markdown
- [ ] test name — error message — suspected root cause — path/to/file → @owner
```

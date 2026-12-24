---
agent: lead
description: แก้บั๊กหรือปรับโค้ดจุดเล็กๆ แบบประหยัด token (ข้าม @architect และ @reviewer)
---
งานแก้ด่วนขนาดเล็ก (Token Diet Mode):
- ข้าม `@architect` และ `@reviewer`
- อ่าน `.ai-team/board.md` และส่งเจ้าของไฟล์ (`@dev` หรือ `@ux-ui`) แก้ตรงจุดทันที (ไม่เกิน 2 ไฟล์)
- ส่ง `@qa` รัน test ยืนยัน (และ `@security` เฉพาะถ้าแตะ auth/input/secret)
- สรุปผลสั้นๆ เมื่อเสร็จ

สิ่งที่ต้องการแก้: ${input:issue:อธิบายบั๊กหรือจุดที่ต้องการแก้}

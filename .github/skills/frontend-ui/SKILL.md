---
name: frontend-ui
description: แนวทางสร้าง UI Component ที่รองรับครบ 4 สถานะ Responsive, Accessibility และปลอดภัยสำหรับ @ux-ui
---
# Frontend UI Skill

ใช้เมื่อสร้างหรือแก้ไขหน้าจอ, component, form หรือการเชื่อม API ตาม API Contracts ใน `.ai-team/board.md`

## 1. Complete UI States (บังคับครบ 4 สถานะ)
ทุก Component ที่ดึงข้อมูลจาก API ต้องรองรับ:
- **Loading:** skeleton หรือ spinner ที่ขนาดใกล้เคียงเนื้อหาจริง (กัน layout shift)
- **Empty:** ข้อความอธิบายสั้นๆ + ปุ่ม CTA ชัดเจนว่าผู้ใช้ทำอะไรต่อได้
- **Error:** ข้อความเข้าใจง่าย (ไม่โชว์ stack trace) + ปุ่ม **ลองใหม่**
- **Success:** แสดงข้อมูลครบตาม Contract และรองรับข้อความยาว/overflow

## 2. Layout & Visual Consistency
- ใช้ **Mobile-first responsive** (`sm:`, `md:`, `lg:`) ตรวจไม่ให้เกิด horizontal scroll
- ใช้ spacing และ typography scale ให้สม่ำเสมอทั่วโปรเจกต์ ไม่อัดข้อมูลแน่นเกินไป
- แยก UI ที่ใช้ซ้ำเกิน 2 จุดเป็น reusable component

## 3. Accessibility (A11y)
- ใช้ semantic HTML (`<button>`, `<nav>`, `<main>`, `<label>`, `<header>`)
- Color contrast อย่างน้อย `4.5:1`
- ปุ่มที่มีแต่ไอคอนต้องมี `aria-label` และทุก interactive element ต้องมี focus ring ชัดเจน

## 4. Frontend Security
- ห้ามใช้ `innerHTML` / `dangerouslySetInnerHTML` กับข้อมูลจากผู้ใช้หรือ API
- ห้ามเก็บ API key หรือ token สำคัญใน `localStorage` / `sessionStorage`
- Disable ปุ่ม submit ระหว่างรอ request เพื่อกันกดซ้ำ

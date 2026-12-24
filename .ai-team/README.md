# AI Engineering Team — Swarm Workflow (VS Code + FreeLLMAPI)

โฟลเดอร์นี้ใช้ประสานงาน **Multi-Agent Swarm** ใน VS Code ผ่าน **FreeLLMAPI** (`http://localhost:3001/v1`) สั่ง `@lead` ครั้งเดียว ทีมจะทำงานพร้อมกันเป็นเฟส คุยกันผ่านกระดาน และจำสิ่งที่เรียนรู้ข้ามรอบได้

---

## 1. โครงสร้างไฟล์

| ไฟล์ | หน้าที่ |
|---|---|
| `.ai-team/README.md` | คู่มือนี้ |
| `.ai-team/board.md` | กระดานกลาง: เป้าหมาย, File Ownership, Tasks, API Contracts, ผลรีวิว, **Message Board**, Run Log |
| `.ai-team/memory/<agent>.md` | **ความจำถาวร**ของแต่ละ agent อ่านตอนเริ่ม เขียนเพิ่มตอนจบ |
| `.github/copilot-instructions.md` | กติกากลางที่ทุก agent ต้องทำตาม (Swarm Protocol) |
| `.github/agents/*.agent.md` | บทบาท โมเดล และ tools ของแต่ละ agent |
| `.github/skills/*/SKILL.md` | คู่มือขั้นตอน/Checklist เฉพาะทาง (`api-design`, `frontend-ui`, `security-audit`, `code-review`, `write-tests`) |
| `settings.example.json` | ตัวอย่างการตั้งค่า Custom Language Models ใน VS Code ชี้ไปที่ `http://localhost:3001/v1/chat/completions` |

---

## 2. รายชื่อทีม (Agents Roster)

| Agent | Model ใน VS Code | หน้าที่ | แก้ไขได้ |
| :--- | :--- | :--- | :--- |
| **`@lead`** | `Lead Team` | ตัวคุม swarm: แบ่งเฟส เรียกทีมพร้อมกัน ส่งข้อความ เฝ้างานค้าง | `.ai-team/**` |
| **`@architect`** | `DB & Architect Team` | ออกแบบระบบ/DB, **แบ่ง File Ownership**, แตก Task, เขียน API Contract | `.ai-team/**` |
| **`@dev`** | `Dev Team` | เขียนโค้ด Backend, API, Business Logic | path ของ `@dev` |
| **`@ux-ui`** | `UX/UI Team` | สร้างหน้าจอ Frontend ตาม API Contract (รองรับภาพ) | path ของ `@ux-ui` |
| **`@security`** | `Security Team` | ตรวจช่องโหว่ บันทึก Finding พร้อมระบุเจ้าของไฟล์ | `.ai-team/**` |
| **`@reviewer`** | `Code Review Team` | ตรวจคุณภาพโค้ด (Readability, Maintainability, Performance, Pattern) | `.ai-team/**` |
| **`@qa`** | `QA & Test Team` | เขียนและรัน test บันทึก Failure พร้อมระบุเจ้าของไฟล์ | path ของ `@qa` |

> **Tip:** ใน `settings.example.json` ตั้งค่า `id` เริ่มต้นเป็น `auto` เพื่อให้ใช้งานผ่าน FreeLLMAPI Auto Router ได้ทันทีโดยไม่ต้องตั้งค่าเพิ่ม หากต้องการแยกโมเดลเฉพาะทางในแต่ละทีม ให้สร้าง Named Chain ใน FreeLLMAPI Dashboard (เช่น `auto:coding`, `lead-team`, `dev-team`) แล้วเปลี่ยนค่า `id` ใน `settings.example.json` ได้เลย

---

## 3. Flow ของ Swarm

```text
                    [Phase 0] @lead ตั้งเป้าหมาย
                              │
                    [Phase 1] @architect วางแผน + แบ่ง File Ownership
                              │
              ┌───────────────┴───────────────┐
    [Phase 2] @dev (Backend)      ║      @ux-ui (Frontend)     ← ทำพร้อมกัน
              └───────────────┬───────────────┘
              ┌───────────────────┼───────────────────┐
    [Phase 3] @security (ตรวจ)  ║  @reviewer (รีวิว)  ║  @qa (รัน test)  ← ทำพร้อมกัน
              └───────────────────┴───────────────────┘
                              │ มีข้อไม่ผ่าน?
                 ┌──── ใช่ ───┴─── ไม่ ────┐
    [Phase 4] ส่งแก้ตามเจ้าของไฟล์          [Phase 5] Done
         (@dev ║ @ux-ui พร้อมกัน)
         แล้วกลับ Phase 3 (สูงสุด 2 รอบ → ไม่ผ่านเป็น Blocked)
```

---

## 4. ความสามารถแบบ Swarm และวิธีที่ใช้จำลองใน VS Code

| ความสามารถ | ทำอย่างไร |
|---|---|
| **ทำงานพร้อมกัน** | `@lead` เรียก `runSubagent` หลายตัวในเทิร์นเดียว (Phase 2, 3, 4) |
| **ไม่แก้ไฟล์ชนกัน** | `@architect` แบ่ง **File Ownership** ไม่ให้ path ทับกัน ทุกตัวแก้ได้เฉพาะพื้นที่ตัวเอง |
| **คุยกันเอง** | **Message Board** (Section 6 ใน `board.md`) โพสต์ `- [ ] @from → @to: ...` แล้ว `@lead` ส่งข้อความให้ผู้รับในรอบถัดไป |
| **จำงานข้ามรอบ** | `.ai-team/memory/<agent>.md` แต่ละ agent อ่านตอนเริ่มและจดเพิ่มตอนจบ |
| **เฝ้างานค้าง** | `@lead` เทียบ board ก่อนและหลัง ถ้าไม่คืบหน้าจะเรียกซ้ำ 1 ครั้ง ค้างอีกเป็น `Blocked` |
| **ส่งแก้ถูกคน** | Finding/Failure ทุกข้อระบุ `→ @owner` ตาม File Ownership |

---

## 5. วิธีใช้งาน
- **เชื่อมต่อ VS Code:** นำค่าใน `settings.example.json` ไปใส่ใน VS Code (`Chat: Manage Language Models` / Custom Endpoints) แล้วใส่ Unified API Key จาก FreeLLMAPI
- **อัตโนมัติ (แนะนำ):** เลือก `@lead` แล้วพิมพ์งานครั้งเดียว
- **ทำเอง:** เลือก agent ทีละตัวแล้วกดปุ่ม Handoff (ทุก agent ยังทำตาม Swarm Protocol เหมือนกัน)
- **เริ่มงานใหม่:** ล้าง Section 1, 3–7 ใน `board.md` ให้กลับเป็น `*(none yet)*` แต่**เก็บ `memory/` ไว้** เพื่อให้ทีมจำบทเรียนจากงานก่อน

> [!TIP]
> FreeLLMAPI ช่วยรวมโควต้าและสลับ Provider (Auto Failover) ให้อัตโนมัติ ดูการใช้งานและโควต้าได้ที่ http://localhost:3001
> หากหลาย agent ยิงพร้อมกันถี่ๆ และติด 429 สามารถปรับ `PROXY_RATE_LIMIT_RPM` และเปิด `VALIDATE_TOOL_ARGUMENTS=1` ใน `.env` ได้

# KBank Branch Banking — Design System Contract & AI Handoff Pack

ชุดไฟล์มาตรฐานสำหรับ **ทีมพัฒนา (Frontend / Fullstack Dev)** และ **AI Coding Agents** (Antigravity, Claude Code, Cursor, Codex) สำหรับสร้างและต่อยอดหน้าจอ **Smart Front + PD Teller (Unified Branch Shell)** ให้ตรงกับ Figma Design System 100%

> **คู่มือแบบสไลด์ใน Figma:**  
> เปิดดูภาพรวมโครงสร้างและสารบัญ Component แบบ Interactive ได้ที่ Page [`Dev & AI Handoff Guide`](https://www.figma.com/design/mIPbnDxIZ4i15sp2pI4mIn/Design-System--New-SmartFront-?node-id=401-56) (`401:56`)

---

## 1. โครงสร้างไฟล์ใน Package นี้

```text
kbank-branch-design-system/
├─ README.md                              ← คู่มือเล่มนี้ (วิธีติดตั้ง, วิธีใช้งาน, Prompt AI)
├─ DESIGN_SYSTEM_CONTRACT.md              ← คัมภีร์กติกา UI ทั้งหมด (Single Source of Truth)
├─ GEMINI.md                              ← Auto-rule สำหรับ Antigravity / Gemini
├─ AGENTS.md                              ← Auto-rule มาตรฐานกลาง (Codex / Universal Agents)
├─ CLAUDE.md                              ← Auto-rule สำหรับ Claude Code
├─ .cursor/rules/kbank-branch-ds.mdc      ← Auto-rule สำหรับ Cursor IDE
├─ tokens.css                             ← ตัวแปร CSS Tokens ทั้งหมดจาก Figma
├─ components.css                         ← Primitive UI Classes (PageShell, ChannelCard, FlowStepper ฯลฯ)
├─ fonts/                                 ← ฟอนต์ Kurious Looped Cond (Light, Regular, Medium, SemiBold)
└─ prototypes/
   ├─ 00-unified-branch-shell.html        ← ต้นแบบ Interactive เต็มรูปแบบ (Smart Front + Deposit + Withdraw + ORFT)
   └─ 4.1.1-01-withdraw.html              ← ต้นแบบหน้าเดี่ยวที่อิง tokens.css + components.css
```

---

## 2. การนำไปใช้งานในโปรเจกต์ของทีม Dev

### กรณี 1: นำไปวางใน Repository (แนะนำ)
คัดลอกไฟล์ `.md` + `.cursor/rules/` + CSS Tokens + `fonts/` ไปวางในโปรเจกต์จริงของคุณ:

1. **วางไฟล์ AI Rules ไว้ที่ Root ของ Repo** (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursor/rules/kbank-branch-ds.mdc`) เพื่อให้ AI Tool ทุกตัวอ่านกติกาอัตโนมัติทันทีที่เปิดโปรเจกต์
2. **Import `tokens.css` ก่อนไฟล์สไตล์อื่นเสมอ** เพื่อใช้งานตัวแปร `--color-*`, `--spacing-*`, `--radius-*`, `--shadow-*`, `--font-family-primary`
3. **โหลดฟอนต์จาก `fonts/`** เฉพาะ 4 น้ำหนัก: `300 (Light)`, `400 (Regular)`, `500 (Medium)`, `600 (SemiBold)` (**ห้ามใช้ `700 Bold`**)
4. **ถ้าใช้ React / Vue / Angular / Tailwind:**
   - นำโครงสร้าง Class จาก `components.css` มาสร้างเป็น Shared UI Components ของระบบ (`<PageShell>`, `<ChannelSelector>`, `<FlowStepper>`, `<SectionCard>`, `<AmountInput>`, `<DataTable>`, `<FormModal>`)
   - ผูก Theme/Tailwind config เข้ากับ CSS custom properties ใน `tokens.css` ห้ามเขียนค่า Hex หรือ Spacing นอก Scale (`4, 8, 16, 24, 32, 48` px)

### กรณี 2: ทดลองเปิดเล่น Prototype ทันที
เปิดไฟล์ [`prototypes/00-unified-branch-shell.html`](./prototypes/00-unified-branch-shell.html) ในเบราว์เซอร์ได้ทันที (ไฟล์รวมฟอนต์และสไตล์แบบ Standalone) เพื่อทดลอง:
- ค้นหาข้อมูลลูกค้าใน **Smart Front**
- ทำรายการ **ฝากเงิน (Deposit)**, **ถอนเงิน (Withdraw)**, และ **โอนเงินต่างธนาคาร (Transfer → ORFT)** ครบ 4 ช่องทาง (`Cash / Transfer / G/L / IPA`) พร้อม **FlowStepper 4 ขั้น + Lock Step 4 ก่อน Post**, Auto `.00`, Modal ยืนยันรายการ และ Live Debit/Credit Journal

---

## 3. กติกาหลักที่ต้องคุมให้ตรง (Quick Checklist)

| หัวข้อ | กติกาที่ล็อกไว้ |
| :--- | :--- |
| **Viewports** | Desktop (`1440px` / `1280px`) และ Tablet (`768px`, Sidebar ยุบเป็น Rail `72px`) — **ไม่มี Mobile Layout** |
| **Typography** | `"Kurious Looped Cond"` (`300, 400, 500, 600` เท่านั้น) · ตัวเลขเงินใช้ `tabular-nums` ชิดขวา + Auto `.00` on blur/Enter |
| **Spacing Scale** | ใช้เฉพาะ **`4, 8, 16, 24, 32, 48` px** (`--spacing-4..48`) — ห้ามใช้ `10, 12, 18, 20, 28` |
| **Chrome & Shadows** | `Sidebar` ไร้ขอบขวา + `--shadow-lg` (`z-index: 20`) · `Tabs Bar` ไร้ขอบล่าง + `--shadow-md` (`z-index: 10`) · `SectionCard` มุม `24px` ไร้ขอบ (`border: none`) + `--shadow-xs` |
| **Sub-Channel Selector** | ใช้ **`ChannelCard`** (`.channel-choice-grid`, มุม `16px`, Padding `16px`, Icon Box `40×40`) เหนือ `SectionCard` — ห้ามวาง Pill Bar ซ้อนใต้ Main Tabs |
| **FlowStepper** | 4 ขั้นใน Track มุมโค้ง (`48px` tall), คั่นด้วย `16×16` SVG ChevronRight, ห้ามใช้ Unicode `✓`, **Lock ขั้น 4** ก่อน Post (สีเทาเท่าขั้น 2–3), **Lock ขั้น 1–3** หลัง Post |
| **Badges & Tables** | `StatusBadge` มีแค่ 3 สี (`badge-success`, `badge-warning`, `badge-danger`) · หัวตารางพื้น `--color-bg-kbank` ตัวหนังสือขาว |

---

## 4. วิธีสั่ง AI Agent เวลาต้องการเพิ่ม Function / หน้าจอใหม่

เมื่อมี Function ใหม่ของ **PD Teller** หรือ **Smart Front** ที่ยังไม่ได้สร้าง (เช่น `จ่ายบิล Bill Payment`, `ขายเช็ค CO GC DD`, `บริการต่างประเทศ FX`):

1. เปิดโปรเจกต์ที่มี Contract Pack นี้ (AI จะโหลด `AGENTS.md` / `CLAUDE.md` / `GEMINI.md` ให้อัตโนมัติ)
2. แนบ **เอกสารสเปก / คู่มือ PDF ระบบเดิม / Screenshot** หรือ **ลิงก์ Figma Flow** ของเมนูนั้น
3. ใช้ Prompt ตัวอย่างนี้ในการสั่ง:

```text
อ่าน @DESIGN_SYSTEM_CONTRACT.md, @tokens.css และ @components.css รวมถึงอ้างอิงโครงสร้างหน้าจอจาก @prototypes/00-unified-branch-shell.html

ช่วยสร้างหน้าจอสำหรับ Function "[ระบุชื่อเมนู เช่น จ่ายบิล (Bill Payment)]" ตามสเปก/ฟิลด์ในไฟล์ที่แนบมา โดยต้อง:
1. ใช้ Component, สี, ฟอนต์ (Kurious Looped Cond 300-600) และ Spacing (4/8/16/24/32/48px) ตาม Contract 100%
2. หากมีหลายช่องทางย่อย ให้ใช้การ์ดเลือกช่องทาง (.channel-choice-grid / ChannelCard) เหนือ SectionCard
3. ทำ FlowStepper 4 ขั้น (ล็อกขั้น 4 ก่อน Post และล็อกขั้น 1-3 หลัง Post) พร้อม Auto-format .00, Inline Validation Alert, Confirm Modal และ Live Journal Table
4. หลังสร้างเสร็จ ให้ตรวจสอบซ้ำว่าไม่มี Spacing นอก Scale, ไม่มี Unicode ✓ และปุ่มไม่โดนตัดขอบ
```

---

## 5. สารบัญ Figma Source of Truth (`mIPbnDxIZ4i15sp2pI4mIn`)

- **คู่มือ Dev & AI (Slides):** [`Dev & AI Handoff Guide` (`401:56`)](https://www.figma.com/design/mIPbnDxIZ4i15sp2pI4mIn/Design-System--New-SmartFront-?node-id=401-56)
- **Master Screen Template:** [`[Master Template] 4.1.1-01` (`216:1397`)](https://www.figma.com/design/mIPbnDxIZ4i15sp2pI4mIn/Design-System--New-SmartFront-?node-id=216-1397)
- **Flow ฝากเงินสด (14 หน้า):** [`Deposit · Cash · SDCH` (`302:55764`)](https://www.figma.com/design/mIPbnDxIZ4i15sp2pI4mIn/Design-System--New-SmartFront-?node-id=302-55764)
- **Flow โอน ORFT เงินสด (12 หน้า):** [`Transfer · ORFT · Cash · BORCH` (`329:3284`)](https://www.figma.com/design/mIPbnDxIZ4i15sp2pI4mIn/Design-System--New-SmartFront-?node-id=329-3284)
- **Component หลักที่สร้างเพิ่ม:** [`ChannelCard` (`364:426`)](https://www.figma.com/design/mIPbnDxIZ4i15sp2pI4mIn/Design-System--New-SmartFront-?node-id=364-426) · [`FlowStepper` (`387:376`)](https://www.figma.com/design/mIPbnDxIZ4i15sp2pI4mIn/Design-System--New-SmartFront-?node-id=387-376) · [`Icon16/ChevronRight` (`387:281`)](https://www.figma.com/design/mIPbnDxIZ4i15sp2pI4mIn/Design-System--New-SmartFront-?node-id=387-281)

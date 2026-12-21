# KBank Branch Banking — Design System Contract (v2.0 · AI-Agent Ready)

> **STRICT TOKEN LOCK (กฎเหล็กสำหรับ AI Agent ทุกค่ายและทีมพัฒนา):**
> **ห้ามสร้าง Token ใหม่ขึ้นมาเองเด็ดขาด** (ห้ามสร้าง Figma Variable, CSS Custom Property `--*`, Text Style, Radius, Spacing หรือ Effect Style ใหม่นอกเหนือจากที่กำหนดไว้ในไฟล์นี้และ `tokens.css`) หากจำเป็นต้องใช้ค่าที่ไม่มีอยู่ในระบบ **ให้หยุดและถามผู้ดูแล Design System เพื่ออนุมัติก่อนเสมอ**

> **Figma Source of Truth (ตรวจสอบก่อนสร้างทุกครั้ง):**
> - **Primary Design System File:** `Design-System--New-SmartFront-` (`fileKey: mIPbnDxIZ4i15sp2pI4mIn`)
>   - URL: `https://www.figma.com/design/mIPbnDxIZ4i15sp2pI4mIn/Design-System--New-SmartFront-`
>   - **Governance & Interaction Rules (Global Rulebook):** `?node-id=572-77` (`572:77`)
>   - **Master Screen Template (`[Master Template] 4.1.1-01`):** `?node-id=216-1397` (`216:1397`)
>   - **Ready-to-Use SectionCard (`Patterns · SectionCard`):** `?node-id=199-2` (`199:2`)
>   - **Foundations Pages:** `Foundations` (`3:165`), `Text Style` (`5:2`), `Spacing` (`6:2`), `Border Radius` (`6:3`), `Elevation & Effects` (`6:4`)
>   - **Component Pages:** `Button` (`9:182`), `Navigation` (`180:2`, incl. `Breadcrumb Bar` `678:340`, `FlowStepper` `387:376`), `Tabs` (`120:659`), `Input field` (`16:756`), `Form Controls` (`67:2`, incl. `Toggle` `523:108`), `Table` (`36:2`, incl. `Pagination` `678:1270`, `Empty State` `678:1289`, `Table Skeleton` `678:1292`), `Dialog & Feedback` (`68:2`, incl. `Toast` `678:597`, `Tooltip` `678:609`), `Data Display` (`165:2`)

---

## Section 1 · Viewport & PageShell Architecture

### Specification
- **Supported Devices ONLY:** Desktop (`1440px` standard, `1280px` compact) and Tablet (`768px` with collapsed `72px` icon rail).
- **PageShell (`100vh` Flex Row):**
  - `Sidebar`: `280px` (Desktop) / `72px` (Tablet-Collapsed)
  - `Main Column` (`flex: 1`):
    1. `Topbar` (`64px`, `#FFFFFF`, `padding: 16px 24px`): Title left (`Heading/Topbar-Title (H3)`), Teller Metadata Pill right (`radius/full`, `#F4F3F9`)
    2. `Main Tabs Bar` (`47px`, `#FFFFFF`, `1px #DBDBDB` bottom border, `Shadow/Md`)
    3. `Content Area` (`flex: 1`, `#F4F3F9` `--color-bg-canvas`, `padding: 24px 32px`): Holds `SectionCard`s
    4. `Docked Bottom Panel` *(optional, e.g. `ข้อมูลบัญชี`)*: `#FFFFFF`, `1px #CCCCCC` top border, `Shadow/Xs`, `padding: 16px 32px`
    5. `Sticky Action Bar` (`74px`, `#FFFFFF`, `1px #CCCCCC` top border, `padding: 16px 24px`)

### DO & DON'T
- **DO:** Place white `SectionCard`s inside `#F4F3F9` (`--color-bg-canvas`) workspace so surfaces separate clearly.
- **DO:** Keep `ข้อมูลบัญชี (Account Information)` docked flush at the bottom above `Sticky Action Bar` on teller transaction screens.
- **DON'T:** Create Mobile (`375px`/`390px`) layouts or apply rounded corners (`radius > 0`) to full-bleed docked bars (`Topbar`, `Docked Bottom`, `Sticky Action Bar`).

---

## Section 2 · Color Tokens (`14 color/bg` Essential Set)

### Specification
- **Brand Green (5):** `--color-bg-kbank` (`#00A94F`), `--color-bg-kbank-hover` (`#00873F`), `--color-bg-kbank-active` (`#006530`), `--color-bg-kbank-subtle` (`#EAF8F0`), `--color-bg-kbank-secondary` (`#CCEEDC`)
- **Neutral / Surface (4):** `--color-bg-surface` (`#FFFFFF`), `--color-bg-canvas` (`#F4F3F9`), `--color-bg-subtle` (`#DBDBDB`), `--color-bg-disabled` (`#CCCCCC`)
- **Semantic Status (4):** `--color-bg-warning-subtle` (`#FFEFDB`), `--color-bg-danger-subtle` (`#FDE5E2`), `--color-bg-danger` (`#D74738`), `--color-bg-danger-hover` (`#C44133`)
- **Overlay (1):** `--color-bg-overlay-dark` (`rgba(0, 0, 0, 0.5)`)

### DO & DON'T
- **DO:** Bind every fill, border, icon, and text to an existing token in `tokens.css` / Figma Variables.
- **DON'T:** Create new color tokens or use removed/deprecated tokens (`kbank-dark`, `kbank-deep`, `kbank-bright`, `surface-hover`, `info-subtle`, `overlay-light`) or raw hex values (`#FFFFFF`, `#333333`).

---

## Section 3 · Typography (`Kurious Looped Cond` · 15 Semantic Role Styles)

- **Allowed Weights ONLY:** `Light (300)`, `Regular (400)`, `Medium (500)`, `SemiBold (600)` — **NEVER `Bold (700)`**.
- **Monetary Figures:** Always use `font-variant-numeric: tabular-nums` and right-align amounts.

| Semantic Text Style | Weight | Size / LH | DO (Use For) | DON'T (Avoid) |
| :--- | :--- | :--- | :--- | :--- |
| `Display/Hero-Desktop` | SemiBold (600) | `42px / 52px` | Cover / Hero / Splash banner only | Never inside operational Teller screens |
| `Display/KPI-Amount` | SemiBold (600) | `33px / 42px` | Large KPI totals (`tabular-nums`) | Never for body text or form inputs |
| `Heading/Page-Title (H1)` | SemiBold (600) | `28px / 36px` | **Top-of-page main title ONLY** (max 1/screen) | Never inside cards, modals, or repeated sections |
| `Heading/Section-Title (H2)` | SemiBold (600) | `24px / 32px` | Major section heading outside cards | Never inside `SectionCard` or `FormModal` |
| `Heading/Topbar-Title (H3)` | SemiBold (600) | `20px / 28px` | App Topbar title / `Dialog` confirm title | Never for form labels or table cells |
| `Heading/Card-Title (H4)` | SemiBold (600) | `18px / 26px` | **`SectionCard` & `FormModal` headers ONLY** | Never replace top-of-page H1 |
| `Heading/Group-Title (H5)` | SemiBold (600) | `16px / 24px` | Sub-group / callout box title inside cards | Never for standard horizontal input labels |
| `Body/Bold-TableHeader` | SemiBold (600) | `16px / 24px` | **Table `<thead>`**, active Sidebar item, emphasized totals | Never for long multi-line paragraphs |
| `Body/Field-Label` | Medium (500) | `16px / 24px` | **Horizontal input labels (`176px`)**, Main Tabs, Buttons (M/L) | Never for helper or hint text |
| `Body/Default` | Regular (400) | `16px / 24px` | Input values, table cells, standard body copy | Never for page or card titles |
| `Body/Secondary-Light` | Light (300) | `16px / 24px` | De-emphasized supporting copy only | Never for amounts, labels, or error text |
| `Label/Badge-Action` | Medium (500) | `14px / 20px` | `StatusBadge`, Small Buttons (`32px`), emphasized tags | Never for primary input values |
| `Label/KeyValue-Desc` | Regular (400) | `14px / 20px` | **`KeyValueItem` left labels**, card subtitles | Never for primary CTA buttons |
| `Caption/Eyebrow-Chip` | Medium (500) | `12px / 16px` | Eyebrow pills, quick chips, compact tags | Never for body sentences |
| `Caption/Helper-Text` | Regular (400) | `12px / 16px` | **Input helper text**, validation hints, timestamps | Never for required field labels or primary CTAs |

---

## Section 4 · Official Spacing Scale (`4, 8, 16, 24, 32, 48` px ONLY)

### Specification
- **Allowed Values ONLY:** `4px` (`--spacing-4`), `8px` (`--spacing-8`), `16px` (`--spacing-16`), `24px` (`--spacing-24`), `32px` (`--spacing-32`), `48px` (`--spacing-48`).
- **Locked Semantic Spacing:**
  - Form field vertical stack (`SectionCard` body, `FormModal` `form-body`): **`16px`** (`--spacing-16`)
  - Input box top/bottom padding: **`8px`** (`--spacing-8`)
  - Input horizontal label-to-box gap: **`16px`** (`--spacing-16`), label width **`176px`**
  - `SectionCard` padding: **`24px`** (Desktop) / **`16px`** (Tablet/Compact)
  - `Sidebar` menu item gap: **`4px`** (`--spacing-4`), item padding **`8px 16px`**

### DO & DON'T
- **DO:** Step any intermediate spacing up to the official scale (`2 -> 4`, `12 -> 16`, `20 -> 24`).
- **DON'T:** Use `2, 6, 10, 12, 14, 18, 20, 28` px or create new spacing tokens.

---

## Section 5 · Border Radius (`0, 2, 4, 8, 12, 16, 24, 9999` px)

### Real Context Mapping (from `[Master Template] 4.1.1-01` & Components)
| Token | Value | CSS Variable | Real Screen Usage |
| :--- | :--- | :--- | :--- |
| `radius/none` | `0px` | `--radius-none` | Full-bleed bars (`Topbar`, `Main Tabs Bar`, `Docked Bottom`, `Sticky Action Bar`, `Sidebar`) |
| `radius/xs` | `2px` | `--radius-xs` | Micro indicators (active tab underline, tiny skeleton bars) |
| `radius/sm` | `4px` | `--radius-sm` | `Checkbox` square box, tiny inline badges |
| `radius/md` | `8px` | `--radius-md` | `TextField`, `AmountInput`, `Dropdown`, `DatePicker`, `TextArea` (`input-box`), `Banner / Alert`, `Balances Group Card`, `slot-area` |
| `radius/lg` | `12px` | `--radius-lg` | `Sidebar_Menu_Button`, `DataTable` outer wrapper, `DropdownMenu` list, `PageShell` frame |
| `radius/xl` | `16px` | `--radius-xl` | Callout / rule boxes (`Semantic Spacing Rules`), nested summary sub-cards |
| `radius/2xl` | **`24px`** | `--radius-2xl` | **Primary surfaces & overlays**: `SectionCard` (Desktop & Compact), `Dialog`, `FormModal` |
| `radius/full` | `9999px` | `--radius-full` | **Pills & circles**: All `Button`s, `StatusBadge`, `Radio`, `teller-meta-pill`, Eyebrow Tags, Quick Chips |

### DO & DON'T
- **DO:** Always use `radius/2xl` (`24px`) on `SectionCard`, `Dialog`, and `FormModal`, and `radius/md` (`8px`) on all input boxes.
- **DON'T:** Create new radius tokens (`6px`, `10px`, `14px`, `20px`) or apply `radius/full` to multi-line cards/tables.

---

## Section 6 · Elevation & Effects (`5` Official Effect Styles)

| Effect Style | CSS Variable / Spec | Real Screen Usage |
| :--- | :--- | :--- |
| `Shadow/Xs` | `--shadow-xs` (`0 1px 2px rgba(0,0,0,0.05)`) | **Level 1 (Resting):** `SectionCard`s and `Docked Bottom` panel over `#F4F3F9` canvas |
| `Shadow/Sm` | `--shadow-sm` | **Level 2 (Subtle Lift):** Hoverable cards or subtle elevated strips |
| `Shadow/Md` | `--shadow-md` | **Level 3 (Floating Panel):** `FormModal`, `DropdownMenu` floating list, `Main Tabs Bar` |
| `Shadow/Lg` | `--shadow-lg` | **Level 4 (Blocking Overlay / Nav):** `Dialog` (centered alert/confirm), `Sidebar` panel edge |
| `Focus/KBank` | `--focus-kbank` (`0 0 0 3px rgba(0,169,79,0.28)`) | **Accessibility Focus Ring ONLY:** Focused `Button`, `Input`, `Checkbox`, `Radio` |

### DO & DON'T
- **DO:** Pair `Shadow/Xs` with `1px solid --color-border-default` on `SectionCard`.
- **DO:** Apply `Focus/KBank` to every interactive control on keyboard focus (`:focus-visible`).
- **DON'T:** Create custom drop shadows, apply `Shadow/Md`/`Shadow/Lg` to resting page cards, or use `Focus/KBank` as a decorative card shadow.

---

## Section 7 · Component Specifications (Per-Component Do & Don't)

### 7.1 Button (`Button` `9:182`)
- **Variants:** `Primary` (`#00A94F` / white), `Secondary` (`#CCEEDC` / `#00A94F`), `Outline` (`#FFFFFF` / `1px #00A94F`), `Ghost` (transparent / `#006530`), `Danger` (`#D74738` / white).
- **Sizes:** `Small` (`32px`, `pad: 0 16px`), `Medium` (`40px`, `pad: 0 24px`), `Large` (`48px`, `pad: 0 24px`). Shape: `radius/full` (`9999px`).
- **Icon Color Parity (LOCKED):** Every icon placed inside a `Button` or interactive pill **MUST ALWAYS match the button's exact label font color** (`stroke="currentColor"` in CSS / matching semantic color in Figma) — `#FFFFFF` on `Primary` / `Danger`, `#00A94F` on `Secondary` / `Outline`, `#006530` on `Ghost`, `#B3B3B3` on `Disabled`. Never leave a dark `#333333` icon inside a green/white button.
- **DO:** Use at most **1 `Primary` button** per screen or modal footer; use `Ghost` for low-priority reset (`ล้างข้อมูล`) on the left of `Sticky Action Bar`; **always route irreversible / system-post Primary or Danger buttons through a Confirmation `Dialog` first** (see Section 8).
- **DON'T:** Duplicate the same action button in two places (e.g. `ดูตัวอย่างลายเซ็น` in Account Header AND `ตรวจสอบลายเซ็น` in Sticky Bar), add drop shadows to buttons, or execute an irreversible Post/Delete immediately on click without a confirmation popup.

### 7.2 Sidebar & Navigation (`Navigation` `180:2`)
- **Variants:** `Desktop` (`280px`) | `Tablet-Collapsed` (`72px`).
- **Anatomy:** `Brand Header` (`44px`, `pad: 8px 16px`, `gap: 16px`) + `Menu List` (`gap: 4px`, 17 standard branch items, `40px` row height, `pad: 8px 16px`, `gap: 16px`, `radius/lg 12px`).
- **Standard 17 Menu Items:** 1. ฝากเงิน (Deposit) · 2. ถอนเงิน (Withdraw) · 3. โอนเงิน (Transfer) · 4. เช็ค / เคลียร์ริ่ง (Cheque) · 5. บัญชีแยกประเภท (GL) · 6. ค่าธรรมเนียม (Manual Fee) · 7. ปรับดอกเบี้ย (Interest) · 8. จัดการเงินสด (Cash) · 9. ชำระบิล (Bill Payment) · 10. ตั๋วแลกเงิน (CO GC DD) · 11. บาทเนต (Bahtnet) · 12. เงินต่างประเทศ (Foreign) · 13. ตราสารหนี้ (Bond Market) · 14. แยกประเภท FX (FX GL) · 15. ชำระสินเชื่อ (Loan/PN) · 16. ปิดยอดสินเชื่อ (Payoff) · 17. ชำระพิเศษ (Special Pay).
- **DO:** Keep identical vertical Y-offsets (`40px` row + `4px` gap) in both Expanded and Collapsed states so toggling never shifts icons vertically.
- **DON'T:** Reorder the 17 legacy menu slots or remove disabled items (dim them with `--color-text-disabled` to preserve spatial memory).
  - **Docked Full-Width Breadcrumb Bar (`Breadcrumb Bar` `678:340`, `.breadcrumb-bar`):**
  - Used for multi-level drill-downs (`L2 -> L3 -> L4`, e.g., Smart Front Customer Overview → Detail → Edit). Never shown on L1 root screens.
  - **Pure Trail-Only Unified Header Chrome:** Docked full-width (`border-radius: 0`, `#FFFFFF` `--color-bg-surface`, `padding: 16px 24px`, `height: 64px`) directly beneath `Tabs / Main` with a `1px solid --color-divider-subtle` top divider and `--shadow-xs` bottom elevation (removing the bottom shadow on `Tabs / Main` via `.has-docked-breadcrumb`). Displays ONLY the clickable breadcrumb trail (flush-left aligned with `Tabs / Main`) so scrollable `.content-area` slides cleanly underneath without visual clutter.
  - **Card-Header Back Button:** Place the explicit `‹ ย้อนกลับ` (`Button / Secondary (Outline)`, `sm`, green `#00A94F` chevron matching its label text) at the top-left inside the primary `SectionCard` directly above the Card Title (`gap: 16px`).
  - **Unsaved Changes Guard:** Clicking `‹ ย้อนกลับ`, any breadcrumb link, or switching `Tabs / Main` while a deep form is dirty MUST open an Unsaved Changes `Dialog` (`356px`).

### 7.3 Tabs (`Tabs` `120:659`)
- **Types:** `Tabs / Main` (Underline active bar `#00A94F`, `Body/Field-Label`) and `Tabs / Sub` (Pill chips).
- **DO:** Use `Tabs / Main` for primary mode switching (`เงินสด | Quick Cheque | Credit Card | QR Code`) and docked account tabs (`ข้อมูลบัญชี | ข้อมูลลูกค้า | รายการบัญชี | ข้อผิดพลาด`).
- **DON'T:** Nest two underline tab bars directly against each other without a card or section boundary.

### 7.4 Input Fields (`Input field` `16:756` & `DatePicker` `67:173`)
- **Components:** `TextField`, `AmountInput`, `Dropdown`, `TextArea`, `DatePicker`.
- **Anatomy:** Horizontal label column **`176px`** (`Body/Field-Label` `16px Medium`), gap **`16px`**, `input-box` (`padding: 8px 16px`, `min-height: 40px` -> `42–43px`, `radius/md 8px`), vertical stack gap **`16px`** (`--spacing-16`), helper text in `Caption/Helper-Text` (`12px`).
- **DO:** Use `Dropdown` only for `> 5` options (use `Radio` for `2–5` options), and right-align `tabular-nums` with unit (`บาท`) in `AmountInput`.
- **DON'T:** Change horizontal label width away from `176px`, use `12px` top/bottom box padding, or stack fields tighter than `16px`.

### 7.5 Form Controls (`Form Controls` `67:2`)
- **Components:** `Checkbox` (`radius/sm 4px`), `Radio` (`radius/full`), `Toggle` (`523:108`, `36×20px` pill track, `State=Off | On`).
- **Optional Toggle Box (`.optional-toggle-box`):** Use `#F4F3F9` (`--color-bg-canvas`, `radius/xl 16px`, `padding: 8px 16px` collapsed / `16px` open) controlled by `Toggle` (`Off` default) to hide Secondary/Optional notification groups (e.g., `SMS Sender Name`, `SMS (Mobile No.)`, `SMS Language`) while keeping primary/regulatory inputs (`IDVA Ref No.`) and general `Comments` outside the toggle.
- **DO:** Align inline `Checkbox` cleanly at `42px` height beside its `176px` label directly on the white card surface.
- **DON'T:** Wrap a `Checkbox` in a grey bordered box that looks like a disabled text input.

### 7.6 SectionCard (`Patterns · SectionCard` `199:2`)
- **Pattern:** Editable Auto Layout `FRAME` template (NOT a locked `COMPONENT_SET` wrapper) composed of live DS components.
- **Specs:** `#FFFFFF`, `1px solid --color-border-default`, `radius/2xl` (`24px`), `Shadow/Xs`, `padding: 24px` (Desktop) / `16px` (Compact), internal gap `16px` (per official spacing scale).
- **DO:** Copy-paste ready-made templates (`Desktop · KeyValue + Tabs`, `Desktop · Transaction Form`, `Desktop · Slot Starter`, `Compact`) and freely add/remove rows inside `body`.
- **DON'T:** Wrap `SectionCard` back into a rigid Figma Component Set that forces designers to Detach Instance.

### 7.7 KeyValueItem & Account Summary Split (`Data Display` `165:2` · `KeyValueItem` `165:73`)
- **Anatomy & Layout Priority:**
  - `Layout=Horizontal` **(Primary Default — ใช้เป็นตัวเลือกแรกเสมอ)**: Left `label-col` fixed **`176px`** (`Label/KeyValue-Desc`, `--color-text-secondary`) + **`16px`** (`--spacing-16`) gap + Right `value` (`Body/Default`, `--color-text-primary`), `padding: 8px 0` (`--spacing-8`), vertical sizing **`HUG`**.
  - `Layout=Stacked` **(Fallback Only — ใช้เฉพาะกรณีไม่มีพื้นที่แนวนอนจริงๆ เท่านั้น)**: Label top + **`4px`** (`--spacing-4`) gap + Value bottom (e.g. tight 3-col grids or compact summary strips).
- **Emphasis Variants (4):** `Default` (`#333333`), `Highlight` (`#00A94F` SemiBold — account owner / available balance), `Danger` (`#D74738` SemiBold — active holds / abnormal flags), `Amount` (right-aligned `tabular-nums`).
- **Properties:** `Label`, `Value`, `Subtext`, `Show Subtext` (default `false`), `Show Divider` (default `false`).
- **Master Screen Pattern (`4.1.1-01`):** Left column = `Identity Group` on white (`ชื่อบัญชี`, `ประเภทบัญชี`, `สาขา`, `อัตราดอกเบี้ย`); Right column = `Balances Group Card` (`#F4F3F9`, `radius/md 8px`) with all 4 amounts right-aligned (`tabular-nums`) and `ยอดเงินที่ใช้ได้` first in `#00A94F`.
- **DO:**
  - **Prioritize `Layout=Horizontal` (left–right) first**; only fall back to `Layout=Stacked` when horizontal width is genuinely too narrow.
  - Use strictly for **read-only** account, customer, and confirmation summary data.
  - Keep vertical height set to **`HUG` (`AUTO`)** on every instance so `Show Divider` and `Show Subtext` never collide.
  - Right-align all monetary rows (`tabular-nums`) inside `Balances Group Card` and turn `Show Divider` off on clean 2-column split summaries.
  - Edit text via Component Properties (`Label`, `Value`, `Subtext`) instead of detaching.
- **DON'T:**
  - Never default to `Layout=Stacked` in areas that have enough width for `Layout=Horizontal`.
  - Never use `KeyValueItem` for editable form inputs (use `TextField`, `AmountInput`, or `Dropdown`).
  - Never force a `FIXED` vertical height (e.g. `20px`) on instances — causes divider and text overlap.
  - Never mix left-aligned and right-aligned numbers in the same balance group.
  - Never apply `Emphasis=Danger` to a normal `0.00` hold balance (reserve for non-zero holds/alerts).
  - Never alter the `176px` horizontal `label-col` width or create custom text/color tokens.

### 7.8 StatusBadge (`Table` `36:2`)
- **3 Variants ONLY:** `Success` (`#EAF8F0` / `#006530`), `Warning` (`#FFEFDB` / `#815A2D`), `Danger` (`#FDE5E2` / `#D74738`). Padding `4px 8px`, `radius/full`, `Label/Badge-Action`.
- **DO:** Use `Success` (green) for approved, active, in-progress (`กำลังตรวจสอบ`), and step indicators (`Step 1/4`).
- **DON'T:** Create or use a blue `Info` StatusBadge variant.

### 7.9 DataTable, Pagination, Empty State & Skeleton (`Table` `36:2`)
- **Specs:** Semantic `<table>`, `thead` background `#00A94F` (`--color-bg-kbank`), **white text `#FFFFFF` (`Body/Bold-TableHeader`)** and white sort arrows. Zebra rows `#FFFFFF` / `#F4F3F9`, outer `radius/lg` (`12px`), Tablet horizontal scroll (`overflow-x: auto`).
- **Supporting Components:** `Pagination` (`678:1270`, `.pagination`, `Default | Compact`), `Empty State` (`678:1289`, `.empty-state`, `No Search Yet | No Results Found`), and `Table Skeleton` (`678:1292`, `.skeleton-bar` loading rows while fetching from Core Bank).
- **DO:** Keep `State / Loading` skeleton rows alternating `#FFFFFF` and `#F4F3F9` with `#DBDBDB` (`--color-bg-subtle`) shimmer bars and green/white header.
- **DON'T:** Put green or dark text on green table headers, or change `Button / Secondary` (`ดูข้อมูล`) inside action columns to white text.

### 7.10 Feedback & Overlays (`Dialog & Feedback` `68:2`)
- **`Banner / Alert`:** Embedded inline notices (`radius/md 8px`, `padding: 16px`, `gap: 16px`, content gap `4px`). Info/Success use KBank green subtle; Warning uses amber; Danger uses red.
- **`Toast` (`678:597`, `.toast`):** Non-blocking top-right floating notification (`max-width: 400px`, `radius/xl 16px`, `Shadow/Md`, auto-dismiss `4s`). Follows KBank 3-variant rule (`Success | Warning | Danger` — no blue Info).
- **`Tooltip` (`678:609`, `.tooltip`):** Dark `#1E1E1E` surface with white `Remark/Normal` text (`padding: 8px 16px`, `radius/md 8px`), shown on hover and `:focus-visible` to explain banking codes (`IDVA`, `SDCH`, `LPM ID`, `CCY Rate`).
- **`Dialog` (Centered Alert/Confirm):** `356px` wide, `radius/2xl` (`24px`), `padding: 24px`, `Shadow/Lg`, borderless, `Show Close` default `false`.
- **`FormModal` (Form Input Popup):** `Compact (382px)` / `Wide (520px)`, `radius/2xl` (`24px`), `padding: 24px`, `gap: 24px`, `form-body` vertical gap **`16px`**, `Shadow/Md`, left-aligned header.
- **DO:** Use `Dialog` for every irreversible/system-post confirmation (with key transaction summary) and unsaved-changes warning; use `FormModal` whenever the user must type inputs (e.g. Supervisor Override).
- **DON'T:** Put text inputs inside a centered `Dialog`, skip confirmation before irreversible system posts, or use `20px` padding/gap inside `FormModal` (use `24px`).

---

## Section 8 · Interaction & Safety Governance (Irreversible Actions & Unsaved Changes)

### 8.1 Mandatory Confirmation Popup Rule (LOCKED)
Every action that **posts to Core Bank / backend systems** or **cannot be undone** MUST open a centered **`Dialog` (`356px`, `radius/2xl`, `Shadow/Lg`, `Show Close = false`)** before executing. Never fire irreversible API calls immediately on a single button click.

| Action Category | Examples | Popup Required? | Dialog Style & CTA Rule |
| :--- | :--- | :--- | :--- |
| **Irreversible / System Post** | Post รายการขึ้นระบบ, ถอนเงินสด, ฝาก/โอนเงิน, ชำระบิล, อนุมัติรายการ (Approve) | **MANDATORY (`Dialog`)** | Restate key summary (Account No. + Amount / Recipient) + specific Primary CTA (e.g. `ยืนยันถอนเงิน`, `ยืนยันการส่งข้อมูล`) |
| **Destructive / Permanent** | ยกเลิกรายการถาวร, ลบข้อมูล, ปิดบัญชี, ปฏิเสธรายการ (Reject) | **MANDATORY (`Dialog`)** | Explain irreversible impact + **`Button / Danger`** (Red) CTA (e.g. `ยืนยันการยกเลิก`) |
| **Unsaved Changes Navigation** | กดเปลี่ยนเมนู Sidebar, กดย้อนกลับ, หรือกดปิดหน้าขณะที่ฟอร์มมีการแก้ไขค้างไว้ | **MANDATORY (`Dialog`)** | Warn that unsaved edits will be lost + `ละทิ้งการแก้ไข` vs `อยู่หน้านี้ต่อ` |
| **Reversible / Read-Only** | ค้นหาข้อมูล, กรองตาราง, สลับ Tab, กดดูรายละเอียด, พิมพ์สำเนา | **NO Popup** | Execute immediately without interrupting the teller's workflow |

### 8.2 DO & DON'T
- **DO:** Always include a **Confirmation `Dialog`** step in both Figma flows and HTML/code prototypes whenever a button posts to the system or performs an irreversible change.
- **DO:** Restate **critical transaction values** (e.g., Account Number, Customer Name, Amount in `tabular-nums`) inside the Confirmation `Dialog` so the teller can double-check before confirming.
- **DO:** Use explicit action verbs on the confirm button (`ยืนยันถอนเงิน`, `ยืนยันการส่งข้อมูล`, `ยืนยันการลบ`) and use `Button / Danger` for destructive actions.
- **DO:** Trigger an **Unsaved Changes `Dialog`** when the teller clicks away from a dirty form (`Sidebar` switch, Back, Cancel).
- **DON'T:** Execute a System Post, withdrawal, transfer, or permanent delete immediately on button click without a Confirmation `Dialog`.
- **DON'T:** Use vague generic labels like `"ตกลง"` / `"OK"` on irreversible confirmation buttons.
- **DON'T:** Show unnecessary confirmation popups for safe read-only or reversible actions (search, filter, view, tab switch).

---

## Section 9 · Keyboard-First Teller UX & Focus Specification (Ref Figma `678:1325`)

Branch tellers operate primarily via keyboard without lifting hands to the mouse. Every screen and interactive component MUST implement:

- **Visible Keyboard Focus Ring (`:focus-visible`):**
  - Apply `outline: 2px solid var(--color-border-kbank); outline-offset: 2px;` on all buttons, tabs, sidebar items, toggles, checkboxes, breadcrumbs, and pagination controls when focused via keyboard (`:focus-visible`). Never remove focus outline without an equally visible replacement.
- **Predictable Tab Order (`1 → 4`):**
  1. **Primary Form Fields** (`Account No.`, `Amount`, `Passbook`, `Fee`, `IDVA`) — automatically skip `readonly` and `disabled` fields.
  2. **Comments & Optional Toggle Box** (`Space` toggles ON/OFF).
  3. **Inline Card Actions** (`Outline` Back/Clear → `Primary` Next/Confirm CTA).
  4. **Docked Bottom Reference Tabs** (`ข้อมูลบัญชี`, `ข้อมูลลูกค้า`, `รายการบัญชี`).
- **Modal Focus Trap & Focus Return:** When any `Dialog` or `FormModal` opens, move focus inside the modal, trap `Tab` / `Shift+Tab` within it, allow `Esc` to close dismissible popups, and restore focus to the triggering element on close.
- **Standard Branch Keybindings:**

| Key | Behavior |
| :--- | :--- |
| `Tab` / `Shift+Tab` | Move sequentially across fields in Tab Order (skip `readonly` / `disabled`) |
| `Enter` (Lookup / Amount) | Trigger Core lookup immediately; auto-format amount to `,.00` |
| `Space` | Toggle `Checkbox`, `Radio`, or `Toggle` (`ส่ง SMS แจ้งเตือนผู้รับ`) |
| `Esc` | Close `Dialog`, `FormModal`, or `DropdownMenu` and restore focus |
| `F2` | Focus primary lookup input (`Account No.` / `CIS ID`) immediately |
| `F8` | Clear form (opens Unsaved Changes `Dialog` if form is dirty) |
| `Ctrl / ⌘ + Enter` | Trigger active step's Primary CTA (on Step 3 opens Confirm `Dialog` — never bypass confirmation) |
| `↑ ↓ ← →` | Navigate options inside `Dropdown`, `ChannelCard`, and `Radio` groups |

---

## Section 10 · Standard Branch Error Code & Message Matrix (Ref Figma `678:1399`)

Use consistent Thai error copy and UI surfaces across all branch modules:

| Error Code | Scenario | Severity & UI Surface | Standard Thai Message | Teller Recovery Action |
| :--- | :--- | :--- | :--- | :--- |
| `ERR-BAL-001` | ยอดเงินคงเหลือไม่เพียงพอ | `Danger · Inline Input` | ยอดเงินที่ใช้ได้ไม่เพียงพอสำหรับทำรายการนี้ | ตรวจสอบยอดเงินที่ใช้ได้ในแถบ `ข้อมูลบัญชี` หรือแก้ไขจำนวนเงิน |
| `ERR-ACC-002` | บัญชีอายัด / ห้ามถอน | `Danger · Banner / Alert` | บัญชีนี้มีสถานะอายัดหรือจำกัดการทำรายการ | ตรวจสอบเงื่อนไขใน Smart Front และแจ้งติดต่อสาขาเจ้าของบัญชี |
| `ERR-KYC-003` | KYC หมดอายุ / Sanction | `Danger · Banner / Alert` | พบ Sanction Review Flag หรือ KYC/CDD หมดอายุ — ห้ามทำธุรกรรม | อัปเดตเอกสาร KYC/CDD และผ่านการตรวจสอบ AMLO ก่อนดำเนินการ |
| `ERR-IDVA-004` | ยอด ≥ 300,000 ขาด IDVA | `Danger · Banner + Inline` | รายการตั้งแต่ 300,000.00 บาทขึ้นไป ต้องพิสูจน์ตัวตน (IDVA) | กดปุ่ม `พิสูจน์ตัวตน` เพื่อรับรหัสอ้างอิง `IDVA Ref No.` ก่อนกดถัดไป |
| `ERR-DEV-005` | อุปกรณ์สาขาไม่พร้อม | `Warning · Toast / Banner` | ไม่พบอุปกรณ์ต่อพ่วง (Dip Chip / เครื่องพิมพ์สมุด) | ตรวจสอบสายเชื่อมต่อ/กระดาษ หรือเลือกกรอกมือ / พิมพ์สลิปซ้ำ |
| `ERR-SYS-006` | Core Bank Timeout | `Danger · Dialog / Toast` | ไม่สามารถเชื่อมต่อระบบหลังบ้านได้ชั่วคราว (Timeout) | ห้ามกด Post ซ้ำทันที — ตรวจสอบ `Transaction List` ก่อนทำรายการใหม่ |

# KBank Branch Banking Design System — Universal AI Agent Instructions (`AGENTS.md`)

> This file is vendor-neutral and designed to work with **any AI coding/design agent** (Claude, GPT/Codex, Cursor, Windsurf, Gemini/Antigravity, etc.).

## 0. STRICT TOKEN LOCK (NEVER CREATE NEW TOKENS)
- **DO NOT** create new Figma Variables, CSS custom properties (`--*`), Text Styles, Border Radius values, Spacing values, or Effect/Shadow Styles on your own.
- Always bind exclusively to existing tokens defined in `DESIGN_SYSTEM_CONTRACT.md` and `tokens.css`.
- If a design requires a token that does not exist, **STOP and ask the user for approval first**.

## 1. Mandatory Pre-Work Reference (Check Before Building Anything)
Before creating or modifying any screen, component, or HTML prototype:
1. Check the **Figma Source of Truth**:
   - File: `Design-System--New-SmartFront-` (`fileKey: mIPbnDxIZ4i15sp2pI4mIn`)
   - URL: `https://www.figma.com/design/mIPbnDxIZ4i15sp2pI4mIn/Design-System--New-SmartFront-`
   - Governance & Interaction Rules (Global Rulebook): `?node-id=572-77` (`572:77`)
   - Master Screen Template (`4.1.1-01`): `?node-id=216-1397` (`216:1397`)
   - Ready-to-Use `SectionCard` Templates: `?node-id=199-2` (`199:2`)
   - Semantic Text Styles & Governance: `?node-id=5-2` (`5:2`)
2. Read `DESIGN_SYSTEM_CONTRACT.md` in this repository.
3. For HTML/CSS prototypes, always import `tokens.css` and `components.css`, and match `prototypes/4.1.1-01-withdraw.html`.

---

## 2. Hard Rules — DO & DON'T (Zero Exceptions)

### Typography (`Kurious Looped Cond` — 15 Semantic Role Styles)
- **DO** use `Heading/Page-Title (H1)` (`28px SemiBold`) **ONLY** for the single top-of-page main title (max 1 per screen).
- **DO** use `Heading/Topbar-Title (H3)` (`20px SemiBold`) for the app Topbar screen title and Dialog confirm titles.
- **DO** use `Heading/Card-Title (H4)` (`18px SemiBold`) for `SectionCard` and `FormModal` headers.
- **DO** use `Body/Field-Label` (`16px Medium`) for horizontal `176px` form labels, Main Tabs, and Medium/Large Buttons.
- **DO** use `Body/Bold-TableHeader` (`16px SemiBold`) for green `Table` headers (`#FFFFFF`), active Sidebar items, and emphasized totals.
- **DO** use `font-variant-numeric: tabular-nums` and right-alignment for all monetary figures.
- **DON'T** ever use `font-weight: 700` (`Bold`) — only `300 Light`, `400 Regular`, `500 Medium`, `600 SemiBold` are allowed.
- **DON'T** use `Display/Hero-Desktop` (`42px`) or `Heading/Page-Title (H1)` inside cards, modals, or tables.
- **DON'T** use `Body/Secondary-Light` for amounts, form labels, or error messages.
- **DON'T** hardcode arbitrary font sizes or line-heights outside the 15 defined styles.

### Spacing (`4, 8, 16, 24, 32, 48` Scale ONLY)
- **DO** use **ONLY `4, 8, 16, 24, 32, 48` px** (`--spacing-4..48`) for all paddings, margins, and gaps.
- **DO** use `16px` (`--spacing-16`) vertical gap between stacked form fields (`TextField`, `AmountInput`, `Dropdown`, `DatePicker`) in both `SectionCard` and `FormModal`.
- **DO** use `8px` (`--spacing-8`) top/bottom padding (`min-height: 40px`) on all input boxes and `176px` fixed width for horizontal labels.
- **DON'T** use intermediate numbers (`2`, `6`, `10`, `12`, `14`, `18`, `20`, `28` px) — step up to the nearest official value (e.g. `20px -> 24px`, `12px -> 16px`, `2px -> 4px`).

### Colors (`14 color/bg` Tokens — No Raw Hex)
- **DO** bind every fill/stroke/text to semantic tokens in `tokens.css` (`--color-bg-surface`, `--color-bg-canvas`, `--color-bg-kbank`, etc.).
- **DO** ALWAYS match icon color inside any `Button` or interactive pill to its exact label font color (`currentColor`: `#FFFFFF` on Primary/Danger, `#00A94F` on Secondary/Outline, `#006530` on Ghost — never dark gray on green/white labels).
- **DO** use **3 `StatusBadge` variants only**: `Success` (green — also used for step/info status), `Warning` (amber), `Danger` (red).
- **DON'T** use blue `Info` badges or deprecated tokens (`kbank-dark`, `kbank-deep`, `kbank-bright`, `surface-hover`, `info-subtle`, `overlay-light`).
- **DON'T** leave raw unbound hex colors (`#FFFFFF`, `#333333`) in Figma or ad-hoc hex codes in CSS.

### Layout & Components
- **DO** design strictly for **Desktop (`1440px`/`1280px`)** and **Tablet (`768px`)** — Sidebar collapses smoothly from `280px` to `72px` (`40px` row height, `4px` gap).
- **DO** keep `SectionCard` as editable Auto Layout containers (`border-radius: 24px`, `padding: 24px` Desktop / `16px` Compact) on `#F4F3F9` canvas.
- **DO** keep `Dialog` (`356px` centered alerts) separate from `FormModal` (`382px`/`520px` form popups).
- **DON'T** design Mobile layouts, wrap checkboxes in grey input-like boxes, or put green/dark text on green table headers.

### Interaction & Safety Rules (Mandatory Confirmation)
- **DO** always trigger a centered Confirmation **`Dialog`** (`356px`, `Show Close = false`) before executing ANY **irreversible or system-post action** (posting to Core Bank, cash withdrawal/deposit/transfer, approvals, permanent cancel/delete).
- **DO** restate key transaction summary data (e.g., Account No. + Amount) inside financial/post Confirmation Dialogs, and use specific action button labels (`ยืนยันถอนเงิน`, `ยืนยันการส่งข้อมูล`) — use `Button / Danger` (red) for destructive actions.
- **DO** show an **Unsaved Changes `Dialog`** when navigating away from a dirty form (clicking Sidebar menu, Back, or Cancel).
- **DON'T** execute an irreversible System Post or permanent deletion immediately on button click without a Confirmation `Dialog`, and **DON'T** interrupt safe reversible/read-only actions (search, filter, view, tab switch) with popups.

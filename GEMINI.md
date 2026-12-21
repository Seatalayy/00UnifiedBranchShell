# KBank Branch HTML Prototype Workspace Rules

**STRICT TOKEN LOCK:** NEVER create new CSS custom properties (`--*`), Figma Variables, Text Styles, or Effect Styles on your own. Always reuse existing tokens from `tokens.css` and `DESIGN_SYSTEM_CONTRACT.md`; if a new token seems needed, stop and ask the user first.

Before creating any new screen, component, or HTML prototype, **check the Figma Design System reference first**:
- **Primary Figma Design System (`fileKey: mIPbnDxIZ4i15sp2pI4mIn`):** `https://www.figma.com/design/mIPbnDxIZ4i15sp2pI4mIn/Design-System--New-SmartFront-`
- **Master Screen Reference (`216:1397`):** `?node-id=216-1397` (`[Master Template] 4.1.1-01`)
- **SectionCard Templates (`199:2`):** `?node-id=199-2` (`Patterns · SectionCard`)
- If Figma MCP (`get_screenshot` / `get_design_context`) is available, inspect relevant components/patterns from `mIPbnDxIZ4i15sp2pI4mIn` first; otherwise follow `DESIGN_SYSTEM_CONTRACT.md` and `prototypes/4.1.1-01-withdraw.html`.

Always follow `AGENTS.md` and `DESIGN_SYSTEM_CONTRACT.md` in this workspace when building or updating HTML prototypes:

1. **Reuse CSS Contract:** Import `../tokens.css` and `../components.css` (from `prototypes/*.html`) rather than inventing ad-hoc colors, border radii, or custom CSS scales.
2. **Locked UI Invariants:**
   - Desktop (`1440px` / `1280px`) and Tablet (`768px`) only — no Mobile layouts.
   - Font `"Kurious Looped Cond"` (`300`, `400`, `500`, `600` only — no `700`).
   - **Allowed Spacing Scale:** Use **ONLY `4, 8, 16, 24, 32, 48` px** (`--spacing-4..48`) for all paddings/gaps — **no intermediate numbers** (`10`, `12`, `18`, `20`, `28`); replace `20px` with `24px`.
   - Form field vertical stack gap = `16px` (`--spacing-16`), Horizontal label = `176px`, Input vertical padding (`TextField`, `AmountInput`, `Dropdown`, `DatePicker`) = `8px` (`--spacing-8`, `min-height: 40px`).
   - `SectionCard` uses `border-radius: 24px` (`--radius-2xl`), **no outer border/stroke (`border: none`)**, and `box-shadow: var(--shadow-xs)` on `--color-bg-canvas` (`#F4F3F9`).
   - `StatusBadge` uses **3 variants only** (`badge-success`, `badge-warning`, `badge-danger`) — no blue info badge.
   - `Table` headers use green `--color-bg-kbank` with white `--color-text-inverse` text.
   - **Mandatory Confirmation & Safety Rules:** Every irreversible / system-post action (Post to Core Bank, withdraw, transfer, approve, permanent delete/cancel) MUST open a Confirmation `Dialog` (`356px`, `Show Close = false`) showing key transaction summary (Account No. + Amount) and explicit CTA labels (`Button / Danger` for destructive actions) before executing. Navigating away from a dirty form MUST show an Unsaved Changes `Dialog`. Never show confirm popups for safe read-only actions (search, filter, view, tab switch).
3. **Reference Screen:** Match the shell and visual hierarchy of `prototypes/4.1.1-01-withdraw.html` when converting legacy PDFs, screenshots, or Figma frames into new interactive HTML prototypes.

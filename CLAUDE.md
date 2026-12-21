# Claude Code Design System Rules (CLAUDE.md)

This repository contains the **KBank Branch Banking Design System Contract Pack** (Unified `Smart Front` + `PD Teller`).

## Mandatory Pre-Flight Before Any UI Generation
1. Read [`DESIGN_SYSTEM_CONTRACT.md`](./DESIGN_SYSTEM_CONTRACT.md) completely before generating or editing UI.
2. Reuse [`tokens.css`](./tokens.css), [`components.css`](./components.css), and [`fonts/`](./fonts/) (`KuriousLoopedCond-*`).
3. Use [`prototypes/00-unified-branch-shell.html`](./prototypes/00-unified-branch-shell.html) and [`prototypes/4.1.1-01-withdraw.html`](./prototypes/4.1.1-01-withdraw.html) as working reference code for layout, interaction states, and numeric formatting.

## Locked UI Rules (Never Violate)
- **Devices:** Desktop (`1440px` / `1280px`) and Tablet (`768px`, collapsed `72px` sidebar rail) ONLY — no mobile viewports.
- **Font:** `"Kurious Looped Cond"` weights `300`, `400`, `500`, `600` only (no `700`). Monetary numbers use `tabular-nums` + right alignment + auto `.00` on blur/Enter.
- **Spacing Scale:** Strictly `4, 8, 16, 24, 32, 48` px (`--spacing-*`). Never use `10, 12, 18, 20, 28` px.
- **Chrome Shadows ("First on Top"):** Borderless `.sidebar` (`box-shadow: var(--shadow-lg)`, `z-index: 20`) and borderless `.tabs-bar` (`box-shadow: var(--shadow-md)`, `z-index: 10`). `.section-card` uses `border: none`, `border-radius: 24px`, `box-shadow: var(--shadow-xs)`.
- **Navigation Patterns:** Use `.channel-choice-grid` / `.channel-choice-card` (`ChannelCard`, `16px` radius) above `.section-card` for transaction channels — do not stack pill bars under `.tabs-bar`. Use `.stepper-bar` (`FlowStepper`) with vector `16×16` ChevronRight and vector SVG `CheckCircle` (never Unicode `✓`), keeping Step 4 locked until Posted and Steps 1–3 locked after Post.
- **Badges & Tables:** `StatusBadge` has 3 variants only (`badge-success`, `badge-warning`, `badge-danger`). `Table` headers use `--color-bg-kbank` with `--color-text-inverse` (`#FFFFFF`).

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

GATE10 협찬관리 (sponsorship management) — a mobile-first PWA for a Korean fashion showroom to track celebrity product loans ("pickups"), returns, and inventory. The entire application is a **single self-contained file: `index.html`**. There is no build system, no package manager, no dependencies, no linter, and no test suite.

## Development

- **Run:** Open `index.html` directly in a browser, or serve it statically (e.g. `python3 -m http.server`). PWA install banners and camera capture behave most realistically on a mobile device or in mobile-emulation mode (viewport is capped at 430px width).
- **Verify changes:** Manual testing in the browser is the only verification. Check all four nav tabs (홈/사진등록/리스트/재고) after any change, since they share state.
- **Deploy:** The file is served as-is (it was renamed from `gate10_6.html` to `index.html` so static hosts pick it up as the entry point). Keep everything inline — do not split out CSS/JS files or add external dependencies beyond the existing Google Fonts link.

## Architecture

Everything lives in `index.html` in this order: CSS (design tokens + component styles), an inline `<script>` in `<head>` that generates the PWA manifest as a Blob URL, the DOM (app shell), the main app `<script>`, and a final `<script>` for PWA install-prompt handling.

### State (in-memory only — nothing persists)

- `INVENTORY` — a constant object keyed by brand (`DAPHNE.LAB`, `CRANK`), each holding items with `code` (품번, e.g. `DP46`), name, color, size, and `total` quantity. Available stock is never stored; it is derived as `total - getOutQty(code)` by counting active pickups with a matching code.
- `pickups` — an array of loan records (`status` is `'out'` or `'returned'`), seeded with sample data. `savePickup()` appends, `confirmReturn()` flips status. **There is no localStorage or backend — a page reload resets all data.** Keep this in mind before assuming a persistence bug.

### UI pattern

- SPA-style tab navigation: `.section` divs toggled by `showSection(id, btn)`, which also re-renders the target section. All rendering is string-built `innerHTML` (`renderHome`, `renderList`, `renderInventory`, `pickupCardHTML`), with inline `onclick` handlers.
- Shared UI primitives: `showToast(msg, isError)` for feedback, the `#returnModal` bottom-sheet for return confirmation, CSS custom properties in `:root` for the dark theme (accent `--accent: #ff2d55`; status colors green/orange/blue map to returned/due-soon/info).

### AI photo analysis flow (사진등록 tab)

`handlePhoto` → `analyzePhoto(base64)` sends the image plus a serialized inventory list directly to `https://api.anthropic.com/v1/messages` from the browser, prompting for JSON-only output. Two recognized photo types: KakaoTalk chat captures (extracts celebrity/manager/phone/schedule/return date into the form) and product photos (returns up to 3 inventory candidates rendered by `showCandidates`, selected via `selectCandidate`). On any failure it falls back to showing the manual entry form — preserve that fallback path when modifying this flow. Note the fetch sends no API key header, so the call fails outside an environment that injects auth; the catch branch is the de facto normal path there.

## Conventions

- All user-facing text is Korean; keep new UI strings in Korean.
- Dates are handled as strings (`YYYY-MM-DD` for pickup dates, but free-form Korean like `"17일"` for return dates — `stat-due` parses these with `parseInt`).
- Fonts: 'Bebas Neue' for numbers/codes/titles, 'Noto Sans KR' for body text.

# Maharo Solutions — Design Tokens

Source of truth for every color, type, and spacing value used across the ERP app, generated PDFs, and marketing materials. Values here should be copy-pasted, not eyeballed — that's the entire point of a token sheet.

## ⚠ Logo color drift found during audit

Two navy values exist in the wild:

| File | Navy sampled | Notes |
|---|---|---|
| `MaharoLogo (3).png` (Downloads) | `#274C7B` (exact, sampled across 1000s of px) | Matches your confirmed value exactly. Treat as canonical. |
| `logo.png` (shipped in the ERP repo, used by `main_app.py` and every PDF `pdf_generator.py` generates) | `#234068` | Darker, slightly teal-shifted. Off-brand. |

Charcoal matched cleanly in both: `#46494D` vs `#45464A` (rounding-level difference, effectively identical).

**Recommendation:** replace the app's `logo.png` with the canonical-color source before shipping this design system, so the desktop app and every quote/PO/invoice PDF render the correct navy. I have not done this yet — it's a live, business-facing asset (appears in the main menu window and on every generated customer/vendor-facing document), so it should be a deliberate swap, not a silent one. Say the word and I'll do it.

All tokens below use the **canonical** `#274C7B` / `#46494D`, not what's currently in the repo.

## Color

### Brand

| Token | Hex | Usage |
|---|---|---|
| `color.navy.900` | `#1D3A5F` | Pressed/active button state, darkest accents |
| `color.navy.700` (**primary**) | `#274C7B` | Primary buttons, header bars, PDF header rule, active nav state, links |
| `color.navy.500` | `#3E6EA5` | Hover states, secondary accents, chart series |
| `color.navy.100` | `#E7EDF4` | Selected-row tint, info banners, version-tag chip background |
| `color.navy.50` | `#F2F5F9` | Subtle hover background on rows/buttons |
| `color.charcoal.900` (**text primary**) | `#46494D` | Body text, wordmark, primary icon color |

### Neutrals

| Token | Hex | Usage |
|---|---|---|
| `color.gray.600` | `#6B6E73` | Secondary/meta text, placeholder text, disabled labels |
| `color.gray.300` | `#D5D7DA` | Borders, table gridlines, dividers |
| `color.gray.100` | `#F4F5F6` | Zebra-stripe table rows, card/panel backgrounds |
| `color.white` | `#FFFFFF` | Page/window background, primary button text |

### Semantic (status badges)

Every module's status vocabulary maps onto four semantic buckets, not one color per literal string — this keeps 15+ distinct status strings visually consistent instead of arbitrary.

| Semantic | Text | Background | Statuses it covers |
|---|---|---|---|
| **Neutral / Draft** | `#6B6E73` | `#F4F5F6` | Draft, Pending |
| **In Progress** | `#96690A` | `#FDF3DC` | Sent, Processing, In Transit, Partially Received, Partially Paid |
| **Complete / Positive** | `#2E7D46` | `#E7F4EC` | Accepted, Completed, Delivered, Received, Paid |
| **Cancelled / Negative** | `#C0392B` | `#FBEAE8` | Rejected, Cancelled, Voided, Overdue |
| **Version tag** (Quote A–H) | `#274C7B` | `#E7EDF4` | Not a severity — a revision marker, always brand navy regardless of letter |

Full status inventory this was built from (from the actual `addItems()` calls in each module):

- Quotes: Draft, Sent, Accepted, Rejected, Voided — plus Version A–H
- Orders: Open, Processing, Completed, Cancelled
- Invoices: Unpaid, Partially Paid, Paid, Overdue, Voided
- Purchases: Pending, Partially Received, Received, Cancelled
- Shipments: Pending, In Transit, Delivered, Cancelled

## Typography

Three different rendering contexts, three font choices — deliberately not unified, because each has a different constraint:

| Context | Font | Why |
|---|---|---|
| PyQt5 desktop app | **Segoe UI** | Windows' native system font. Free, always present, zero embedding/licensing concerns, matches the OS chrome the rest of the user's desktop uses. |
| Reportlab PDFs | **Helvetica / Helvetica-Bold** | Already used throughout `pdf_generator.py`. Built into reportlab — no font embedding required, renders identically on every machine that opens the PDF. Don't change this; it's already correct and already reads as "enterprise ERP" (the code's own comments reference Oracle/SAP-style POs as the model). |
| Marketing (decks, one-pagers, website) | **Inter**, falling back to `system-ui, "Segoe UI", Arial, sans-serif` | Free (SIL license), geometrically close to Segoe UI so a viewer flipping between a slide deck and the app doesn't feel a mismatch, and it's the de facto standard for clean B2B/industrial marketing decks. |

### Scale — PyQt5 app

| Token | Size | Weight | Usage |
|---|---|---|---|
| `type.app.title` | 20px | Bold | Main menu window title |
| `type.app.heading` | 15px | Bold | Section/dialog headers |
| `type.app.body` | 13px | Regular | Table cells, form fields, buttons |
| `type.app.meta` | 11px | Regular | User label, timestamps, helper/warning notes |

### Scale — PDF documents

| Token | Size | Weight | Usage |
|---|---|---|---|
| `type.pdf.doctitle` | 15pt | Bold | "Purchase Order" / "Invoice" / "Quote" title |
| `type.pdf.company` | 11pt | Bold | Company name under logo |
| `type.pdf.tableheader` | 8.5pt | Bold | Table column headers |
| `type.pdf.body` | 8.5–9pt | Regular | Table cells, address blocks |
| `type.pdf.footer` | 7.5pt | Regular | Terms & conditions strip |

### Scale — Marketing

| Token | Size (web px) | Weight | Usage |
|---|---|---|---|
| `type.mkt.display` | 40–56px | Bold/700 | Deck cover, hero headline |
| `type.mkt.h1` | 28–32px | Semibold/600 | Slide titles, section headers |
| `type.mkt.h2` | 20px | Semibold/600 | Sub-sections, one-pager headers |
| `type.mkt.body` | 15–16px | Regular | Body copy |
| `type.mkt.caption` | 12px | Regular | Footnotes, source citations |

## Spacing scale

4px base unit — same scale reused across QSS padding/margins and marketing layout so "space" means the same thing everywhere.

| Token | Value | Typical use |
|---|---|---|
| `space.1` | 4px | Icon-to-text gap |
| `space.2` | 8px | Tight control padding |
| `space.3` | 12px | Default button/field padding |
| `space.4` | 16px | Card/section padding, form row gap |
| `space.6` | 24px | Module section spacing |
| `space.8` | 32px | Page/window margins, deck slide margins |
| `space.12` | 48px | Deck section breaks |
| `space.16` | 64px | Hero/cover spacing |

## Shape

| Token | Value | Usage |
|---|---|---|
| `radius.sm` | 4px | Buttons, input fields, status badges, cards |
| `radius.none` | 0px | Tables (kept square — matches the enterprise-ERP look already in the PDFs) |

Machine-readable copy of the color/spacing values: [`tokens.json`](./tokens.json).

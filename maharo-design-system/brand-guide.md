# Maharo Solutions — Brand Guide

Maharo Solutions LLC is a Texas-based industrial equipment distributor (Class A/pressure relief valves, rotary valves, silo tops, and related process equipment, sold to industrial/manufacturing buyers). This guide exists so anything bearing the Maharo name — the ERP app, a generated quote PDF, a sales deck, the Shopify store — reads as one company, not four separate ones built at different times by different tools.

This is the first time these decisions have been written down; nothing here overrides an existing documented standard, because none existed. Everything below was derived from the actual logo file and the current codebase, not invented from scratch — see the audit notes at the end of each section for what that means in practice.

## Logo

The mark: a navy "M" (doubling as the peak of an industrial silo/roofline) over a smaller charcoal bowtie/valve icon, with the "MAHARO SOLUTIONS" wordmark in charcoal below.

**Clear space:** leave space equal to the height of the M mark on all four sides — nothing else (text, other logos, a page edge) should sit closer than that.

**Minimum size:** 1 inch / 96px wide with the full lockup (mark + wordmark). Below that, drop to the M-mark alone rather than shrinking the wordmark into illegibility.

**Backgrounds:**
- White or light gray (`color.gray.100` or lighter): use the full-color logo as-is.
- Navy, charcoal, or photographic backgrounds: use the reversed/white logo variant (`White Maharo Logo.png`). Never place the standard full-color logo on a dark background — the navy M loses all contrast.

**Don't:**
- Recolor the mark to anything other than brand navy/charcoal or the all-white reversed version.
- Stretch, skew, rotate, or add drop shadows/strokes/glows.
- Place the logo over busy photography without a solid or darkened backing panel behind it.
- Separate the M mark from the wordmark and present the M alone as a "logo" in customer-facing material — the M alone is only OK as a favicon/app-icon-scale mark.

**Audit note:** the logo file actually shipped in the ERP app (`logo.png`, used in the main menu window and baked into every generated PDF via `pdf_generator.py`) is a different export than the canonical source, and its navy is measurably off — `#234068` instead of the confirmed `#274C7B`. Every hex value and QSS/PDF change in this design system uses the *canonical* `#274C7B`, not what the app currently displays. Swapping the shipped `logo.png` for the correct-color source (`MaharoLogo (3).png`, currently sitting in Downloads) is the one remaining step to make the live app match this guide exactly — not done automatically since it's a live, customer-facing asset change. See `tokens.md` for the full pixel-sampling comparison.

## Color

| | Hex | Role |
|---|---|---|
| **Navy** | `#274C7B` | Primary brand color. Logo, primary buttons/CTAs, headers, links, accents. Use deliberately, not as a wash — see the 60/30/10 rule in `marketing-guidelines.md`. |
| **Charcoal** | `#46494D` | Secondary brand color / primary text color. Wordmark, body copy, icons. |
| Gray (600/300/100) | `#6B6E73` / `#D5D7DA` / `#F4F5F6` | Supporting neutrals: secondary text, borders/gridlines, backgrounds/zebra-stripes. |
| White | `#FFFFFF` | Base background. |

Four semantic colors exist *only* for operational status indicators inside the ERP (quote/order/invoice/shipment states) — green (complete), amber (in progress), red (cancelled/overdue), gray (draft/pending). These are functional UI signals, not brand colors, and shouldn't appear in marketing material. Full palette with every derived tint/shade: `tokens.md`.

## Typography

- **App (PyQt5 desktop):** Segoe UI — Windows' native system font.
- **Generated PDFs (quotes, orders, invoices, POs, shipments):** Helvetica/Helvetica-Bold — already what `pdf_generator.py` used before this project, kept deliberately since it's what gives the documents their existing "enterprise ERP" feel and requires no font embedding.
- **Marketing (decks, one-pagers, website):** Inter, falling back to `system-ui, "Segoe UI", Arial, sans-serif`.

None of these three should bleed into each other's context (no Inter in the PDFs, no Helvetica in the app UI) — full rationale and size scales in `tokens.md`.

## Voice & tone

Maharo sells process/industrial equipment (valves, silo components, pressure-relief hardware) to technical buyers — plant engineers, procurement, maintenance leads. No existing marketing copy or style guide was found to pull from, so treat this section as a starting recommendation, not a transcription of something already decided:

- **Precise over persuasive.** Lead with spec, part number, lead time, and price — not adjectives. This audience is buying to solve an operational problem, not to be sold a lifestyle.
- **Direct, not stiff.** Plain, confident sentences. Avoid corporate filler ("leveraging synergies," "best-in-class") — it reads as padding to an engineer, not authority.
- **Confidence from accuracy, not superlatives.** "Rated for 150 PSI, ships from Farmers Branch in 3 days" earns more trust with this buyer than "the best valve on the market."
- **Consistent naming.** Always "Maharo Solutions LLC" in formal/legal contexts (documents, contracts, the website footer); "Maharo Solutions" or "Maharo" is fine in conversational marketing copy and internal tool labels (the ERP app already says "Maharo Industrial ERP," which is consistent with this).

## Where this shows up

| Surface | What was actually done |
|---|---|
| PyQt5 app | `docs/design-system/maharo.qss` — see `ui-components.md` |
| Generated PDFs | Recolored directly in `pdf_generator.py` — see `document-templates.md` |
| Decks / one-pagers / website | Guidance only (no code to change here) — see `marketing-guidelines.md` |
| Raw values | `tokens.md` / `tokens.json` |

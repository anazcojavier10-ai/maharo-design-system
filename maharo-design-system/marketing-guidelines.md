# Marketing Materials Guidelines

How to apply the same tokens from `tokens.md` to decks, one-pagers, and the website/Shopify store, so a prospect who sees a sales deck, then opens a PDF quote, then browses the Shopify store, doesn't feel like they've hit three different companies.

## Color usage — 60/30/10

- **60% white / `color.gray.100` (#F4F5F6)** — backgrounds, whitespace. Industrial B2B buyers read dense technical decks; don't compete with the product data for attention.
- **30% `color.charcoal.900` (#46494D)** — body text, secondary UI chrome, most icon/line work.
- **10% `color.navy.700` (#274C7B)** — the accent: section headers, key stats/callouts, CTA buttons, chart highlight series, the logo itself. If more than ~10% of a slide is navy, it's probably a title slide or a divider — that's fine, but a body slide that's mostly navy fill reads as trying too hard.

Never use the semantic status colors (green/amber/red from `tokens.md`) in marketing materials — those are reserved for the ERP's operational status badges (quote/order/invoice states) and would read as inconsistent if they showed up on a sales deck.

## Typography

Primary marketing font: **Inter** (falls back to `system-ui, "Segoe UI", Arial, sans-serif`). Use Inter Bold/Semibold for headlines and slide titles, Inter Regular for body copy — see `tokens.md`'s marketing type scale for exact sizes. Don't introduce a third typeface (a display/serif font, a script font) for "personality" — Maharo's positioning is technical/industrial-supply credibility, not a lifestyle brand, and font-mixing undercuts that.

## Layout

- Use the same 4px-based spacing scale as the app/PDF tokens (`space.*` in `tokens.md`) for margins between deck elements — e.g. 32px slide margins, 24px between a headline and its supporting bullets, 16px between bullet items.
- Keep corner radius at 4px (`radius.sm`) on any card/callout box in a deck or one-pager — same subtle, non-playful rounding as the app buttons and PDF tables. Avoid fully-rounded "pill" shapes; they read as consumer-app, not industrial-B2B.
- Tables in decks/one-pagers (e.g. a competitive comparison, a spec sheet) should mirror the PDF table style: navy header row, white text, `color.gray.100` zebra stripes. A prospect who's already seen a Maharo quote PDF will recognize the pattern.

## Logo usage in marketing

- Minimum clear space around the logo: equal to the height of the "M" mark on all sides.
- Minimum size: 1 inch wide in print, 120px wide on screen — below that the "MAHARO SOLUTIONS" wordmark stops being legible.
- On a white or light background: full-color logo (navy M, charcoal wordmark).
- On a dark or navy background: use a white/reversed version of the logo (a white variant already exists at `White Maharo Logo.png` in your asset folder) — never place the navy-on-charcoal full-color logo on a dark background, the navy mark disappears.
- Don't recolor, rotate, stretch, or add drop shadows/outlines to the logo. Don't place it over busy photography without a solid or heavily-darkened backing area.

## One-pagers / spec sheets

These are the closest marketing artifact to the PDF documents already in the system, so they should look like a sibling of a Maharo quote/PO: navy header bar with logo, charcoal body text, navy accent for section headers, same 4px table style for any spec/pricing table. Reuse `document-templates.md`'s header layout as the starting point rather than designing a new one from scratch.

## Website / Shopify store

The existing Shopify store (US/Texas, English-only, password-protected) should pull from the same token file for any custom theme CSS: navy (`#274C7B`) for primary buttons/links/nav accents, charcoal (`#46494D`) for body text, the same Inter/system-ui font stack. If/when the store's theme CSS is touched, treat `tokens.json` as the source of hex values rather than re-eyeballing them from a screenshot of the logo.

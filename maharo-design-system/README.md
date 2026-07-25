# Maharo Solutions Design System

Covers both the MaharoERP desktop app and Maharo Solutions marketing material (decks, one-pagers, website/Shopify), built from an audit of the actual codebase and logo files rather than designed from scratch.

**Start here:** [`brand-guide.md`](./brand-guide.md) — logo usage, color, typography, voice/tone.

| File | What it's for |
|---|---|
| [`brand-guide.md`](./brand-guide.md) | The written brand guide — logo, color, typography, voice/tone. |
| [`tokens.md`](./tokens.md) | Every exact color/type/spacing value, with rationale. Includes the logo color-drift finding. |
| [`tokens.json`](./tokens.json) | Machine-readable copy of the same values. |
| [`maharo.qss`](./maharo.qss) | The actual PyQt5 stylesheet — already wired into `main_app.py`. |
| [`ui-components.md`](./ui-components.md) | How to use the QSS in code: button variants, status badges, table styling, the app's window-per-module nav pattern. |
| [`document-templates.md`](./document-templates.md) | What changed in `pdf_generator.py` to brand every generated quote/order/invoice/PO/shipment PDF. |
| [`marketing-guidelines.md`](./marketing-guidelines.md) | How to apply the same tokens to decks, one-pagers, and the website. |

## What's actually live vs. what's a guide only

- **Live and verified:** `maharo.qss` loads at app startup (`main_app.py`), `main_app.py`'s own buttons/labels use the new variants, and `pdf_generator.py` generates every document type in brand navy/charcoal. Verified by rendering both a smoke-test widget tree and an actual sample quote PDF.
- **Documented, not yet applied:** the other 13 modules (Quotes, Orders, Invoices, Purchases, Shipments, Inventory, Customers, Suppliers, Products, Finance, Costing, Documents, Auth/Users) still use their original inline styling. `ui-components.md` shows exactly how to bring each one in line — intentionally left as a follow-up pass rather than one large multi-file rewrite.
- **Outstanding decision:** the `logo.png` shipped in the app and used in every PDF is off-brand-navy (`#234068` vs. the confirmed `#274C7B`) — see `tokens.md` for the pixel-level comparison. Not swapped automatically since it's a live, customer-facing asset.

## Frozen `.exe` builds

`MaharoERP.spec` now bundles `docs/design-system/maharo.qss` into the PyInstaller build. Rebuild the `.exe` the same way you already do after any code change for this to take effect in the packaged app.

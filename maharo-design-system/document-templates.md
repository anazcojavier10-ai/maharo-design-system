# Document Templates — Reportlab PDFs

`pdf_generator.py` generates every customer/vendor-facing PDF in the system: Quotes, Sales Orders, Invoices, Purchase Orders, Shipment/Packing Lists, and Financial Reports. All six share the same handful of building blocks (`_build_header`, `_build_footer`, `_build_items_table` / `_build_shipment_items_table`, `_build_totals_block`), which is why re-coloring those few functions re-brands every document type at once — this has already been applied directly to `pdf_generator.py`, not left as a separate template file to copy in later.

## What changed

Brand color constants were added near the top of the file (keep these in sync with `tokens.md`/`tokens.json` — don't add new raw hex literals elsewhere in this module):

```python
BRAND_NAVY = colors.HexColor("#274C7B")
BRAND_NAVY_TINT = colors.HexColor("#E7EDF4")
BRAND_CHARCOAL = colors.HexColor("#46494D")
BRAND_GRAY_TEXT = colors.HexColor("#6B6E73")
BRAND_GRAY_BG = colors.HexColor("#F4F5F6")
```

| Element | Before | After |
|---|---|---|
| Document title ("Quote", "Invoice", "Purchase Order"...) | Default black | `BRAND_NAVY` |
| Company name under logo | Default black | `BRAND_CHARCOAL` |
| Info box label column (Doc #, Revision, Date...) background | `#eeeeee` flat gray | `BRAND_NAVY_TINT` |
| Contact strip header background (PO's Payment/Freight Terms row) | `#eeeeee` flat gray | `BRAND_NAVY_TINT` |
| Items table header row background | `#1a1a1a` near-black | `BRAND_NAVY` |
| Items table zebra-stripe rows | `#f5f5f5` | `BRAND_GRAY_BG` |
| Footer / terms & conditions text color | `colors.grey` | `BRAND_GRAY_TEXT` |
| Page number (bottom-right of every page) | `colors.grey` | `BRAND_GRAY_TEXT` |
| Table gridlines | `colors.grey` | unchanged — gridlines stay a neutral technical gray on purpose, not a brand color decision |

Verified by generating a real quote PDF end-to-end and rendering it to an image — the navy header bar, navy-tinted info box, and navy document title all render correctly. See the header/logo layout note below for the one thing this exposed.

## Header / footer / logo layout (unchanged structure, now on-brand)

Every document's header is built by `_build_header()`: logo + company name on the left, document title + info box (Doc #, Revision, Date, etc.) on the right — this is the existing "Oracle/SAP-style PO" layout the code was already modeled on, just recolored. Every document's footer is the standard terms & conditions strip plus a page number, unchanged in position, now in the brand gray instead of generic gray.

**Logo color drift, visible in the rendered PDF:** the `logo.png` placed in the header is the same off-brand-navy file described in `tokens.md` (`#234068` vs. the canonical `#274C7B`). Once you render a PDF you can see the logo's blue sits slightly darker/more teal than the new navy table headers right next to it. Swapping `logo.png` for the canonical-color source (`MaharoLogo (3).png` in your Downloads) would fix this in the header of every future PDF and in the app's main menu window simultaneously, since both read the same file. Flagging for your decision rather than doing it unasked.

## Regenerating a sample PDF to check any future change

```python
import datetime
import pdf_generator as pg

customer = {'company_name': 'Acme Industrial Supply', 'contact_name': 'Jane Doe',
            'phone': '555-1234', 'email': 'jane@acme.com', 'address': '100 Test Ave',
            'city': 'Dallas', 'state': 'TX', 'zip_code': '75201'}
items = [('Emerson', 'EM-1000', 2, 150.00, 24.75)]
pg.generate_quote_pdf(9999, customer, datetime.date.today(),
                       datetime.date.today() + datetime.timedelta(days=30),
                       items, subtotal=300.00, tax_rate=0.0825, tax_amount=24.75,
                       version='A', created_by_name='Test User')
```

Drops a PDF into the Downloads folder (same place the real app saves generated documents) — open it directly to eyeball any future color/layout tweak.

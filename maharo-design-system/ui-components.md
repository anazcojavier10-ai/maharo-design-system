# PyQt5 UI Component Guide

How to actually use `maharo.qss` inside the existing MaharoERP modules. This is a style guide for future edits, not a rewrite of the 14 modules — none of them have been touched yet. Applying it module-by-module (Quotes, Orders, Invoices, Purchases, Shipments, Inventory, Customers, Suppliers, Products, Finance, Costing, Documents, Dashboard, Auth/Users) is a follow-up pass once you're happy with the direction.

## Loading the stylesheet

Already wired into `main_app.py`:

```python
def load_stylesheet(app):
    qss_path = os.path.join(get_base_path(), "docs", "design-system", "maharo.qss")
    if os.path.exists(qss_path):
        with open(qss_path, "r", encoding="utf-8") as f:
            app.setStyleSheet(f.read())
```

Called once, right after `QApplication(sys.argv)` is created. Because it's a global `app.setStyleSheet`, every widget in every module picks it up automatically for the base styles (buttons, tables, form fields) with zero per-module changes. The only per-module work is opting individual labels into the **role** and **status** variants described below.

Frozen `.exe` builds need `docs/design-system/maharo.qss` added to `MaharoERP.spec`'s `datas` (already done) and a PyInstaller rebuild — same as any other asset change, per the existing rebuild workflow.

## Buttons

Three variants, selected with the `variant` property:

```python
# Primary action (default — no property needed)
save_button = QPushButton("Save Changes")

# Secondary / less prominent action
cancel_button = QPushButton("Cancel")
cancel_button.setProperty("variant", "secondary")

# Main-menu module launcher (left-aligned, flat) — this is what
# main_app.py's MainMenu buttons should use instead of their current
# inline setStyleSheet() call
btn = QPushButton("📈 Dashboard")
btn.setProperty("variant", "nav")
```

Rule of thumb: one primary button per screen/dialog (the action that actually commits data — Save, Post, Send). Everything else — Cancel, Close, Change Status — is `secondary`.

## Status badges

Every module currently prints status as plain table/label text (e.g. `quotes_module.py`'s status column, `invoices_module.py`'s `Unpaid/Paid/Overdue`). Wrap it in a `QLabel` with a `status` property instead of a bare string, and it picks up the semantic color from `tokens.md`:

```python
from PyQt5.QtWidgets import QLabel

STATUS_MAP = {
    # Quotes
    "Draft": "draft", "Sent": "inprogress", "Accepted": "complete",
    "Rejected": "cancelled", "Voided": "cancelled",
    # Orders
    "Open": "draft", "Processing": "inprogress", "Completed": "complete", "Cancelled": "cancelled",
    # Invoices
    "Unpaid": "draft", "Partially Paid": "inprogress", "Paid": "complete", "Overdue": "cancelled",
    # Purchases
    "Pending": "draft", "Partially Received": "inprogress", "Received": "complete",
    # Shipments
    "In Transit": "inprogress", "Delivered": "complete",
}

def status_badge(text: str) -> QLabel:
    lbl = QLabel(text)
    lbl.setProperty("status", STATUS_MAP.get(text, "draft"))
    return lbl
```

Quote version tags (A–H) get their own always-navy treatment regardless of letter — they're a revision marker, not a severity:

```python
version_lbl = QLabel(f"Version {row.Version}")
version_lbl.setProperty("status", "version")
```

**If a status label is set *after* the widget is already shown** (e.g. updating a table cell's badge on refresh), Qt won't re-evaluate the QSS selector automatically — force it:

```python
lbl.setProperty("status", new_status)
lbl.style().unpolish(lbl)
lbl.style().polish(lbl)
```

For `QTableWidget` cells specifically, since `QTableWidgetItem` isn't a real widget and can't take QSS properties, use `setCellWidget(row, col, status_badge(text))` instead of `setItem()` for the status column.

## Tables

No changes needed to any module's table setup code — `QTableWidget`/`QTableView` styling is global via the QSS. Two things worth turning on where they're currently off, since the stylesheet's zebra-striping only activates with it:

```python
self.table.setAlternatingRowColors(True)
```

None of the current modules (Quotes, Orders, Costing, Dashboard, Auth) call this yet — it's a one-line addition per table.

## Text roles

Section headers, window titles, and secondary/gray helper text should use the `role` property instead of ad-hoc inline `setStyleSheet()` calls (which is what `main_app.py`, `purchases_module.py`, and `dashboard_module.py` currently do):

```python
title = QLabel("Maharo Industrial ERP")
title.setProperty("role", "title")

user_label = QLabel(f"Logged in as {current_user.display_name()}")
user_label.setProperty("role", "meta")
```

## Navigation pattern

Worth naming explicitly: MaharoERP doesn't have a sidebar. `main_app.py`'s `MainMenu` is a single launcher window with one button per module, and each module opens as its **own independent top-level `QWidget` window** (`window.show()`, tracked in `self.open_windows`). There's no docked nav rail, no tabbed MDI, no breadcrumb.

That's a legitimate pattern for a 14-module back-office tool used by a small team — don't introduce a sidebar/shell restructure as part of this design system pass, it'd be a much bigger architectural change than a visual one. The `nav` button variant above is styled for this exact "flat list of launchers" pattern, not for a persistent sidebar.

## Forms

`QFormLayout` usage across modules (`auth_module.py`, `purchases_module.py`, etc.) needs no code changes — `QLineEdit`/`QComboBox`/`QDateEdit`/spin boxes all pick up the shared field styling (border, focus ring in brand navy, disabled state) automatically.

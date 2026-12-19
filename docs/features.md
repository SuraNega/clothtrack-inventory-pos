# Features

ClothTrack has seven screens. What each user sees depends on their role.

| Screen | Owner | Cashier | Sales |
|---|:---:|:---:|:---:|
| Dashboard | ✔ | ✔ | |
| POS Checkout (sell and refund) | ✔ | ✔ | ✔ |
| Inventory Catalog | ✔ | ✔ | ✔ |
| My Sales (personal report) | | | ✔ |
| Reports & Charts | ✔ | ✔ | |
| Staff Management | ✔ | | |
| Low Stock Warnings | ✔ | ✔ | ✔ |

The API enforces the same rules: every protected route checks the user's role, not only the menu.

## Dashboard

![Dashboard](../assets/screenshots/owner-dashboard.png)

- Today's sales total, items sold, units left in stock and open low-stock alerts.
- A list of products sold today.
- The dashboard refreshes by itself when stock changes elsewhere in the app, through a browser event (`inventory-changed`).

## POS Checkout

![POS checkout](../assets/screenshots/pos-checkout.png)

**Sell mode**
- Scan a product's QR label with the device camera, or type the SKU (for example `CLT-12`).
- A cart lets staff change quantities and set a lower line price. Discounted lines are marked and the total discount is shown.
- Checkout runs in one database transaction:
  1. Create the sale with a unique sale code.
  2. Lock each product row and check that there is enough stock.
  3. Save the sale lines, lower the stock and write a `sale` stock movement.
  4. After the commit, check the low-stock threshold for each product sold.

**Refund mode**
- Pick the original sale for a product, then enter quantity, reason (wrong size, defective, changed mind, other), item condition and refund type (cash, store credit, exchange).
- The API rejects a refund larger than what is left to refund on that sale line. The refund amount comes from the price actually paid.
- Items returned as *resellable* go back into stock. *Damaged* or *missing tags* items are logged but not restocked.

## Inventory Catalog

- Products have name, category, supplier, size, color, price, quantity, low-stock threshold and an optional photo. The photo is resized and compressed in the browser before upload.
- SKUs are created automatically in the form `CLT-N`. A number freed by a deleted product is reused.
- Stock adjustments (positive or negative) are each saved to the audit log.
- **Safe product removal**
  - Product with stock left: the owner chooses to *write off* the stock or *transfer* it to a new replacement product.
  - Product with sales or stock history: hidden from the catalog (soft delete), so reports stay correct.
  - Product with no history: deleted permanently.
- **QR labels**
  - The server makes a QR PNG from the SKU and records each print (copies, method, user) in `qr_print_log`.
  - Labels print over **Web Bluetooth** to a 58 mm thermal printer, or through the browser's print dialog using a 58 mm tag layout.
  - Over Bluetooth the printer draws the QR code itself, so only the SKU text is sent. Product name and SKU are drawn as an image, so non-Latin text such as Amharic prints correctly.
  - The last paired printer is remembered, so the next print is one click.

## Low Stock Warnings

- When a product's quantity reaches its threshold, the system opens an alert. Only one open alert is kept per product.
- The alert closes by itself when stock goes back above the threshold. Owners and cashiers can also close it by hand.
- The menu shows a badge with the number of open alerts.

## Reports & Charts

![Reports](../assets/screenshots/reports-analytics.png)

- Date range presets plus a custom start and end date.
- Net revenue (gross minus refunds), number of sales, and stock value at selling price.
- Charts: sales revenue trend, stock value by category, top-selling products, and sales breakdown.
- Sales by employee (owner only), daily staff activity, stock movement history and returns summary.
- **Export PDF Report** uses the browser's print-to-PDF.

## My Sales (sales role)

- Sales staff see only their own sales, items and totals for a chosen date range.

## Staff Management (owner only)

- Create, edit, deactivate and delete staff accounts. Assign the owner, cashier or sales role.
- Reset a staff member's password.
- Passwords are hashed with bcrypt. Login returns a JWT, and every request checks that the account is still active.

## Language

- A **Translate** toggle in the sidebar switches the interface to Amharic using the Google Translate website widget. The choice is saved in the browser.
- Prices are shown in Ethiopian Birr (`Br`).

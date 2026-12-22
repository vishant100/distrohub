# DistroHub – Local Shop Distribution Manager

A lightweight, responsive **Progressive Web App (PWA)** for wholesale distributors to manage products, local retail shops, orders, deliveries, invoices, payments, and sales analytics directly in the browser — with zero backend setup required.

---

## Features

- **Dashboard**
  - At-a-glance KPI cards: Total Products, Registered Shops, Total Orders, Distributed count, Today's Sales, and Pending Payments
  - Monthly sales bar chart (Chart.js), low-stock product list, recent orders table, and recent activity feed
- **Products & Categories**
  - Add, edit, and delete products with SKU uniqueness check, purchase/selling price, stock level, minimum stock alert threshold, description, and resized image upload
  - Manage custom product categories and filter products by category
- **Shops**
  - Add, edit, and delete retail shops with owner details, 10-digit mobile/WhatsApp validation, address, area, and registration date
  - View shop order history and pending balance
- **Orders**
  - Multi-item order builder with live subtotal, discount (%), delivery charges, and grand total calculation
  - Automatic stock validation and deduction on order confirmation
  - Status tracking (`Pending`, `Processing`, `Shipped`, `Delivered`, `Cancelled`) with automatic stock restoration on cancellation or deletion
- **Distribution**
  - Assign delivery staff, contact numbers, and delivery dates
  - Track statuses (`Pending`, `Assigned`, `Out for Delivery`, `Delivered`, `Failed`) synced with order status
- **Billing & Invoices**
  - Printable/Save-as-PDF invoice view (`INV-*`) with itemized breakdown, discount, delivery charge, paid amount, and balance due
- **Payments**
  - Record full or partial payments (`Cash`, `UPI`, `Online`) against open balances
  - Shop-wise billed/paid/pending summary and full payment history
- **Reports & Analytics**
  - Toggleable **Daily**, **Weekly**, and **Monthly** sales line chart
  - Product-wise sales doughnut chart, shop-wise sales bar chart, distribution counts, pending payments report, and stock valuation report
- **UI & PWA Experience**
  - Global search across products, shops, and orders, plus per-table search and pagination
  - Low-stock notification bell, light/dark mode toggle, editable user profile, and toast notifications
  - Installable PWA (`manifest.json` + icons) with offline app-shell caching via Service Worker (`sw.js`)
  - Responsive mobile drawer navigation with notched-screen safe-area padding

---

## Demo Login

The login screen is a client-side demo gate pre-filled with:

- **Email:** `admin@distrohub.com`
- **Password:** `admin123`

*(Accepts any valid email address and a password of 4+ characters.)*

---

## Tech Stack

- **Core:** HTML5, CSS3, Vanilla JavaScript (ES6+)
- **Storage:** Browser `localStorage` (`distrohub_db_v1`) seeded with sample products, shops, orders, payments, and deliveries
- **Charts & UI Assets:** [Chart.js 4.4.1](https://www.chartjs.org/), [Font Awesome 6.5.1](https://fontawesome.com/), [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans)
- **PWA:** Web App Manifest (`manifest.json`) & Service Worker (`sw.js`)

---

## Project Structure

```text
distrohub/
├── index.html             # App shell, login modal, layout, service worker registration
├── style.css              # Theme tokens (light/dark), responsive layout, print invoice styles
├── script.js              # Data layer, LocalStorage persistence, views, charts, actions
├── manifest.json          # PWA manifest
├── sw.js                  # Offline cache-first service worker
├── apple-touch-icon.png   # 180×180 iOS home screen icon
├── icon-192.png           # 192×192 PWA icon
├── icon-512.png           # 512×512 PWA icon
├── icon-maskable-512.png  # 512×512 maskable PWA icon
└── README.md              # Project documentation
```

---

## Run Locally

Because DistroHub uses a Service Worker (`sw.js`), serve it over HTTP/HTTPS (not `file://`):

```bash
python -m http.server 8080
```

Then open [http://localhost:8080](http://localhost:8080) in your browser. You can also use **VS Code Live Server** or host it directly with **GitHub Pages** (`Settings → Pages → Deploy from main branch / root`).

---

## Notes

- All data is stored locally in the browser via `localStorage`. Clearing browser storage resets the app to its seeded demo data.
- To force connected PWA clients to refresh cached files after making edits, bump `CACHE` in `sw.js`.
- Authentication is for demo purposes only and is not backed by a server.
- To download an invoice as a PDF, click **Print** or **Download PDF** and choose **Save as PDF** in the browser print dialog.

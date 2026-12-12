# BONTE POS

A Point-of-Sale web application for **BONTE Ice Cream Shop** at Torres Farm Hotel and Resort.
Staff take orders and payments, administrators manage products, stock, users and reports, and everything is saved in a MySQL database.

See [Deployment](DEPLOYMENT.md) for the Phase 10 migration, production setup, and backup procedures. The acceptance checklist covers printer and tablet checks before real use.

---

## 1. What it does

| Area | Administrator | Cashier |
|---|---|---|
| Dashboard (sales today, charts, best sellers, stock alerts) | Yes | No |
| Point of Sale (cart, cash / GCash / Maya, receipts) | Yes | Yes |
| Products and categories (add, edit, images, archive) | Yes | No |
| Inventory (restock, adjustments, history) | Yes | No |
| Transactions (search, filter, duplicate receipts, CSV) | All transactions | Own transactions only |
| Reports and Analytics (KPIs, charts, sales and inventory reports, CSV, PDF, print) | Yes | No |
| Users (add, edit, reset password, deactivate, activity) | Yes | No |
| Shop settings and receipt text | Yes | No |
| My profile and change password | Yes | Yes |

**Tech stack:** React + Vite + Tailwind CSS (frontend) · Node.js + Express (REST API) · MySQL via XAMPP (database) · JWT login · bcrypt password hashing.

---

## 2. What you need

- **Windows PC** (macOS/Linux also work; the steps are the same except the `.bat` launcher).
- **Node.js 22.12 or newer** (use a supported LTS release): https://nodejs.org
- **XAMPP** (for MySQL and phpMyAdmin): https://www.apachefriends.org
- A modern browser (Chrome or Edge recommended).
- Internet access for the first `npm install` (and for the Google Fonts; the app works offline with a fallback font afterwards).

---

## 3. First-time setup (step by step)

### Step 1: Start MySQL
1. Open the **XAMPP Control Panel**.
2. Click **Start** next to **MySQL**. (Also start **Apache**, which is only needed to open phpMyAdmin.)

### Step 2: Create the database
1. Open http://localhost/phpmyadmin in your browser.
2. Click the **Import** tab (top menu, with no database selected).
3. Click **Choose File** and select `database/bonte_pos_db.sql` from this project.
4. Scroll down and click **Import**. The script creates the base database and starter catalog.

For an existing database, run the migration in Step 3. The base import is for fresh installations.

### Step 3: Start the backend (API)
Open a terminal (Command Prompt) in the project folder:

```
cd backend
npm ci
npm run migrate
npm start
```

- Copy `backend/.env.example` to `backend/.env` if needed. Set `JWT_SECRET` to a private random value and configure the MySQL connection.
- Check it works: open http://localhost:5000/api/health. You should see `{"status":"ok","database":"connected"}`.
- For a fresh installation, set a unique `ADMIN_PASSWORD` of at least 12 characters, then run `npm run seed`. Remove the bootstrap password from the private configuration afterwards.

### Step 4: Start the frontend
Open a **second** terminal:

```
cd frontend
npm ci
npm run dev
```

Open **http://localhost:5173** in your browser.

### Step 5: Log in
Use the administrator account you created or your existing account. A new or reset account must choose a new password before using BONTE POS.

### Shortcut (Windows)
After installing both sets of dependencies and running the migration, double-click **`start-bonte.bat`**. It opens the backend and frontend windows and the browser. Start MySQL in XAMPP first.

---

## 4. First-day checklist for the owner

1. Log in as `admin` and set your own password.
2. **Settings:** enter the shop name, location, contact info, and the receipt header and footer. Check the live receipt preview.
3. **Categories and Products:** edit or replace the sample products. Add photos (JPG, PNG or WEBP, up to 2 MB). Set real prices, starting stock, and low-stock alert levels.
4. **Users:** create an account for each cashier (use "Generate password"). They must change the password at first login.
5. Log in as a cashier on the POS terminal and make a **test sale**, then print the receipt.
6. Delete or archive any test products you do not want.

---

## 5. Daily use

1. Start **MySQL** in XAMPP.
2. Run `start-bonte.bat` (or start the backend and frontend by hand as above).
3. Open http://localhost:5173 and log in.
4. At closing time, check **Dashboard** or **Reports → Daily sales**, then close the two black windows to stop the system.

**Cashier flow:** tap products → review the order → choose Cash / GCash / Maya → enter the amount paid (or the reference number for GCash/Maya) → **Confirm payment** → print the receipt.

**GCash and Maya:** the system records the payment method and the reference number you type, and marks the payment **Unverified**. It cannot contact GCash or Maya. Always confirm the money arrived in your own GCash/Maya app before handing over the order.

---

## 6. Using tablets or other devices on the same Wi-Fi

1. On the PC, find its IPv4 address (`ipconfig` in Command Prompt), for example `192.168.1.50`.
2. `backend/.env`: set `HOST=0.0.0.0` and `CLIENT_URL=http://localhost:5173,http://192.168.1.50:5173`
3. `frontend/.env`: set `VITE_API_URL=http://192.168.1.50:5000`
4. Restart the backend. Start the frontend with `npm run dev -- --host`.
5. Allow ports **5173** and **5000** in Windows Firewall (private networks only).
6. On the tablet, open `http://192.168.1.50:5173`.

Keep this on your private shop network. Do not expose these ports to the internet.

---

## 7. Printing receipts

The receipt page is laid out for an **80mm thermal printer**, and the Print button prints only the receipt.

In the browser print dialog:
- **Printer:** your receipt printer.
- **Paper size:** 80mm roll (or the closest your driver offers).
- **Margins:** None or Minimum. **Headers and footers:** off. **Scale:** 100%.

Optional, to skip the dialog on a dedicated POS terminal: start Chrome with the `--kiosk-printing` option; it prints straight to the default printer.

Reports print on normal paper (A4/Letter). To save a report as PDF, choose "Save as PDF" in the print dialog.

> The receipt layout has not been tested on a physical printer. If the width or margins look off, adjust the paper size and margins in the printer's driver settings first.

---

## 8. Backups (important)

Your sales data lives in MySQL. Back it up regularly:

1. phpMyAdmin → select `bonte_pos_db` → **Export** → Quick → **Export**. Keep the `.sql` file somewhere safe (USB drive, cloud storage).
2. Also copy the folder `backend/uploads/products` (the product photos).

To restore: import the `.sql` file again into an empty database.

---

## 9. Settings you can change (`backend/.env`)

| Setting | Meaning |
|---|---|
| `PORT` | API port (default 5000) |
| `CLIENT_URL` | Allowed website addresses, comma-separated (default `http://localhost:5173`) |
| `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` | MySQL connection |
| `JWT_SECRET` | Secret used to sign login tokens. Keep it long, random and private |
| `JWT_EXPIRES_IN` | How long a login lasts (default `8h`) |
| `ADMIN_USERNAME`, `ADMIN_PASSWORD` | Used only by `npm run seed` |

`frontend/.env` has one setting: `VITE_API_URL` (where the API is). Restart `npm run dev` after changing it.

---

## 9b. Recovering a lost admin password

Set `RESET_PASSWORD` privately, then run this in the `backend` folder.

```
npm run reset-password -- admin
```

Remove the temporary value after resetting. Existing sessions for the account are revoked. The user must choose a new password at the next login.

---

## 10. Project structure

```
bonte-pos/
  database/bonte_pos_db.sql        Tables, sample data, initial admin
  backend/
    server.js                      Starts the API
    config/database.js             MySQL connection pool
    controllers/                   Business logic (one file per module)
    routes/                        URL → controller, with validation and role checks
    middleware/                    Login check, roles, errors, login rate limit
    utils/                         Audit log, reports, CSV, uploads, dates
    scripts/                       seedAdmin.js, resetPassword.js
    uploads/products/              Product photos
    .env                           Settings (never share this file)
  frontend/
    src/pages/                     Login, Dashboard, POS, Products, Categories,
                                   Inventory, Transactions, Reports, Users, Settings
    src/components/                Sidebar, Navbar, DataTable, Modal, StatCard, Receipt…
    src/context/                   Auth, Settings, Toast
    src/services/                  api.js (Axios), download.js
  start-bonte.bat                  Windows launcher
```

### Database tables (`bonte_pos_db`)
`users` · `categories` · `products` · `inventory` · `inventory_logs` · `transactions` · `transaction_items` · `payments` · `settings` · `audit_logs`

- A category has many products; a product has one inventory row and many stock log entries.
- A transaction has many items and exactly one payment; each belongs to one cashier (user).
- Money columns are `DECIMAL(10,2)`.
- Sales history is permanent: products are **archived** and users **deactivated**, never deleted, and each sale item keeps a copy of the product name and price at the time of sale.

---

## 11. API overview

All endpoints start with `/api` and (except login and health) need a logged-in user. "Admin" means administrator only.

| Area | Endpoints |
|---|---|
| Auth | `POST /auth/login` · `POST /auth/logout` · `GET /auth/me` · `PUT /auth/profile` · `PUT /auth/change-password` |
| Users (admin) | `GET /users` · `GET /users/:id` · `GET /users/:id/activity` · `POST /users` · `PUT /users/:id` · `PUT /users/:id/reset-password` · `DELETE /users/:id` (deactivates) |
| Categories | `GET /categories` (all users) · `POST` / `PUT /:id` / `DELETE /:id` (admin) |
| Products | `GET /products` · `GET /products/:id` (all users; cashiers see sellable items only) · `POST` / `PUT /:id` / `DELETE /:id` (admin; delete = archive) |
| Inventory (admin) | `GET /inventory` · `GET /inventory/logs` · `POST /inventory/adjust` · `PUT /inventory/:productId/threshold` |
| Transactions | `POST /transactions` · `GET /transactions` · `GET /transactions/export` (CSV) · `GET /transactions/:id` · `GET /transactions/:id/receipt` (cashiers: own only) |
| Dashboard (admin) | `GET /dashboard/summary` · `/sales?period=daily\|weekly\|monthly` · `/top-products` · `/recent` |
| Reports (admin) | `GET /reports/analytics \| daily \| weekly \| monthly \| annual \| products \| best-sellers \| categories \| cashiers \| payment-methods \| inventory \| inventory-movements` (add `?format=csv` or `?format=pdf`); `GET /reports/options` |
| Settings | `GET /settings` (all users) · `PUT /settings` (admin) |
| Health | `GET /health` |

### Phase 9 reports

Open **Reports and Analytics**, select a report and filters, then click **Apply Filters**. **Reset Filters** returns to the analytics overview for the last 30 days. CSV, PDF, and printing use the applied filters and all report rows.

Sales filters support `date_from`, `date_to`, `product_id`, `category_id`, `method`, `cashier_id`, and product-name `search`. Product reports support `sort=quantity_desc|quantity_asc|revenue_desc|revenue_asc`. Date ranges include both selected dates and support up to ten years. The existing `annual` endpoint supplies yearly reports. Custom date reports use the daily endpoint with explicit dates.

Completed sales use saved transaction totals. Product and category filters select matching item revenue and count each matching transaction once. Historical unit prices come from saved items. Categories reflect the current product assignment. Today's and month-to-date KPI cards use the current Philippine date and the selected non-date filters. The schema supports completed and voided transactions.

Current inventory reports show a live stock snapshot and accept product, category, search, and `stock_status=ok|low|out` filters. Movement reports use the selected dates and support product, category, search, staff (`cashier_id`), and `movement_type=initial|sale|restock|adjustment`. Movement totals follow the saved inventory logs, including deductions from any later voided transaction.

PDFKit generates downloadable PDF reports on the backend. Phase 10 adds the authentication migration described in the deployment guide.

Run `npm run test:integration` from the backend folder. The tests exercise real checkout and reports in a uniquely named temporary database. To inspect the generated report files, run `node scripts/verifyReports.js --save-pdfs` and look under `tmp/pdfs`.

---

## 12. Security notes

- Passwords are hashed with bcrypt. Login tokens expire after 8 hours by default. The backend stores token hashes and revokes sessions on logout, account deactivation, and password resets.
- Every request re-checks the database, so a deactivated user is locked out immediately.
- Roles are enforced on the server for every endpoint, not just hidden in the screens.
- All database queries are parameterised (protection against SQL injection).
- Uploads: image types only (checked by content, not just the file name), 2 MB limit, random file names.
- Login is rate-limited per username and address, with an additional per-address limit. Password changes, resets, and account creation also have rate limits.
- Checkout and stock changes run in one database transaction, and each checkout carries a one-time key, so double-taps cannot record a sale twice or oversell stock.
- Important admin actions are written to an audit log (viewable per user under Users → Activity).

For production, keep `backend/.env` private and follow the database-account and HTTPS setup in the deployment guide.

---

## 13. Troubleshooting

| Problem | What to do |
|---|---|
| XAMPP MySQL will not start | Port 3306 is probably used by another MySQL. Stop that service (Windows "Services"), or change the XAMPP port and set `DB_PORT` to match. |
| Backend says `ECONNREFUSED` | MySQL is not running. Start it in XAMPP. |
| `ER_ACCESS_DENIED_ERROR` | `DB_USER` / `DB_PASSWORD` in `backend/.env` do not match MySQL. |
| `ER_BAD_DB_ERROR` / unknown database | Import `database/bonte_pos_db.sql` (Step 2). |
| `JWT_SECRET is missing or too short` | Set a long random `JWT_SECRET` in `backend/.env`. |
| `/api/health` shows `unreachable` | Same causes as the three database errors above. |
| Login says "Invalid username or password" | Check Caps Lock. For account recovery, follow Section 9b. |
| "Too many login attempts" | Wait the time shown. |
| Page shows "Cannot reach the server" | The backend is not running, or `VITE_API_URL` is wrong. Restart `npm run dev` after editing `frontend/.env`. |
| Browser console shows a CORS error | `CLIENT_URL` in `backend/.env` must match the address in the browser exactly (`http://`, host, port). Restart the backend. |
| `Port 5173 is already in use` | Close the other copy of the frontend. The port is fixed on purpose so `CLIENT_URL` stays correct. |
| Product images do not appear | The backend must be running and `VITE_API_URL` must be correct. Check that the file is in `backend/uploads/products`. |
| Image upload rejected | Use JPG, PNG or WEBP up to 2 MB. |
| "That SKU is already used" | Every product needs a unique code. |
| Checkout says "Not enough stock" | Someone else sold it first, or stock was adjusted. The POS refreshes its counts; check the cart and retry. |
| Times are wrong by hours | Set the PC's time zone to Philippine time (UTC+8). Reports use the database server's clock. |
| Receipt prints extra blank pages or wrong width | Choose the 80mm paper size, margins None, headers/footers off (Section 7). |
| Excel shows odd characters in a CSV | Open it with Excel's Data → From Text/CSV and choose UTF-8, or double-click it (the file includes a marker Excel understands). |
| Dependency installation fails | Check the internet connection and `node -v` (22.12 or newer), then rerun `npm ci`. |

---

## 14. Known limitations (honest list)

- **Not tested on real hardware.** Thermal-printer output, tablets and your network setup need your own testing.
- **No voiding or refunds.** The database has a `voided` status, but there is no screen or workflow for it yet.
- **GCash/Maya are not verified** by the system (see Section 5).
- **Logout is on the device:** the login token itself stays valid until it expires (8 hours), but deactivating the account blocks it immediately.
- **No automatic backups**, no offline mode, and one shop only.
- **PDF export** is done with the browser's "Save as PDF" in the print dialog.
- The setup runs the Vite development server, which is fine for a closed shop network but is not a hardened public web server.
- Weekly reports use Monday–Sunday weeks. If you choose a start date mid-week, the first week counts only from that date.

---

## 15. Acceptance checklist (run this once before going live)

**Setup**
- [ ] `/api/health` shows the database connected.
- [ ] Log in as `admin`; you are forced to change the password.

**Admin**
- [ ] Add a category and a product with a photo; the product appears in the POS.
- [ ] Try a duplicate SKU; you get an error message.
- [ ] Inventory: restock +10, remove 2 ("Spoiled"); history shows both with your name.
- [ ] Settings: change the receipt footer; a new receipt shows it.
- [ ] Users: create a cashier; log in as that cashier and set a new password.

**Cashier / POS**
- [ ] Add items, change quantities, remove an item; totals are correct.
- [ ] Cash sale with change: receipt prints correctly; stock dropped by the sold amount.
- [ ] GCash sale without a reference number is blocked; with a reference it saves as Unverified.
- [ ] Try to add more than the stock; the POS stops you.
- [ ] Cashier sees only POS, My Transactions and Settings, and only their own sales.

**Records**
- [ ] Transactions: filter by date, open a sale, print a duplicate receipt, export CSV.
- [ ] Dashboard figures match your test sales.
- [ ] Reports: run Daily sales and Payment methods; export CSV; print one.

**Safety**
- [ ] Deactivate the test cashier; they can no longer log in, and their past sales remain.
- [ ] Take a backup (Section 8) and keep a copy off the PC.

# Sales & Inventory Tracker

A small web app for one or more brands, for logging stock in and stock out (Sale, Consignment, Freebie, Adjustment). Sales record a price and an optional customer name and email. Stock on hand updates automatically. **Your Google Sheet is the database.**

## How it's put together

- **Google Sheet + Apps Script** (`Code.gs`) is the database and a small data service.
- **The app page** (`site/index.html`) is hosted free on **GitHub Pages**. It opens in any browser, signed in to any Google accounts or none. Opening the app on Google's own `script.google.com` link breaks when several Google accounts are signed in, which is why the page lives on GitHub.
- A **passcode** protects the data. Nothing loads without it.

## Set up

### A. Google Sheet + Apps Script (one time)
1. Create a Google Sheet, then open **Extensions › Apps Script**.
2. Replace `Code.gs` with this folder's **`Code.gs`**. Add an HTML file named **`Index`** and paste in **`Index.html`**. Click **Save**.
3. Choose `setup` in the function dropdown and click **Run**. Allow the permissions: **Advanced › Go to … (unsafe) › Allow**. The tabs **Brands**, **Products**, **Transactions** and **Customers** appear.
4. Reload the Sheet. Choose **Inventory › Set app passcode** and enter at least 6 characters.
5. Click **Deploy › New deployment**, then the gear icon, then **Web app**:
   - *Execute as:* **Me**
   - *Who has access:* **Anyone**
   - Click **Deploy** and copy the **Web app URL**. If it contains `u/1/`, delete that part. It should look like `https://script.google.com/macros/s/…/exec`.
6. Optional check: open that link with `?ping=1` added on the end. You should see `{"ok":true,…}`.

### B. GitHub Pages (one time)
1. Create a free account at **github.com**.
2. Click **+ › New repository**, name it `pickleball-inventory`, choose **Public**, and click **Create repository**.
3. Click **uploading an existing file**, drag in **`site/index.html`**, and click **Commit changes**.
4. Go to **Settings › Pages**. Under *Build and deployment*, choose *Source: Deploy from a branch* and *Branch: `main`*, folder `/ (root)`, then click **Save**.
5. After about a minute, the app is at **`https://<your-username>.github.io/pickleball-inventory/`**.

### C. Each phone or computer
Open the GitHub link. The first time, paste the **app link** from step A5 and your passcode, then tap **Unlock**. The device remembers both. Bookmark the page, or on a phone use **Share › Add to Home Screen**.

> To skip pasting the app link on each device, build a copy with it included: `node dev/make-site.js <your /exec link>`, then upload the new `site/index.html`.

**Passcode notes:**
- To change it, use **Inventory › Set app passcode** again. Every device then asks for the new one.
- The 🔒 button forgets the passcode on that device.
- After 10 wrong tries, the app locks for 10 minutes.

### Updating later
- **`Code.gs` changes:** paste the new code into Apps Script, then go to **Deploy › Manage deployments › ✏️ › Version: New version › Deploy**. The link stays the same.
- **Page changes:** on GitHub, use **Add file › Upload files** and drop in the new `site/index.html`. It replaces the old one.

### Turning on receipt photos (one time)
Receipt photos are saved in your Google Drive, so Google asks for permission once:
1. In the Google Sheet, click **Inventory › Authorize receipt photos**. (If the menu isn't there yet, reload the Sheet.)
2. Pick your account, then **Advanced › Go to … (unsafe) › Allow**. It's your own script, so this is safe.
3. Then deploy a new version: **Deploy › Manage deployments › ✏️ › Version: New version › Deploy**.

The photos go into a private Drive folder named **Sales & Inventory Tracker – Receipts**. They are not shared with anyone. The app shows them only after the passcode is entered.

### Troubleshooting
- **"Can't reach your Google Sheet":** check that the deployment's *Who has access* is **Anyone**, and that the app link ends in `/exec`, not `/dev`.
- **"Sorry, unable to open the file":** this only happens on Google's `script.google.com` page. Use the GitHub link instead.
- **Saving an expense with a photo fails with a permission or authorization error:** do **Turning on receipt photos** above, including the *New version* deploy.

## How it works

| Tab | What you do |
|---|---|
| **Brand switcher** (top right) | Pick a brand to see only its stock, summary numbers, products and history, or pick **All brands**. The app remembers your choice on each device. |
| **Inventory** | See what's on hand, stock value, sales this month and low-stock alerts. Use the **+ In** and **− Out** buttons per product. |
| **Stock In** | Restock, return (for example, unsold consignment coming back) or adjustment. An optional cost per unit. |
| **Stock Out** | **Sale**: price per unit *or* total (the other fills in). On submit, a pop-up asks *who it was sold to*. Name and email are both optional; tap **Skip & record** to leave them out. **Consignment** and **Freebie**: an optional recipient. You can't take out more than you have. |
| **Expenses** | Record money spent: date, brand, category, amount, who it was paid to and a description. You can add a **receipt photo**: on a phone, take a picture or pick one from your library (a PDF also works). Photos are shrunk before upload, so they're quick even on mobile data. Tap 📷 to view a receipt, or **Edit** to change or remove it. |
| **History** | Filter by type, product, date or customer. **Delete** undoes a mistake, and stock corrects itself. |
| **Reports** | Choose **Stock & Sales** or **Expenses**, a brand (or **All brands**) and a date range. Quick buttons cover This month, Last month, Last 30 days, This year and All time. **Stock & Sales** shows each product's opening stock, stock in, stock out (sold / consigned / free), available stock at the end of the period, quantity sold and sales $, plus by-brand and by-day totals. **Expenses** shows the total, the breakdown by category and brand, the full list with receipts, and sales minus expenses for the same period. **Download CSV** opens in Excel or Google Sheets. **Print / Save PDF** prints a clean copy. |
| **Products** | Add or edit products: brand, SKU, name, category, cost, default price and low-stock alert level. Two brands can use the same SKU. The **Brands** section at the bottom adds, renames (everywhere) or deletes (only when empty) brands. |

**In the Sheet:**
- **Brands** lists your brands.
- **Transactions** is the ledger. Each row is one stock movement, tagged with its brand in the last column.
- **Products › On Hand** is a live formula: total IN − total OUT.
- **Expenses** has one row per expense. The **Receipt Link** column opens the photo in Google Drive.
- **Customers** is rebuilt automatically from the names and emails on transactions. It shows each customer's sales count, total spent and which brands they bought from.

You can read, filter, chart or export any of these. Avoid hand-editing **Transactions** rows except to fix a typo in notes or names. Use the app to add or remove entries.

## Trying it without Google (optional)

The `dev/` folder runs the real code against a fake in-memory sheet, for testing changes:

```bash
node dev/test.js            # server logic tests
node dev/build-preview.js   # writes dev/preview.html with sample data (add --fetch for GitHub Pages mode)
node dev/ui-test.js         # full click-through test (needs Playwright)
```

## Upgrading from the single-brand version

Paste the new `Code.gs` and `Index.html` over the old ones. Set a passcode (step A4 above). Then go to **Deploy › Manage deployments › ✏️**, set *Who has access* to **Anyone**, choose *Version: New version*, and click **Deploy**. The next time the app opens, it adds a **Brand** column to your existing tabs and puts all existing products and history into a brand called **My Brand**. R

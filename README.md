# URA Cashmere · Sales & Stock (iPad app)

An offline web app for the iPad: register sales and returns, track stock by model, color and size, and send everything to the Excel workbook (`inventory/URA_Cashmere_Inventory_Sales.xlsx`). It needs no App Store and no Mac. After the first load it works without internet. All data stays on the iPad.

It starts **empty**. Nothing is pre-filled: you add the real models, colors, sizes, costs and prices yourself. Leave anything you don't know blank and fill it in later.

## 1. Put it online once (5 minutes, free)

The iPad needs to open the app from a web address one time. After that it runs offline from the home screen. Two easy options:

**Netlify Drop (easiest)**
1. On a computer, sign up for a free account at netlify.com (so the site stays up permanently).
2. Go to https://app.netlify.com/drop and drag the whole `ipad-app` folder onto the page.
3. You get an address like `https://something.netlify.app`. You can rename it in Site settings.

**GitHub Pages** works too: upload the folder's files to a repository and turn on Pages.

Only the app's code is put online. Sales, stock and customer data never leave the iPad.

## 2. Install on the iPad

1. Open the address in **Safari** on the iPad.
2. Tap the Share button, then **Add to Home Screen**.
3. From now on, **always open it from the home-screen icon** ("URA Stock"). The icon and a Safari tab keep separate data.

## 3. First setup

1. **Stock › + New model**: type the model name, category, type, blend, cost and price (blank if unknown), tap the colors and sizes it comes in (type new ones with "Add"). The app creates one SKU per color × size, in the same `CATEGORY-TYPE-COLOR-SIZE` style as the workbook. You can edit the style code.
2. **Stock › Count / receive stock**: choose "Opening stock" and type the counted units in the color × size grid.
3. **Settings**: set the currency symbol and the CSV format (choose *Semicolon* if Excel is in Italian).

## 4. Daily use

- **Sell**: tap a model, tap the color/size cells to add items, adjust price, discount % or a fixed discount, pick channel and payment, then **Complete sale**. The app warns you if stock would go below zero.
- **Returns**: Sales › open the order › **Return items** (same price and discount as the sale). For a return of an old sale that's not in the app, use the **Return** switch on the Sell screen.
- **Deliveries, damages, gifts, adjustments**: Stock in/out tab.
- **Stock** tab: grid per model (colors × sizes). Amber = at or below the reorder level, red = negative (a delivery or count is missing). Tap a cell to edit that SKU or see its history.
- **Reports**: revenue, discounts, cost of goods, gross profit, fees, units and returns by period, category, channel, payment method, model and color.

## 5. Backups (important)

Data lives only inside the app on this iPad. **Settings › Save backup file** once a week (save it to iCloud Drive or email it). A yellow bar reminds you after 7 days. **Restore from backup** brings everything back on this or a new iPad.

## 6. Moving data to the Excel workbook

**Settings › Export to Excel** creates three CSV files with exactly the same columns as the Products, Stock Movements and Sales sheets.

- The workbook's formula columns are left empty in the file. In Excel, open the CSV, copy the data rows, click the first empty row of the matching sheet, then **Paste Special › Skip blanks**. The workbook's formulas stay and calculate everything.
- Tip: paste Products first, then Stock Movements, then Sales. For Sales you can export a date range so you only paste new rows.
- Tick "Fill the calculated columns too" if you want a standalone file to read or send to an accountant (not for pasting).

**Import** goes the other way: save a workbook sheet as CSV and import it in Settings. Columns are matched by header name. The workbook's peach EXAMPLE rows are skipped automatically. Products with an existing SKU are updated. Movements and sales are added, so don't import the same file twice.

## Good to know

- One iPad = one copy of the data. Two devices don't sync. If you need that later, the next step is a shared online database.
- Cost of goods uses the unit cost saved with each sale. Lines sold before a cost was entered show "cost missing" in reports.
- Fees typed for a whole order are split across its lines by value (the workbook keeps fees per line).

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `sw.js` | Makes it work offline |
| `manifest.webmanifest`, `icon-*.png` | Home-screen name and icon |

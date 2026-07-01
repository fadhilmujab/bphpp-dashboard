# Malaysia Macroeconomic Dashboard

A premium, glassmorphic dark-themed online dashboard to monitor 12 key macroeconomic indicators for Malaysia. The dashboard utilizes live data from Google Drive (via Google Sheets public CSV export) and displays trends using micro-animated sparklines and interactive Chart.js line charts.

## 📊 Dashboard Structure (12 Indicators Grid)

The grid layout matches the user's sketch:

*   **Row 1:** Headline Inflation (CPI) • Core Inflation • Producer Price Index (PPI) • Building Cost Index (BCI)
*   **Row 2:** Services PPI (SPPI) • Rental Index • Overnight Policy Rate (OPR) • GDP Deflator
*   **Row 3:** Import Price Index (IMPx) • Export Price Index (EXPx) • Terms of Trade (TOT) • Cost of Living Index (IKSH)

---

## ⚙️ Google Sheets Live Sync Setup

Follow these steps to connect your own Google Sheet:

### 1. Create your Google Sheet
Create a new Google Sheet. Rather than having all data in one sheet, you will create a separate **sheet tab** for each indicator you want to customize.

- Share your sheet as **"Anyone with the link can view"** (click the **Share** button in the top right, and change General Access).
- You do **not** need to publish it to the web!

### 2. Supported Sheet Tab Names
Name each tab exactly after the indicator key you wish to customize:

| Sheet Tab Name | Short Code | Indicator Display Name |
| :--- | :--- | :--- |
| `headline_inflation` | CPI | Headline Inflation (CPI) |
| `core_inflation` | Core | Core Inflation |
| `ppi` | PPI | Producer Price Index |
| `bci` | BCI | Building Cost Index |
| `sppi` | SPPI | Services Producer Price Index |
| `rental_index` | Rent | Rental Index |
| `opr` | OPR | Overnight Policy Rate |
| `gdp_deflator` | GDP Defl | GDP Deflator |
| `import_index` | IMPx | Import Price Index |
| `export_index` | EXPx | Export Price Index |
| `terms_of_trade` | TOT | Terms of Trade |
| `iksh` | IKSH | Cost of Living Index |

> **Note:** If a tab name is missing from your sheet, the dashboard will automatically load realistic mock data for that indicator instead. This allows you to build out your spreadsheet one tab at a time!

### 3. Format Your Tab Columns
In each tab, create exactly two columns: **`date`** and **`value`**. No `indicator` column is required!

#### Example Tab (`headline_inflation`):
| date | value |
| :--- | :--- |
| `2025-06` | `2.0` |
| `2025-07` | `2.1` |
| `2025-08` | `2.0` |

#### Date Formats to Use:
- **Monthly Indicators:** Use `YYYY-MM` format (e.g., `2026-05`).
- **Quarterly Indicators:** Use `YYYY-QX` format (e.g., `2026-Q2`).

---

### 4. Link your Google Sheet
1. Copy the standard spreadsheet URL from your browser's address bar (e.g., `https://docs.google.com/spreadsheets/d/SPREADSHEET_ID/edit#gid=0`).
2. Open the dashboard in your web browser.
3. Click the **Settings (Gear) Icon** in the top right header (or click the status badge).
4. Paste the URL into the **Google Sheet URL** field.
5. Click **Save and Sync**.
6. The status badge will change to a flashing green dot showing **"Live: X/12 sheets loaded"** and display your live values!

---

## 🛠️ Local Development & Running
This is a standard client-side web application. It requires a local web server to run because browsers block loading JSON (`mock_data.json`) via the `file://` protocol due to CORS security policies.

### Run with Python (Easiest)
If you have Python installed, run this command in the project directory:
```bash
python -m http.server 8000
```
Then open your browser and navigate to `http://localhost:8000`.

### Run with Node.js
If you have `npm` installed, you can use `npx` to spin up a quick server:
```bash
npx live-server
```

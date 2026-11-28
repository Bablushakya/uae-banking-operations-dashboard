# 🏦 UAE Banking Operations Dashboard (2019 – Sep 2026)

An interactive **Excel dashboard** built on the Central Bank of the UAE's *Monthly Banking Operations Statistics* (Jan 2019 – Sep 2026). Filter by **Year** and **Month** using slicers and watch the KPI cards and all 7 charts update instantly.

![Dashboard preview](assets/dashboard_preview.gif)

▶️ Full demo video: [`assets/dashboard_demo.mp4`](assets/dashboard_demo.mp4)

## ✨ Features
- 6 KPI cards: Cash Deposits, Cash Withdrawals, Cheques Cleared (count & value), Customer Transfers, Inter-bank Transfers
- Year & Month slicers that drive every chart
- 7 charts: yearly deposits vs withdrawals, monthly trends, cheque clearing (ICCS), FTS transfers, and a yearly activity index (first year = 100)
- Formula-driven **Insights** sheet: YoY growth, seasonality index, peak months
- Full workflow in one workbook: `Raw_Data → Cleaned_Data → Pivot_Tables → Calc → Dashboard → Insights`

## 📊 Key Insights
| Metric | 2019 | 2025 | Change |
|---|---|---|---|
| Customer transfers | AED 3.5T | AED 9.9T | **+180%** |
| Inter-bank transfers | AED 7.5T | AED 14.5T | **+94%** |
| Cash deposits | AED 216.7B | AED 230.1B | +6% |
| Cheques cleared (count) | 25.8M | 22.9M | **−11%** |

- Electronic transfers grew far faster than cash and cheques.
- Seasonality: deposits peak in **July**, withdrawals in **March**, transfers in **December**.
- 2026 YTD (Jan–Sep) vs same months of 2025: customer transfers +18.3%, bank transfers +27.3%.

## 🧹 Data Cleaning Notes
- 93 months of data, no missing months, blanks or duplicates found.
- Sep-2026 figures are **provisional**; 2026 is shown as "2026 YTD".
- Feb-2026 withdrawals: Coins + Notes is AED 1 above the published total (kept as published).

## 🛠️ Tools
Microsoft Excel — Power Query-style cleaning, Excel Tables, PivotTables, Slicers, dynamic formulas, charts.

## 📁 Structure
```
├── UAE_Banking_Operations_Dashboard.xlsx
├── assets/
│   ├── dashboard_preview.gif
│   ├── dashboard_screenshot.png
│   └── dashboard_demo.mp4
└── README.md
```

## 📌 Source
Central Bank of the UAE – Monthly Banking Operations Statistics.

## 👤 Author
**Bablu** · [LinkedIn](https://www.linkedin.com/in/bablu-data-analyst)

# Blinkit 2023 — Orders & Delivery Dashboard

> India-wide quick-commerce analytics for Blinkit's 2023 performance, covering monthly trends and city-wise breakdowns across 13 Indian cities.

---

## Project structure

```
blinkit-2023-dashboard/
├── data/
│   ├── blinkit_2023_data.csv              # National monthly data (Jan–Dec 2023)
│   └── blinkit_2023_india_citywise.csv    # City-wise monthly data (13 cities)
├── dashboard/
│   ├── blinkit_2023_dashboard.html        # National dashboard (open in browser)
│   └── blinkit_2023_india_dashboard.html  # India city-wise dashboard
├── powerbi/
│   ├── powerbi_setup_guide.md             # National Power BI setup + DAX measures
│   └── powerbi_india_citywise_guide.md    # City-wise Power BI setup + DAX measures
└── README.md
```

---

## Dashboards

### National dashboard (`dashboard/blinkit_2023_dashboard.html`)
- Monthly orders, revenue, and avg order value (switchable chart)
- Revenue vs delivery cost comparison
- Category breakdown donut (Groceries, Personal care, Snacks, etc.)
- Quarterly orders and revenue bar charts
- Dark store growth line chart
- Full monthly data table with MoM growth %

### India city-wise dashboard (`dashboard/blinkit_2023_india_dashboard.html`)
- 13 cities: Delhi NCR, Mumbai, Bengaluru, Hyderabad, Pune, Kolkata, Chennai, Ahmedabad + 5 Tier-2 cities
- City order share horizontal bar chart
- Metro vs Tier-2 order split donut
- Monthly trend line chart with city selector
- Revenue by city (horizontal bar)
- Dark store growth
- City profile cards (filterable by Metro / Tier-2)
- Full data table with all monthly values

---

## Data

### `blinkit_2023_data.csv` columns
| Column | Description |
|---|---|
| Month | Month name |
| Month_Number | 1–12 (for sorting in Power BI) |
| Orders_Millions | Monthly orders in millions |
| Revenue_Cr | Revenue in ₹ Crore |
| Delivery_Cost_Cr | Delivery cost in ₹ Crore |
| Avg_Order_Value_INR | Average order value in ₹ |
| Dark_Stores | Store count at month end |
| Gross_Margin_Pct | Gross margin % |

### `blinkit_2023_india_citywise.csv` columns
| Column | Description |
|---|---|
| City | City name |
| State | Indian state |
| Tier | Metro or Tier-2 |
| Jan_Orders_K … Dec_Orders_K | Monthly orders in thousands |
| Jan_DarkStores / Dec_DarkStores | Store count at Jan and Dec 2023 |
| AOV_INR | Average order value in ₹ |
| City_Revenue_Cr_2023 | Full-year 2023 estimated revenue (₹ Cr) |
| Market_Share_Pct | % of Blinkit India total orders |

---

## Power BI

See `/powerbi/` folder for full setup instructions including:
- How to import CSVs
- How to unpivot monthly columns for time-series
- DAX measures (MoM growth, gross profit, metro share)
- Recommended page layouts
- Blinkit brand colours (`#0C831F`, `#F8A504`)

---

## Key metrics (2023)

| Metric | Value |
|---|---|
| Total orders | ~175 million |
| Total revenue | ₹2,301 Crore |
| YoY revenue growth | ~3× |
| Avg order value | ₹335 |
| Dark stores (Dec 2023) | 526 |
| Top city | Delhi NCR (28.5% share) |
| Metro cities share | ~92% of orders |

---

## Data sources & disclaimer

Monthly city-level data is **estimated** from:
- Zomato FY23 Annual Report (full year ₹724 Cr revenue)
- Blinkit Q1 FY24 earnings (₹384 Cr quarterly)
- JM Financial quick-commerce sector report
- Goldman Sachs Blinkit valuation note
- BofA India quick-commerce coverage

> ⚠️ Monthly breakdowns are interpolated from quarterly disclosures and industry estimates. These are **not audited figures** and should be treated as indicative only.

---

## Usage

Just open either HTML file directly in your browser — no server or dependencies needed.

```bash
open dashboard/blinkit_2023_dashboard.html
# or
open dashboard/blinkit_2023_india_dashboard.html
```

---

## License

MIT — free to use, adapt, and share with attribution.

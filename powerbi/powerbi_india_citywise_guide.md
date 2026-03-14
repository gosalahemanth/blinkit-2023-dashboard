# Blinkit 2023 India — Power BI City-wise Setup Guide

## Files to import
- `blinkit_2023_india_citywise.csv` — main dataset

---

## Step 1: Import CSV into Power BI

1. Open **Power BI Desktop**
2. **Home → Get Data → Text/CSV**
3. Select `blinkit_2023_india_citywise.csv` → **Load**

---

## Step 2: Unpivot monthly columns (for time-series charts)

The CSV has monthly columns (Jan_Orders_K, Feb_Orders_K, ...) which need to be reshaped into rows for time-series:

1. Go to **Power Query Editor** (Home → Transform Data)
2. Select all 12 monthly columns: `Jan_Orders_K` through `Dec_Orders_K`
3. Right-click → **Unpivot Columns**
4. Rename `Attribute` → `Month_Col` and `Value` → `Orders_K`
5. Add a custom column: `Month` = `Text.Start([Month_Col], 3)` to extract Jan, Feb, etc.
6. Add a `Month_Number` column:
   ```
   = Table.AddColumn(#"PrevStep", "Month_Number", each
       if [Month] = "Jan" then 1
       else if [Month] = "Feb" then 2
       ...
       else if [Month] = "Dec" then 12
       else null)
   ```
7. Click **Close & Apply**

---

## Step 3: Key DAX measures

```dax
Total Orders (M) = SUM(blinkit_2023_india_citywise[Orders_K]) / 1000

Metro Orders % = 
DIVIDE(
    CALCULATE(SUM(blinkit_2023_india_citywise[Orders_K]), blinkit_2023_india_citywise[Tier] = "Metro"),
    SUM(blinkit_2023_india_citywise[Orders_K])
) * 100

Top City = 
TOPN(1, VALUES(blinkit_2023_india_citywise[City]), 
    CALCULATE(SUM(blinkit_2023_india_citywise[Orders_K])))

MoM Growth % = 
VAR CurrentMonth = MAX(blinkit_2023_india_citywise[Month_Number])
VAR CurrOrders = CALCULATE(SUM(blinkit_2023_india_citywise[Orders_K]), blinkit_2023_india_citywise[Month_Number] = CurrentMonth)
VAR PrevOrders = CALCULATE(SUM(blinkit_2023_india_citywise[Orders_K]), blinkit_2023_india_citywise[Month_Number] = CurrentMonth - 1)
RETURN DIVIDE(CurrOrders - PrevOrders, PrevOrders) * 100

City Revenue (Cr) = AVERAGE(blinkit_2023_india_citywise[City_Revenue_Cr_2023])
```

---

## Step 4: Recommended pages

### Page 1 — India Overview
| Visual | Fields |
|---|---|
| Map (bubble) | City (Location) → Orders_K (Bubble size) → Tier (Color) |
| Donut | Tier → Orders_K |
| Card | Total Orders (M) |
| Card | Number of cities |
| Slicer | Tier (Metro / Tier-2) |

### Page 2 — City deep-dive
| Visual | Fields |
|---|---|
| Bar chart (horizontal) | City → City_Revenue_Cr_2023 |
| Line chart | Month_Number → Orders_K, filtered by City slicer |
| Table | City, State, Tier, AOV, Revenue, Market_Share_Pct |
| Slicer | City name |

### Page 3 — Monthly trends
| Visual | Fields |
|---|---|
| Line chart (multi-series) | Month → Orders_K, Legend = City (top 5) |
| Clustered column | Month → Orders_K by Tier |
| KPI | MoM Growth % |

---

## Step 5: Map visual setup

For the bubble map visual:
1. Add **Map** visual
2. Location field: `City` column
3. Size: `Orders_K`
4. Color saturation or legend: `Tier`
5. Enable **Bing Maps** or use **Azure Maps** (requires API key)

Tip: Add `State` column to Location as well for better geocoding accuracy.

---

## Step 6: Blinkit brand colours

| Element | Hex |
|---|---|
| Primary green | `#0C831F` |
| Light green bg | `#E6F4EA` |
| Accent yellow | `#F8A504` |
| Metro colour | `#0C831F` |
| Tier-2 colour | `#F59E0B` |
| Negative / cost | `#EF4444` |
| Neutral grey | `#6B7280` |

Apply in: **View → Themes → Customize current theme → Data colors**

---

## Data dictionary

| Column | Description |
|---|---|
| City | City name |
| State | Indian state |
| Tier | Metro or Tier-2 |
| Jan_Orders_K ... Dec_Orders_K | Monthly orders in thousands |
| Jan_DarkStores | Dark stores count in January 2023 |
| Dec_DarkStores | Dark stores count in December 2023 |
| AOV_INR | Average order value in ₹ |
| City_Revenue_Cr_2023 | Estimated full-year 2023 revenue in ₹ Crore |
| Market_Share_Pct | % share of Blinkit's India total orders |

---

## Data sources & notes

Monthly city values are estimates based on:
- Zomato FY23 Annual Report
- Blinkit earnings calls (Deepinder Goyal statements on city market share)
- JM Financial quick-commerce report: top 8 metros = 60%+ of volume
- Delhi NCR held ~47% share within Blinkit at start of 2023 per CEO statements
- Industry analyst reports (BofA, Goldman Sachs)

These are indicative figures for analysis and dashboarding purposes only.

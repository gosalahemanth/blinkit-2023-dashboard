# Blinkit 2023 — Power BI Setup Guide

## Step 1: Import the CSV data

1. Open **Power BI Desktop**
2. Click **Home → Get Data → Text/CSV**
3. Select `blinkit_2023_data.csv`
4. Click **Load**

---

## Step 2: Data columns available

| Column | Type | Description |
|---|---|---|
| Month | Text | Jan–Dec |
| Month_Number | Number | 1–12 (for sorting) |
| Orders_Millions | Decimal | Monthly orders in millions |
| Revenue_Cr | Decimal | Revenue in ₹ Crore |
| Delivery_Cost_Cr | Decimal | Delivery cost in ₹ Crore |
| Avg_Order_Value_INR | Number | Average order value in ₹ |
| Dark_Stores | Number | Store count at month end |
| Gross_Margin_Pct | Decimal | Gross margin % |

---

## Step 3: Sort months correctly

1. Select the `Month` column in the Data view
2. Go to **Column Tools → Sort by Column → Month_Number**

---

## Step 4: Create calculated measures (DAX)

Paste these in **Home → New Measure**:

```dax
Total Orders = SUM(blinkit_2023_data[Orders_Millions])

Total Revenue = SUM(blinkit_2023_data[Revenue_Cr])

Avg AOV = AVERAGE(blinkit_2023_data[Avg_Order_Value_INR])

MoM Orders Growth % = 
VAR CurrentOrders = SELECTEDVALUE(blinkit_2023_data[Orders_Millions])
VAR PrevMonth = CALCULATE(
    SELECTEDVALUE(blinkit_2023_data[Orders_Millions]),
    FILTER(ALL(blinkit_2023_data), blinkit_2023_data[Month_Number] = MAX(blinkit_2023_data[Month_Number]) - 1)
)
RETURN DIVIDE(CurrentOrders - PrevMonth, PrevMonth) * 100

MoM Revenue Growth % = 
VAR CurrentRev = SELECTEDVALUE(blinkit_2023_data[Revenue_Cr])
VAR PrevRev = CALCULATE(
    SELECTEDVALUE(blinkit_2023_data[Revenue_Cr]),
    FILTER(ALL(blinkit_2023_data), blinkit_2023_data[Month_Number] = MAX(blinkit_2023_data[Month_Number]) - 1)
)
RETURN DIVIDE(CurrentRev - PrevRev, PrevRev) * 100

Gross Profit = SUM(blinkit_2023_data[Revenue_Cr]) - SUM(blinkit_2023_data[Delivery_Cost_Cr])
```

---

## Step 5: Recommended visuals to build

### Page 1 — Overview
| Visual | Fields |
|---|---|
| Card | Total Orders |
| Card | Total Revenue |
| Card | Avg AOV |
| Clustered Bar Chart | Month → Orders_Millions |
| Line Chart | Month → Revenue_Cr |

### Page 2 — Revenue Deep-dive
| Visual | Fields |
|---|---|
| Stacked Bar | Month → Revenue_Cr + Delivery_Cost_Cr |
| Line + Clustered Column | Month → Revenue_Cr (line) + Orders_Millions (bar) |
| KPI Card | MoM Revenue Growth % |

### Page 3 — Operations
| Visual | Fields |
|---|---|
| Line Chart | Month → Dark_Stores |
| Scatter Chart | Orders_Millions (X) → Revenue_Cr (Y) |
| Table | All columns + MoM growth measures |

---

## Step 6: Theme & colours

Use these hex codes to match Blinkit branding:

- **Primary green**: `#0C831F`
- **Light green**: `#E6F4EA`
- **Accent orange**: `#F8A504`
- **Negative / cost**: `#EF4444`
- **Neutral**: `#6B7280`

Apply via **View → Themes → Customize current theme**

---

## Note on data accuracy

Monthly values are interpolated from:
- Zomato FY23 Annual Report (full year ₹724 Cr revenue)
- Blinkit Q1 FY24 earnings (₹384 Cr quarterly)
- Industry analyst estimates for intra-quarter distribution

Treat monthly figures as indicative, not audited disclosures.

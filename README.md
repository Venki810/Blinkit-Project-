# Blinkit Grocery Sales Dashboard (Power BI)

An interactive single-page Power BI dashboard analysing Blinkit grocery sales across item categories, outlet types, locations and sizes.

**File:** `Blinkit_Dashboard.pbix` (open with Power BI Desktop)

## Dashboard overview

| Area | What it shows |
|---|---|
| KPI cards | Total Sales, Average Sales, Number of Items, Average Rating |
| Donut chart | Total Sales by Item Fat Content |
| Donut chart | Total Sales by Outlet Size |
| Bar chart | Total Sales by Item Type |
| Clustered bar chart | Total Sales by Outlet Location Type, split by Item Fat Content |
| Line chart | Sales by Outlet Establishment Year |
| Funnel chart | Total Sales by Outlet Location Type |
| Matrix / pivot | By Outlet Type: Sales, Item Identifier, Avg Sales, Rating, Item Visibility |
| Slicers | Outlet Location Type, Outlet Size, Item Type, plus a KPI-metric selector |

Page size: 1280 x 720.

## Dataset

Source: `BlinkIT Grocery Data.xlsx` (sheet table `Table1`), **8,523 rows x 12 columns**.

| Column | Type |
|---|---|
| Item Fat Content, Item Identifier, Item Type | Text |
| Outlet Identifier, Outlet Location Type, Outlet Size, Outlet Type | Text |
| Outlet Establishment Year | Whole number |
| Item Visibility, Item Weight, Sales | Decimal |
| Rating | Whole number |

## Data transformations (Power Query)

1. Load the Excel table and set column data types.
2. Clean **Item Fat Content** with three Replace Values steps:
   - `LF` -> `Low Fat`
   - `low fat` -> `Low Fat`
   - `reg` -> `Regular`

See `column_transformations.png` for the visual summary.

## DAX measures

```DAX
TOTAL SALES = SUM(Table1[Sales])
AVG SALES   = AVERAGE(Table1[Sales])
NO OF ITEMS = COUNT(Table1[Item Identifier])
AVG RATING  = AVERAGE(Table1[Rating])
```

A small helper table, `Matrix`, holds the four measure names and drives the metric slicer.

## Headline numbers

- Total Sales: about 1.20 M
- Average Sales per row: about 141.0
- Items (rows): 8,523
- Average Rating: about 3.92
- Top item types by sales: Fruits and Vegetables, Snack Foods, Household
- Supermarket Type1 contributes the largest share of sales among outlet types

## How to use

1. Download this repository and open `Blinkit_Dashboard.pbix` in Power BI Desktop.
2. The data source path is local (`C:\Users\LENOVO\Downloads\BlinkIT Grocery Data.xlsx`). If it is missing, go to **Home -> Transform data -> Data source settings -> Change Source** and point to your copy of the Excel file, then **Refresh**.
3. Use the slicers to filter every visual.

See [`powerbi_guide.md`](powerbi_guide.md) for a step-by-step build guide.

## Tools

Power BI Desktop, Power Query (M), DAX, Excel.

## Author

Venkatesh K - iPEC Solutions, Bangalore

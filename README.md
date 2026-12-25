<h1><img src="https://capsule-render.vercel.app/api?type=rect&color=1F3A5F&fontColor=FFFFFF&height=180&text=Retail%20Sales%20Dashboard&fontSize=44&fontAlignY=42&desc=Sales%20%7C%20Products%20%7C%20Customers%20%7C%20Returns%20and%20Payments&descSize=18&descAlignY=72" width="100%" alt="Retail Sales Dashboard (Power BI)"></h1>

<div align="center">

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-1F3A5F)
![Power Query](https://img.shields.io/badge/Power%20Query-M-2E86AB)

An interactive Power BI report that analyses retail sales, products, customers, returns and payments for 2025–2026, built on CSV data with a star-schema-style model and DAX measures.

[Dashboard Preview](#-dashboard-preview) · [Key Features](#-key-features) · [Report Pages](#-report-pages) · [Tech Stack](#-tech-stack) · [Data Model](#-data-model) · [Dataset](#-dataset) · [Getting Started](#-getting-started) · [Row-Level Security](#-row-level-security) · [Metric Definitions](#-metric-definitions)

</div>

## <img src="https://api.iconify.design/lucide/images.svg?color=%232E86AB" width="24" alt=""> Dashboard Preview

**[View the full dashboard (PDF)](Retail_Sales_Dashboard.pdf)**

### Overview
![Overview page](Assets/overview.png)

### Products
![Products page](Assets/products.png)

### Customers
![Customers page](Assets/customers.png)

### Returns and Payments
![Returns and Payments page](Assets/returns-payments.png)

## <img src="https://api.iconify.design/lucide/list-checks.svg?color=%232E86AB" width="24" alt=""> Key Features

- **KPI tracking:** revenue, cost, profit, margin, orders, units sold and average order value
- **Time intelligence:** MoM, YoY, same-period YoY, MTD, QTD, YTD and rolling 3-month revenue
- **Product analysis:** ranking, revenue share and cumulative revenue %
- **Customer analysis:** value segments, new vs. returning customers and acquisition channels
- **Returns and payments:** return rate, return reasons, days to return and payment method share
- **Interactivity:** slicers, page navigation, drill-through, custom tooltip and filter reset button
- **Security:** row-level security (RLS) roles for category and regional access

## <img src="https://api.iconify.design/lucide/layout-dashboard.svg?color=%232E86AB" width="24" alt=""> Report Pages

| Page | Purpose |
|---|---|
| Overview | Headline KPIs, revenue trend, and breakdown by category and city |
| Products | Product and category performance |
| Customers | Segments, acquisition channels and customer-level detail |
| Returns and Payments | Return reasons and trend, payment methods, city map |
| Product Details | Drill-through view for a single product |
| Tooltip (hidden) | Revenue and profit pop-up with a trend line |

## <img src="https://api.iconify.design/lucide/layers.svg?color=%232E86AB" width="24" alt=""> Tech Stack

| Tool | Use |
|---|---|
| Power BI Desktop | Data modelling and report design |
| Power Query (M) | Folder-based ingestion, cleaning and merging |
| DAX | Measures, calculated columns and date table |
| CSV | Source data |
| JSON | Custom report theme (`RetailPro.json`) |

## <img src="https://api.iconify.design/lucide/network.svg?color=%232E86AB" width="24" alt=""> Data Model

```mermaid
erDiagram
    Dim_Customers ||--o{ Fact_Sales : user_id
    Dim_Customers ||--o{ Fact_Payments : user_id
    Dim_Customers ||--o{ Fact_Returns : user_id
    Dim_Products  ||--o{ Fact_Sales : product_id
    Dim_Date      ||--o{ Fact_Sales : order_date
    Dim_Date      ||--o{ Fact_Payments : paid_date
    Dim_Date      ||--o{ Fact_Returns : return_date
```

`Fact_Returns[order_date]` also has an inactive relationship with `Dim_Date`, activated with `USERELATIONSHIP`. `Dim_Security` is a disconnected table used by RLS.

## <img src="https://api.iconify.design/lucide/database.svg?color=%232E86AB" width="24" alt=""> Dataset

| File | Records | Description |
|---|---:|---|
| `Orders/orders_2025.csv` | 188 | Order headers, 2025 |
| `Orders/orders_2026.csv` | 112 | Order headers, 2026 |
| `Master/order_items.csv` | 587 | Order line items |
| `Master/payments.csv` | 271 | Payments |
| `Master/returns.csv` | 28 | Returns and reasons |
| `Master/users.csv` | 120 | Customers |
| `Master/products.csv` | 20 | Products with price and cost |

## <img src="https://api.iconify.design/lucide/folder-tree.svg?color=%232E86AB" width="24" alt=""> Project Structure

```text
Retails_Sales_Dashboard_PowerBI/
├── Assets/
│   ├── customers.png
│   ├── overview.png
│   ├── products.png
│   └── returns-payments.png
├── Datasets/
│   ├── Master/
│   │   ├── order_items.csv
│   │   ├── payments.csv
│   │   ├── products.csv
│   │   ├── returns.csv
│   │   └── users.csv
│   └── Orders/
│       ├── orders_2025.csv
│       └── orders_2026.csv
├── README.md
├── RetailPro.json
├── Retail_Sales_Dashboard.pbix
└── Retail_Sales_Dashboard.pdf
```

## <img src="https://api.iconify.design/lucide/rocket.svg?color=%232E86AB" width="24" alt=""> Getting Started

### Prerequisites

- Windows with a recent version of [Power BI Desktop](https://powerbi.microsoft.com/desktop/)
- Git (or download the repository as a ZIP)

### Setup

```mermaid
flowchart LR
    A[Clone repo] --> B[Open .pbix] --> C[Change data source paths] --> D[Refresh]
```

1. **Clone the repository**
   ```bash
   git clone https://github.com/rohitkishne/Retails_Sales_Dashboard_PowerBI.git
   ```
2. **Open** `Retail_Sales_Dashboard.pbix` in Power BI Desktop.
3. **Update the data paths.** The file points to local folders on the author's machine. Go to **Home → Transform data → Data source settings → Change Source** and set:

   | Current source | Point it to |
   |---|---|
   | `...\PowerBI_Lab_Data\Master` | `<your-clone>\Datasets\Master` |
   | `...\PowerBI_Lab_Data\Orders` | `<your-clone>\Datasets\Orders` |

4. Click **Close**, then **Home → Refresh**.
5. If the map is blank, enable map visuals under **File → Options and settings → Options → Security**.

To add another year, place a CSV with the same columns in `Datasets/Orders/` and refresh. Extend the `Dim_Date` range if the dates fall outside 2025–2026.

## <img src="https://api.iconify.design/lucide/shield-check.svg?color=%232E86AB" width="24" alt=""> Row-Level Security

| Role | Access rule |
|---|---|
| Category Manager | Products in the `Electronics` category |
| Regional Manager | Cities mapped to the signed-in user in `Dim_Security` |

**Test in Desktop:** go to **Modeling → View as** and select a role. For Regional Manager, also select **Other user** and enter `manager1@yourdomain.com` (placeholder mapped to Indore, Bhopal and Delhi). Replace the placeholder with real user emails before deployment.

## <img src="https://api.iconify.design/lucide/calculator.svg?color=%232E86AB" width="24" alt=""> Metric Definitions

| Metric | Definition |
|---|---|
| Revenue | Line item amount for `Delivered` orders |
| Profit | Revenue minus product cost for `Delivered` orders |
| Average Order Value | Revenue ÷ delivered orders |
| Return Rate | Returned orders ÷ (delivered + returned orders) |
| Customer Segment | High: ≥ 25,000; Mid: ≥ 10,000; Low: > 0; otherwise No Purchase |

## <img src="https://api.iconify.design/lucide/info.svg?color=%232E86AB" width="24" alt=""> Known Limitations

- Data source paths are hard-coded and must be changed after cloning.
- The Category Manager role filters sales by product, but not the payment and return tables.

---

<p align="center"><img src="https://capsule-render.vercel.app/api?type=rect&color=1F3A5F&fontColor=FFFFFF&height=130&section=footer&text=Turning%20retail%20data%20into%20clear%20decisions&fontSize=26&fontAlignY=42&desc=Thank%20you%20for%20exploring%20this%20project&descSize=16&descAlignY=72" width="100%" alt="Turning retail data into clear decisions. Thank you for exploring this project."></p>

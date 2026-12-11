# Superstore Business Intelligence & Sales Analytics

An end-to-end Power BI project that explores Superstore sales, profitability, customer behavior, product performance, regional results, and shipping operations. The report is built around a dimensional data model and uses Power Query for preparation, DAX for business metrics, and interactive Power BI report features for analysis.

> **Project status:** The Power BI report and its main analytical pages are built. The project currently uses one source file (`cleaned_superstore.csv`). The assignment requirement for multiple independent data sources was intentionally skipped, so that requirement is **not yet satisfied**. Power BI Service deployment, scheduled refresh, and production user assignment for RLS are not claimed as completed here.

---

## Contents

- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Tools and Technologies](#tools-and-technologies)
- [Data Preparation](#data-preparation)
- [Data Model](#data-model)
- [DAX Measures](#dax-measures)
- [Report Pages](#report-pages)
- [Key Business Insights](#key-business-insights)
- [Interactive Features and Security](#interactive-features-and-security)
- [Refresh and Performance](#refresh-and-performance)
- [Project Structure](#project-structure)
- [How to Open the Project](#how-to-open-the-project)
- [Known Limitations](#known-limitations)

---

## Project Overview

The goal of this project is to turn transactional retail data into a structured analytical model and an interactive report that helps users answer questions such as:

- How are sales and profit changing over time?
- Which product categories and sub-categories generate the strongest profit?
- Which customers and products contribute the most sales?
- Where are sales and profit strongest geographically?
- How do discount levels relate to profitability?
- How do shipping methods compare by order volume and shipping duration?

The report uses a consistent purple and mauve visual theme across its pages.

## Dataset

**Source file:** `cleaned_superstore.csv`

The supplied CSV contains transaction-level Superstore data. Each row represents an order line / product line within an order, not necessarily one complete order.

| Dataset attribute | Value |
|---|---:|
| Rows | 9,994 |
| Columns | 32 |
| Unique order IDs | 5,009 |
| Unique customer IDs | 793 |
| Unique product IDs | 1,862 |
| Unique Product ID + Product Name combinations | 1,894 |
| Regions | 4 |
| States | 49 |
| Order date range | Jan 3, 2016 – Dec 30, 2019 |
| Latest ship date | Jan 5, 2020 |

### Main fields

- **Order:** `Row ID`, `Order ID`, `Order Date`, `Ship Date`, `Ship Mode`
- **Customer:** `Customer ID`, `Customer Name`, `Segment`
- **Geography:** `Country/Region`, `Region`, `State`, `City`, `Postal Code`
- **Product:** `Product ID`, `Product Name`, `Category`, `Sub-Category`
- **Metrics:** `Sales`, `Quantity`, `Discount`, `Profit`
- **Prepared attributes:** `Profit Margin`, `Shipping Duration`, `Order Year`, `Order Month`, `Order Quarter`, `Order Year-Month`, `Profitability Category`, `Discount Band`, and other classification flags

### Baseline figures

| KPI | Value |
|---|---:|
| Total Sales | $2,297,200.86 |
| Total Profit | $286,397.02 |
| Total Quantity | 37,873 |
| Total Orders | 5,009 |
| Total Customers | 793 |
| Overall Profit Margin | 12.47% |

Overall Profit Margin is calculated as **Total Profit / Total Sales**, rather than averaging the row-level `Profit Margin` column.

## Tools and Technologies

- **Microsoft Power BI Desktop** — data model, DAX measures, report pages, and visualizations
- **Power Query (M)** — data profiling, type management, transformations, reference queries, deduplication, and merge operations
- **DAX** — KPI calculations and time intelligence
- **CSV** — primary data source

## Data Preparation

The source data was already prepared before Power BI. Power Query was used for validation and model preparation rather than repeating a full cleaning process.

Key preparation steps included:

1. Imported `cleaned_superstore.csv` and created a staging query named `stg_Superstore`.
2. Reviewed column quality, distribution, and profiling across the full dataset.
3. Set appropriate data types for dates, numeric measures, flags, and text identifiers.
4. Converted postal codes to text and padded four-digit ZIP codes with a leading zero. The 11 missing postal codes were retained as null rather than replaced with invented values.
5. Created dimension queries using **Reference** from the staging query.
6. Removed duplicate dimension records using the relevant combination of descriptive columns.
7. Created surrogate keys in the dimensions and merged those keys into the fact table.
8. Disabled load for the staging query so that it does not become an additional model table.

### Product key consideration

The file contains **1,862 distinct Product IDs** but **1,894 distinct Product ID + Product Name combinations**. Some Product IDs are associated with more than one product name. To avoid incorrectly combining those records, the product dimension and fact-table merge use the **Product ID + Product Name combination** when identifying the product record.

The surrogate keys were generated in Power Query after sorting. This is suitable for the current refresh-based project workflow, but generated index keys should be persisted or managed upstream for a production model that requires stable keys across independent or incremental loads.

## Data Model

The report uses a star-schema design with one fact table and five dimensions.

```mermaid
flowchart TB
    DC[DimCustomer] -->|1 to many| FS[(FactSales)]
    DP[DimProduct] -->|1 to many| FS
    DG[DimGeography] -->|1 to many| FS
    DSM[DimShipMode] -->|1 to many| FS
    DD[DimDate] -->|Active: Order Date| FS
    DD -.->|Inactive: Ship Date| FS
```

### Tables

| Table | Purpose |
|---|---|
| `FactSales` | Transaction-level sales, profit, quantity, discount, dates, order ID, and dimension keys |
| `DimDate` | Calendar attributes used for year, quarter, month, and time-intelligence analysis |
| `DimCustomer` | Customer ID, customer name, segment, and CustomerKey |
| `DimProduct` | Product ID, product name, category, sub-category, and ProductKey |
| `DimGeography` | Country, region, state, city, cleaned postal code, and GeographyKey |
| `DimShipMode` | Shipping method and ShipModeKey |
| `stg_Superstore` | Staging query; load disabled |

### Relationship design

- Dimension-to-fact relationships use **one-to-many (1:*)** cardinality.
- Cross-filter direction is **Single**, from dimensions to `FactSales`.
- `DimDate[Date]` to `FactSales[Order Date]` is the active date relationship.
- `DimDate[Date]` to `FactSales[Ship Date]` is an inactive relationship, available for measures that explicitly activate it with `USERELATIONSHIP`.
- The fact table retains one row per order line; duplicate fact rows are not removed.

## DAX Measures

The report includes the following core measures and supporting metrics:

| Measure | Purpose |
|---|---|
| `Total Sales` | Sum of sales |
| `Total Profit` | Sum of profit |
| `Total Quantity` | Sum of quantity |
| `Total Orders` | Distinct count of order IDs |
| `Total Customers` | Distinct count of customer keys |
| `Total Products` | Distinct count of product keys (Product ID + Product Name combinations) |
| `Order Lines` | Number of fact rows |
| `Profit Margin %` | Total Profit divided by Total Sales |
| `Average Order Value` | Total Sales divided by Total Orders |
| `Average Discount %` | Average row-level discount |
| `Average Shipping Days` | Average shipping duration at row level |
| `Loss Making Lines` | Number of order lines with negative profit |
| `Sales YTD` | Year-to-date sales using the active order-date relationship |
| `Sales Previous Year` | Sales for the comparable period in the previous year |
| `Sales YoY Growth %` | Year-over-year sales growth |
| `Profit Previous Year` | Profit for the comparable period in the previous year |
| `Sales by Ship Date` | Sales evaluated using the inactive ship-date relationship |
| `Average Sales per Customer` | Total Sales divided by Total Customers |
| `Average Shipping Days per Order` | Average shipping duration after aggregating at Order ID level |
| `Total States` | Distinct count of states in the current filter context |

### Example DAX

```dax
Total Sales =
SUM(FactSales[Sales])
```

```dax
Total Profit =
SUM(FactSales[Profit])
```

```dax
Total Orders =
DISTINCTCOUNT(FactSales[Order ID])
```

```dax
Profit Margin % =
DIVIDE([Total Profit], [Total Sales])
```

```dax
Sales Previous Year =
CALCULATE(
    [Total Sales],
    SAMEPERIODLASTYEAR(DimDate[Date])
)
```

```dax
Sales YoY Growth % =
DIVIDE(
    [Total Sales] - [Sales Previous Year],
    [Sales Previous Year]
)
```

```dax
Sales by Ship Date =
CALCULATE(
    [Total Sales],
    USERELATIONSHIP(DimDate[Date], FactSales[Ship Date])
)
```

## Report Pages

The report includes six analytical pages and one hidden report-tooltip page.

| Page | Main content |
|---|---|
| **01 — Executive Overview** | Sales, profit, orders, customers, profit margin, monthly sales trend, sales by category, profit by region, and high-level slicers |
| **02 — Sales & Profitability** | Profit by sub-category, monthly profit trend, discount-versus-profit scatter plot, and category/sub-category profitability matrix |
| **03 — Customer & Product Analysis** | Sales contribution by customer segment, Top 10 customers, Top 10 products, and product performance matrix |
| **04 — Regional & Operations** | Sales by state map, sales by region, average shipping duration by ship mode, order distribution by ship mode, and regional performance matrix |
| **05 — Product & Order Details** | Product-level drill-through page with KPI cards, yearly sales, profit by region, and transaction-level order details |
| **06 — Executive Insights** | Five key findings and management recommendations |
| **Hidden — Tooltip - Subcategory** | Custom report-page tooltip showing sales, profit, and profit margin for the selected sub-category |

## Key Business Insights

The following findings are calculated from the supplied CSV without report filters.

### 1. Revenue growth is outpacing profit growth

- 2019 sales: **$733,215.26**, up **20.36%** compared with 2018.
- 2019 profit: **$93,439.27**, up **14.24%** compared with 2018.
- Profit margin decreased from **13.43%** in 2018 to **12.74%** in 2019.

**Interpretation:** Revenue increased faster than profit, so the business should examine the drivers of margin compression.

### 2. Furniture has a comparatively weak profit margin

- Furniture sales: **$742,000** (approximately).
- Furniture profit margin: **2.49%**.
- Furniture contributed approximately **6.44%** of total profit.

**Interpretation:** Pricing, discounting, product mix, and costs in Furniture deserve further investigation.

### 3. Tables is the largest loss-making sub-category

| Sub-category | Total Profit |
|---|---:|
| Tables | -$17,725.48 |
| Bookcases | -$3,472.56 |
| Supplies | -$1,189.10 |

**Interpretation:** Tables is the largest loss contributor among the listed sub-categories and merits a focused review.

### 4. High-discount order lines are associated with negative profit

For order lines with a discount **above 20%**:

- Order lines: **1,393** (approximately **13.94%** of all order lines).
- Sales: **$362,770.15**.
- Profit: **-$135,376.06**.
- Aggregate profit margin: **-37.32%**.

**Interpretation:** High-discount transactions are associated with substantial losses. This is an association in the observed data, not proof that discounting alone caused the losses.

### 5. Central has the lowest regional profit margin

- Central sales: **$501,239.89**.
- Central profit: **$39,706.36**.
- Central profit margin: **7.92%**.

**Interpretation:** Central has the lowest profit margin among the four regions and should be investigated for differences in product mix, discounting, and order characteristics.

### Additional seasonal observation

Orders placed in Q4 account for approximately **38.22%** of total sales. This can inform inventory and operational planning, but should be reviewed alongside capacity and seasonality data before making decisions.

## Interactive Features and Security

- **Slicers:** Year, region, segment, category, and shipping mode filters across relevant pages.
- **Bookmarks:** A `Reset Filters` bookmark and button on the Executive Overview page.
- **Drill-through:** Product selection can navigate to the Product & Order Details page.
- **Report-page tooltip:** A hidden sub-category tooltip page shows contextual KPIs.
- **Row-Level Security:** Four regional roles were created in Power BI Desktop:
  - `RLS_East`
  - `RLS_West`
  - `RLS_Central`
  - `RLS_South`

The roles filter `DimGeography[Region]`. Desktop role testing can be performed using **Modeling → View as**. For real users, publish the model to Power BI Service and assign users or groups to the appropriate roles in the semantic model's Security settings. Desktop role creation alone does not assign service users.

## Refresh and Performance

- The source is a local CSV file and can be refreshed manually in Power BI Desktop.
- Keep the CSV at the configured path, or update the path through **File → Options and settings → Data source settings** if it is moved.
- Scheduled refresh in Power BI Service requires the file to be reachable by the service, typically through a properly configured on-premises data gateway for a local file, together with valid credentials and refresh settings.
- The staging query has load disabled, dimension tables are separated from the fact table, and relationships use single-direction filtering.
- Key columns can be hidden from Report View to keep the field list easier to use while retaining them in the model.
- Performance Analyzer is available in Power BI Desktop to inspect visual query and rendering times.

## Project Structure

A recommended repository structure is:

```text
Superstore_Business_Intelligence/
│
├── Dataset/
│   └── cleaned_superstore.csv
│
├── PowerBI/
│   └── Superstore_Analytics.pbix
│
├── Documentation/
│   └── Project_Documentation.pdf
│
└── README.md
```

Only include files that you are permitted to redistribute. If the dataset license or source terms restrict redistribution, provide source instructions rather than committing the raw data.

## How to Open the Project

1. Download or clone this repository.
2. Open `PowerBI/Superstore_Analytics.pbix` in Power BI Desktop.
3. If Power BI cannot find the CSV, open **File → Options and settings → Data source settings** and update the file path to `Dataset/cleaned_superstore.csv`.
4. Select **Home → Refresh**.
5. Use the report tabs to explore the pages. On the Customer & Product Analysis page, right-click a product data point and use **Drill through → Product & Order Details**.
6. To test regional security roles in Desktop, use **Modeling → View as** and select one of the regional roles.

## Known Limitations

1. **Multiple data sources:** Not implemented. The model uses one CSV source, with the dimension queries derived from that source. This assignment requirement remains outstanding.
2. **Power BI Service deployment:** This README does not claim that the report has been published to a Power BI workspace or that service users have been assigned to RLS roles.
3. **Scheduled refresh:** A refresh strategy is documented, but scheduled refresh requires a reachable data source and the appropriate gateway/service configuration.
4. **Surrogate key persistence:** Index-based surrogate keys are generated during Power Query refresh. For a production environment with independent or incremental data loads, use persistent keys managed upstream.
5. **Shipping performance scope:** `Shipping Duration` measures the difference between Order Date and Ship Date. It is not delivery transit time and cannot establish whether an order arrived on time because actual delivery and promised delivery dates are not present in this dataset.
6. **Discount interpretation:** The negative profit observed for high-discount lines is an association and should not be presented as proof of causation.

---

## Conclusion

This project demonstrates a practical Power BI workflow covering data preparation, dimensional modeling, DAX measures, time intelligence, interactive reporting, drill-through, custom tooltips, and regional row-level security. The report provides a consolidated view of Superstore performance and highlights areas that warrant further business investigation.

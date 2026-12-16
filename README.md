# Maven Toys — Retail Sales, Profitability & Inventory Analysis
> *An end-to-end retail data analysis project using Microsoft Excel, Power Query, Power Pivot, DAX, and interactive dashboards to analyze sales performance, profitability, product performance, store performance, and inventory conditions.*

---

## 1. Project Overview

**Context:** Maven Toys is a toy retailer operating across multiple stores in Mexico, selling 35 products across five categories: Toys, Art & Crafts, Electronics, Games, and Sports & Outdoors. The dataset contains sales transactions, product details, store information, and inventory records.

**Problem Statement:** The data was spread across multiple tables, making it difficult to obtain a comprehensive view of sales performance, profitability, store performance, and inventory conditions. The goal was to build an analytical solution that could help identify top-performing products, evaluate store performance, track monthly sales trends, and monitor inventory levels.

**Approach:** I used Power Query to clean and transform the source data, reviewed the Data Dictionary, and prepared the Calendar table for time-based analysis. I then built a relational data model in Power Pivot consisting of five connected tables: Sales, Products, Stores, Inventory, and Calendar. Using DAX, I developed KPI measures, created PivotTables for detailed business analysis, and built an interactive Excel dashboard featuring five charts, six KPI cards, and four slicers to explore business performance.

**Outcome:** A completed interactive Excel dashboard showing $14.44 M in total revenue, $4.01 M in gross profit, and a 27.79% gross profit margin, alongside sales, product, store, and inventory performance insights.

---

## 2. The Data

**Dataset:** [Mexico Toy Sales](https://mavenanalytics.io/data-playground/mexico-toy-sales) from Maven Analytics.

The dataset contains retail sales, product, store, and inventory information for a toy retailer operating in Mexico.

### Original Dataset Files

- `sales.csv` — Contains individual sales transaction records.
- `products.csv` — Contains product information, including product names, categories, costs, and selling prices.
- `stores.csv` — Contains store information, including store names, cities, locations, and opening dates.
- `inventory.csv` — Contains current stock quantities for each product at each store.
- `calendar.csv` — Contains a continuous list of dates.
- `data_dictionary.csv` — Provides descriptions and explanations of the dataset fields.

### Key Columns

- **Sales:** `Sale_ID`, `Date`, `Store_ID`, `Product_ID`, `Units`.
- **Products:** `Product_ID`, `Product_Name`, `Product_Category`, `Product_Cost`, `Product_Price`.
- **Stores:** `Store_ID`, `Store_Name`, `Store_City`, `Store_Location`, `Store_Open_Date`.
- **Inventory:** `Store_ID`, `Product_ID`, `Stock_On_Hand`.
- **Calendar:** `Date`.

**Analysis Period:** January 2022 – September 2023.

**Dataset License:** Public Domain, as stated on the [original dataset page](https://mavenanalytics.io/data-playground/mexico-toy-sales).

---

## 3. Project Objectives

The main objectives of this project are:

- **Sales Performance Analysis:** Understand how the business performs in terms of sales and revenue over time.
- **Profitability Analysis:** Analyze Cost of Goods Sold (COGS), gross profit, and gross profit margin to understand business profitability.
- **Product Performance Analysis:** Identify which products and categories generate the most revenue and profit.
- **Store Performance Analysis:** Compare sales performance across different stores and identify the best and lowest-performing stores.
- **Inventory Analysis:** Understand how much stock is available across stores and product categories compared to the number of units sold.
- **Interactive Reporting:** Build an interactive Excel dashboard to make business performance easier to monitor and explore through KPIs, charts, and slicers.

---

## 4. Tools & Technologies

- **Microsoft Excel:** Used to analyze data, create PivotTables, charts, and build the interactive dashboard.
- **Power Query:** Used to clean, transform, and prepare the source data.
- **Power Pivot:** Used to build the data model and connect related tables.
- **DAX (Data Analysis Expressions):** Used to create measures and calculate key business KPIs.
- **PivotTables & Slicers:** Used to summarize data and interactively explore business performance.

---

## 5. Data Workflow

```text
[Raw Source Data — Sales, Products, Stores, Inventory, Calendar]
      ↓
[Power Query — Data Profiling, Cleaning, and Transformation]
      ↓
[Power Pivot & DAX — Build Data Model, Create Relationships and KPI Measures]
      ↓
[PivotTables — Overall, Monthly, Product, Store, and Inventory Analysis]
      ↓
[Dashboard — 6 KPI Cards, 5 Charts, and 4 Interactive Slicers]
```

1. **Source:** Five data tables provided in the original dataset: `sales`, `products`, `stores`, `inventory`, and `calendar`. The `data_dictionary` was also used as a reference for understanding the data fields.

2. **Data Preparation:** Each source table was cleaned and prepared using Power Query. I checked the number of rows, column values, distinct and unique values, empty cells, and errors. I also checked and fixed incorrect data types, such as text, number, and date formats. Inconsistent text, spelling mistakes, punctuation, and city names were corrected where needed. I used Trim to remove extra spaces. To ensure data quality, I checked that values across related tables matched correctly.

3. **Transformation:** Added four calculated columns to the Sales table: `Revenue`, `COGS`, `Gross_Profit`, and `Gross_Profit_Margin` to support sales and profitability analysis. I also added `Gross_Profit_Per_Unit` to the Products table to calculate profit per product unit. The Calendar table was prepared with `Year`, `Quarter`, `Month`, `Month_Name`, `Day`, and `Day_Name` columns to support time-based analysis.

4. **Data Modeling:** Used Power Pivot to build a relational data model consisting of five connected tables: `sales`, `products`, `stores`, `inventory`, and `calendar`. Created relationships between the tables and developed DAX measures for key business KPIs.

5. **Analysis:** Created PivotTables to analyze overall business performance, monthly trends, product performance, store performance, and inventory conditions.

6. **Output:** Built an interactive Excel dashboard featuring six KPI cards, five charts, and four slicers to explore sales, profitability, product, store, and inventory performance.

---

## 6. Data Model & Schema

The data model uses a **Fact Constellation Schema**, consisting of two fact tables (`sales` and `inventory`) and three dimension tables (`products`, `stores`, and `calendar`).

The model connects related tables through key columns, allowing sales, profitability, product, store, and inventory data to be analyzed together.

### Data Model Overview

| **Table** | **Role** | **Key Fields** |
|-----------|----------|----------------|
| Sales | Fact Table | Sale_ID, Date, Store_ID, Product_ID, Units, Revenue, COGS, Gross_Profit, Gross_Profit_Margin |
| Inventory | Fact Table | Store_ID, Product_ID, Stock_On_Hand |
| Products | Dimension | Product_ID, Product_Name, Product_Category, Product_Cost, Product_Price, Gross_Profit_Per_Unit |
| Stores | Dimension | Store_ID, Store_Name, Store_City, Store_Location, Store_Open_Date |
| Calendar | Dimension | Date, Year, Quarter, Month, Month_Name, Day, Day_Name |

### Relationship Map

| From Table | Join Key | To Table | Relationship |
|------------|----------|----------|--------------|
| `Calendar` | `Date` | `Sales` | One-to-Many |
| `Products` | `Product_ID` | `Sales` | One-to-Many |
| `Stores` | `Store_ID` | `Sales` | One-to-Many |
| `Products` | `Product_ID` | `Inventory` | One-to-Many |
| `Stores` | `Store_ID` | `Inventory` | One-to-Many |

### Data Model Diagram

![Data Model Schema](images/data-model.png)

---

## 7. KPI Definitions & DAX Measures

The following 10 DAX measures were created in Power Pivot to calculate key business performance indicators and support sales, profitability, and inventory analysis.

### KPI Definitions

| **KPI** | **Calculation** | **Description** |
|---------|----------------|-----------------|
| Total Revenue | SUM(Sales[Revenue]) | Total sales revenue |
| Total COGS | SUM(Sales[COGS]) | Total cost of goods sold |
| Total Gross Profit | SUM(Sales[Gross_Profit]) | Revenue minus COGS |
| Gross Profit Margin | Total Gross Profit / Total Revenue | Percentage of revenue retained as gross profit |
| Units Sold | SUM(Sales[Units]) | Total quantity of products sold |
| Total Transactions | DISTINCTCOUNT(Sales[Sale_ID]) | Number of distinct transactions |
| Average Selling Price | Total Revenue / Units Sold | Average revenue per unit sold |
| Average Transaction Value | Total Revenue / Total Transactions | Average revenue generated per transaction |
| Total Stock | SUM(Inventory[Stock_On_Hand]) | Total inventory units |
| Stock to Sales Ratio | Total Stock / Units Sold | Current inventory units relative to total units sold |

### DAX Measures

**Total Revenue**

```dax
Total Revenue =
SUM(Sales[Revenue])
```

**Total COGS**

```dax
Total COGS =
SUM(Sales[COGS])
```

**Total Gross Profit**

```dax
Total Gross Profit =
SUM(Sales[Gross_Profit])
```

**Gross Profit Margin**

```dax
Gross Profit Margin =
DIVIDE(
    [Total Gross Profit],
    [Total Revenue]
)
```

**Units Sold**

```dax
Units Sold =
SUM(Sales[Units])
```

**Total Transactions**

```dax
Total Transactions =
DISTINCTCOUNT(Sales[Sale_ID])
```

**Average Selling Price**

```dax
Average Selling Price =
DIVIDE(
    [Total Revenue],
    [Units Sold]
)
```

**Average Transaction Value**

```dax
Average Transaction Value =
DIVIDE(
    [Total Revenue],
    [Total Transactions]
)
```

**Total Stock**

```dax
Total Stock =
SUM(Inventory[Stock_On_Hand])
```

**Stock to Sales Ratio**

```dax
Stock to Sales Ratio =
DIVIDE(
    [Total Stock],
    [Units Sold]
)
```

### Overall KPI Results

| **Metric** | **Result** |
|------------|------------|
| Total Revenue | $14,444,572.35 |
| Total COGS | $10,430,543.35 |
| Total Gross Profit | $4,014,029.00 |
| Gross Profit Margin | 27.79% |
| Units Sold | 1,090,565 |
| Total Transactions | 829,262 |
| Average Selling Price | $13.25 |
| Average Transaction Value | $17.42 |
| Total Stock | 29,742 |
| Stock to Sales Ratio | 2.73% |

---

## 8. Analysis & Business Findings


### 8.1 Overall Business Performance

Overall Business Performance provides a summary of the business's sales performance and profitability, including total revenue, COGS, gross profit, gross profit margin, units sold, transaction volume, and average transaction values.

**Key Findings**

The business generated **$14.44 million in total revenue** and **$4.01 million in gross profit**, with an overall gross profit margin of **27.79%**. A total of **1,090,565 units** were sold across **829,262 transactions**. The average selling price was **$13.25 per unit**, while the average transaction value was **$17.42 per transaction**.


### 8.2 Monthly Sales Analysis

Monthly Analysis evaluates revenue, COGS, gross profit, gross profit margin, units sold, and transaction volume over time.

**Key Findings**

**Highest Revenue Months**

- March 2023 recorded revenue of **$883,515.64**.
- December 2022 recorded revenue of **$877,203.69**.

**December 2022 vs March 2023**

| **Metric** | **December 2022** | **March 2023** |
|---|---:|---:|
| Revenue | $877,203.69 | $883,515.64 |
| COGS | $631,125.69 | $651,606.64 |
| Gross Profit | $246,078.00 | $231,909.00 |

Although March 2023 generated approximately **$6,311.95** more revenue than December 2022, COGS increased by approximately **$20,480.95**. As a result, gross profit decreased by approximately **$14,169.00**.

**Key Insight**

Higher revenue does not necessarily result in higher gross profit. Cost management is an important factor when evaluating monthly business performance.


### 8.3 Product Performance Analysis

Product Performance Analysis evaluates revenue and profitability across product categories and individual products to identify the best-performing categories and products.

**Key Findings**

**Revenue by Product Category**

- Toys generated the highest revenue at **$5,093,241.00**.
- Art & Crafts ranked second with **$2,705,364.26**.
- Electronics ranked third with **$2,246,771.25**.

**Gross Profit Margin by Category**

| **Product Category** | **Gross Profit Margin** |
|---|---:|
| Electronics | 44.57% |
| Games | 30.27% |
| Art & Crafts | 27.85% |
| Sports & Outdoors | 23.28% |
| Toys | 21.20% |

**Top 3 Products by Revenue**

| **Product** | **Revenue** |
|---|---:|
| Lego Bricks | $2,388,882.63 |
| Colorbuds | $1,564,476.32 |
| Magic Sand | $968,962.02 |

**Key Insight**

Toys generated the highest revenue but had the lowest gross profit margin. In contrast, Electronics achieved the highest gross profit margin at **44.57%**, despite ranking third in revenue. This shows that high revenue does not always mean high profitability, so both metrics should be considered when making product decisions.


### 8.4 Store Performance Analysis

Store Performance Analysis compares revenue across 50 stores to identify the highest- and lowest-performing stores.

**Key Findings**

**Top 3 Stores by Revenue**

| **Store** | **Total Revenue** |
|---|---:|
| Maven Toys Ciudad de Mexico 2 | $554,553.43 |
| Maven Toys Guadalajara 3 | $449,354.91 |
| Maven Toys Ciudad de Mexico 1 | $433,556.21 |

**Bottom 3 Stores by Revenue**

| **Store** | **Total Revenue** |
|---|---:|
| Maven Toys Campeche 2 | $206,055.23 |
| Maven Toys La Paz 1 | $210,897.83 |
| Maven Toys Cuernavaca 1 | $221,587.26 |

**Product Category Performance Across Selected Stores**

To better understand store performance, six stores were selected for a more detailed analysis: the three stores with the highest revenue and the three stores with the lowest revenue.

- **Toys** generated the highest revenue in all six selected stores.
- **Electronics** recorded the highest Gross Profit Margin in all six stores, ranging from **37.45% to 46.59%**.
- **Electronics** generated the highest Gross Profit in Ciudad de Mexico 2, Guadalajara 3, and Campeche 2.
- **Toys** generated the highest Gross Profit in Ciudad de Mexico 1, La Paz 1, and Cuernavaca 1.

**Validation Across All 50 Stores**

To determine whether the findings from the six selected stores were consistent across the business, product category performance was further examined across all 50 stores.

**1. Highest Revenue Category**

Toys generated the highest revenue in most stores. However, two exceptions were identified:

| **Store** | **Highest Revenue Category** |
|---|---|
| Maven Toys Mexicali 1 | Electronics |
| Maven Toys Morelia 1 | Games |

**2. Highest Gross Profit Margin**

Electronics recorded the highest Gross Profit Margin across all 50 stores, indicating that it consistently generated the highest gross profit percentage relative to revenue among all product categories.

**3. Highest Gross Profit Category**

The category generating the highest gross profit varied across stores. While Toys and Electronics led in many locations, five stores recorded their highest gross profit from other categories:

| **Store** | **Highest Gross Profit Category** |
|---|---|
| Maven Toys Morelia 1 | Games |
| Maven Toys Campeche 1 | Sports & Outdoors | 
| Maven Toys Chihuahua 2 | Sports & Outdoors |
| Maven Toys Monterrey 3 | Games |
| Maven Toys Pachuca 1 | Art & Crafts |

**Key Insight**

Toys was the main revenue driver in most stores, while Electronics consistently achieved the highest Gross Profit Margin across all 50 stores. However, the category generating the highest Gross Profit varied by store.

These findings show that higher revenue does not always mean higher gross profit. Both revenue and profitability should be considered when evaluating store performance and making product decisions. Each store may also need a different product and inventory strategy based on its performance.


### 8.5 Inventory Analysis

Inventory Analysis evaluates stock distribution across stores and product categories, and compares available stock with sales volume to understand inventory conditions.

**Key Findings**

**Inventory Overview**

The inventory data contains **1,593 stock records** with a total of **29,742 units** across 50 stores. Of these records, 77 had zero stock and 1,516 had nonzero stock.

**Stock Distribution**

- **By Store:** Maven Toys Ciudad de Mexico 2 had the highest stock with **915 units**, while Maven Toys Guanajuato 1 had the lowest with **367 units**.
- **By Product:** Deck Of Cards had the highest stock with **2,738 units**, while Jenga had the lowest with **181 units**.
- **By Category:** Art & Crafts had the largest stock with **8,635 units**, while Electronics had the smallest with **2,418 units**.

**Stock vs Sales Analysis**

The Stock to Sales Ratio was used to compare current stock with cumulative units sold.

| **Product Category** | **Total Stock** | **Units Sold** | **Stock to Sales Ratio** |
|---|---:|---:|---:|
| Art & Crafts | 8,635 | 325,574 | 2.65% |
| Toys | 7,553 | 267,200 | 2.83% |
| Games | 6,155 | 194,673 | 3.16% |
| Sports & Outdoors | 4,981 | 169,043 | 2.95% |
| Electronics | 2,418 | 134,075 | 1.80% |
| **Grand Total** | **29,742** | **1,090,565** | **2.73%** |

**Additional Findings**

- **By Store:** Merida 1 had the highest Stock to Sales Ratio at **3.99%**, while Guanajuato 1 had the lowest at **1.48%**.
- **By Store and Product Category:** Morelia 1 — Art & Crafts recorded the highest ratio at **10.19%**, while Mexicali 1 — Electronics recorded the lowest at **0.66%**.
- Electronics had the lowest Stock to Sales Ratio in 30 stores, while Games had the highest ratio in 16 stores.

**Key Insight**

Art & Crafts held the largest share of total inventory, while Electronics had the lowest Stock to Sales Ratio. Games recorded the highest ratio at the category level.

These differences show that inventory levels vary across products, categories, and stores. Therefore, stock should be evaluated together with sales volume when reviewing inventory distribution.

---


## 9. Interactive Dashboard

An interactive Excel dashboard was developed to provide a consolidated view of Maven Toys' business performance.

### Dashboard KPI Cards

The dashboard displays six key metrics:

**Financial KPIs**
- Total Revenue
- Total COGS
- Total Gross Profit
- Gross Profit Margin

**Inventory KPIs**
- Total Stock
- Stock to Sales Ratio

### Dashboard Preview

![Maven Toys Interactive Dashboard](images/dashboard.png)

### Dashboard Visualizations

| **Visualization** | **Purpose** |
|---|---|
| Monthly Revenue & Gross Profit Trend | Analyze monthly sales and profitability trends |
| Revenue Distribution by Product Category | Compare revenue contribution across categories |
| Top 10 Store Performance | Identify the highest-revenue stores |
| Top 5 Best-Selling Products | Identify products with the highest units sold |
| Stock to Sales Ratio by Product Category | Compare inventory ratios across product categories |

### Interactive Slicers

Four slicers were implemented:

- Year
- Month
- Store
- Product Category

The slicers allow users to explore business performance under different filter contexts.

The Top 10 Store chart is intentionally independent of the Store slicer while remaining responsive to Year, Month, and Product Category filters. This preserves its role as a store performance benchmark.

---


## 10. Business Recommendations

Based on the analysis findings, the following actions are suggested:

| **Area** | **Key Findings** | **Recommendation** |
|---|---|---|
| Sales & Profitability | March 2023 recorded the highest revenue, but its gross profit was lower than December 2022 due to higher COGS. | Monitor COGS alongside revenue to ensure that revenue growth translates into higher gross profit. |
| Product Profitability | Toys generated the highest revenue but had the lowest Gross Profit Margin at 21.20%. Meanwhile, Electronics achieved the highest margin at 44.57%. | Review product costs, pricing strategies, and profitability across categories to identify opportunities to improve margins while maintaining sales performance. |
| Store Performance | Toys generated the highest revenue in most stores, while the category generating the highest Gross Profit differed across locations. | Evaluate each store's sales and profitability patterns to identify opportunities and develop product strategies based on local performance. |
| Inventory Management | Stock to Sales Ratios varied across product categories and stores. Games recorded the highest category-level ratio at 3.16%, while Electronics had the lowest at 1.80%. | Review categories with relatively higher Stock to Sales Ratios to determine whether inventory allocation or replenishment policies need adjustment. |

These recommendations are analytical suggestions and should be validated against operational information such as purchasing lead times, demand forecasts, promotions, and stock movement.

---


## 11. Assumptions & Limitations

### Assumptions

The following assumptions were applied during the analysis:

- Each `Sale_ID` represents one transaction.
- Revenue is calculated by multiplying units sold by the product selling price.
- COGS is calculated by multiplying units sold by the product cost.
- Gross Profit is calculated as Revenue minus COGS.
- Gross Profit Margin is calculated as Gross Profit divided by Revenue.
- The Calendar table is used for date-based reporting and filtering.
- Stock to Sales Ratio is calculated as Total Stock divided by Units Sold.

### Limitations

The analysis has several limitations due to the available dataset:

- **Inventory Snapshot:** Inventory data represents stock levels at a specific point in time and does not show historical stock movements.
- **Stock to Sales Ratio:** This ratio compares current stock with cumulative units sold during the dataset period. It does not directly measure inventory turnover, days of inventory, or confirm overstock and stockout conditions.
- **Limited Business Context:** The dataset does not include information such as discounts, promotions, supplier lead times, or operating expenses. Therefore, their impact on sales and profitability cannot be evaluated.
- **No Customer-Level Data:** Customer information is not available, so customer behavior, retention, and lifetime value cannot be analyzed.
- **Profitability Scope:** Gross Profit only considers product costs (COGS) and does not include other operating expenses. Therefore, it does not represent net profit.

---


## 12. Future Enhancements

Several improvements can be made to expand the analysis and provide deeper business insights:

- **Inventory Analysis:** Include historical inventory data to analyze stock movements and inventory turnover over time.
- **Customer Analysis:** Add customer-level data to analyze customer behavior, retention, and Customer Lifetime Value (CLV).
- **Profitability Analysis:** Include operating expenses to provide a more complete view of business profitability, including net profit.
- **Sales Forecasting:** Apply forecasting methods to predict future sales trends and support demand planning.

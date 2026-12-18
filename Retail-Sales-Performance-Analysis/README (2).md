<p align="center">
  <img src="images/00_Banner.svg" alt="Retail Sales Performance Analysis banner" width="100%">
</p>

<h1 align="center">Retail Sales Performance Analysis</h1>
<p align="center"><b>SQL &nbsp;→&nbsp; Power BI &nbsp;→&nbsp; SQL Validation</b><br>An end-to-end retail analytics project for ABC Retail Group</p>

<p align="center">
  <img src="https://img.shields.io/badge/SQL-Data%20Source-blue" alt="SQL">
  <img src="https://img.shields.io/badge/Power%20BI-Dashboard-F2C811" alt="Power BI">
  <img src="https://img.shields.io/badge/DAX-Measures-orange" alt="DAX">
  <img src="https://img.shields.io/badge/Excel-KPI%20Check-217346" alt="Excel">
  <img src="https://img.shields.io/badge/Validation-KPIs%20Verified-brightgreen" alt="Validated">
</p>

---

## Quick Navigation

| 📂 Resource | 🔗 Link |
|---|---|
| Power BI dashboard file | [Power Bi Deshbord](Power%20Bi%20Deshbord/) |
| Dashboard screenshots | [images](images/) |
| Project presentation (15 slides) | [Retail_Sales_Dashboard_Presentation.pptx](Retail_Sales_Dashboard_Presentation.pptx) |
| Business Requirement Document (BRD) | [BRD folder](%28BRD%29-Business-Requirement-Document/) |
| Dataset | [Data-Set](Data-Set/) |
| Documentation (KPIs, DAX, SQL checks) | [Documentation](Documentation/) |

**Jump to:** [Overview](#project-overview) · [Business Questions](#business-questions-and-answers) · [Repository Structure](#repository-structure) · [Workflow](#project-workflow) · [Dataset](#dataset) · [KPI Definitions](#kpi-definitions) · [Dashboard Pages](#dashboard-pages-and-stories) · [Validation](#validation-and-accuracy) · [Insights](#key-insights-and-recommendations) · [Presentation](#project-presentation) · [Business Requirement Document](#business-requirement-document-brd) · [How to Open](#how-to-open-this-project)

---

## Project Overview

| Item | Detail |
|---|---|
| **Company** | ABC Retail Group |
| **Department** | Sales & Business Intelligence |
| **Project** | Retail Sales Performance Dashboard |
| **Role** | Junior Data Analyst |
| **Tools** | SQL, Power BI, DAX, Excel |
| **Dashboard** | 4 pages, 20 KPI cards, 15 charts |

**Objective:** Help management understand how the company is performing across **sales, profit, customers, products and sales channels**, and give them one dashboard to answer the key business questions.

**Headline result:** ₹5.07M gross revenue became **₹4.53M net revenue** after discounts, delivering **₹888.35K profit (19.62% margin)** from **100 orders** and **31 customers**.

---

## Business Questions and Answers

| # | Management question | Answer from the dashboard | Where to look |
|---|---|---|---|
| 1 | Which products generate the most sales? | **Laptop Pro 14** (1.99M) and **Smartphone X** (0.87M) lead by a wide margin | [Product Analysis](#2-product-analysis) |
| 2 | Which regions sell the most and the least? | Highest: **South 1.31M**. Lowest: **West 0.8M** | [Executive Overview](#1-executive-sales-overview) |
| 3 | What are total revenue and profit? | Revenue **5.07M** (gross), **4.53M** (net). Profit **888.35K** | [Executive Overview](#1-executive-sales-overview) |
| 4 | How does discounting affect profit? | Average discount is **10.75%**; it reduces gross 5.07M to net 4.53M (about 0.54M given away). Margin on net sales is 19.62% | [Executive Overview](#1-executive-sales-overview) |
| 5 | Which channel performs best? | **Marketplace** wins on sales (2.38M, 52.46%) and total profit (0.42M). **Store** has the best margin (about 24%) | [Sales Channel](#4-sales-channel-analysis) |
| 6 | Which customers purchase the most? | **Customer 016** (0.66M), then Customer 028 (0.48M) and Customer 011 (0.43M) | [Customer & Regional](#3-customer-and-regional-analysis) |
| 7 | Which categories are profitable? | All three: **Electronics 0.53M**, **Furniture 0.32M**, **Office Supplies 0.03M** | [Executive Overview](#1-executive-sales-overview) |
| 8 | Is monthly performance improving or declining? | Strongly seasonal: low in March (0.03M), builds to a **September peak (0.92M)**, drops in November (0.03M), recovers in December (0.28M) | [Executive Overview](#1-executive-sales-overview) |

> **Note on question 4:** the dashboard shows the average discount and the resulting margin. A deeper discount-band vs profit analysis (for example profit by 0-5%, 5-10%, 10-15% discount) is a planned next step.

---

## Repository Structure

```
Retail-Sales-Performance-Analysis/
├── README.md
├── Retail_Sales_Dashboard_Presentation.pptx  15-slide project presentation
├── images/                                   Dashboard screenshots and banner
├── Power Bi Deshbord/                        Power BI report (.pbix)
├── (BRD)-Business-Requirement-Document/      Business Requirement Document (PDF)
├── Data-Set/                                 Source dataset
└── Documentation/                            KPI and DAX reference, SQL validation, Excel KPI check
```

### Files and links

| Folder | File | What it contains |
|---|---|---|
| **BRD** | [Project Brief (English)](%28BRD%29-Business-Requirement-Document/Retail_Sales_Performance_Analysis_Project_Brief_EN.pdf) | Business requirement, questions, dataset, KPIs, dashboard requirements |
| **BRD** | [Project Brief (Hinglish)](%28BRD%29-Business-Requirement-Document/Retail_Sales_Performance_Analysis_Project_Brief.pdf) | Same document in Hinglish |
| **Documentation** | [KPI and DAX Measures Reference](Documentation/KPI_and_DAX_Measures_Reference.pdf) | All 22 measures with formulas, page used and dashboard value |
| **Documentation** | [SQL Validation Queries](Documentation/SQL_Validation_Queries.pdf) | SQL to re-calculate every KPI and chart, with a PASS/FAIL query |
| **Documentation** | [KPI Cards Excel Check](Documentation/KPI_Cards_Dashboard_Check.xlsx) | Excel workbook that recalculates the KPI cards and compares them with the dashboard |
| **Presentation** | [Retail_Sales_Dashboard_Presentation.pptx](Retail_Sales_Dashboard_Presentation.pptx) | 15-slide deck with dashboard screenshots, stories, insights and speaker notes |
| **Power BI** | [Power Bi Deshbord folder](Power%20Bi%20Deshbord/) | The `.pbix` dashboard file |
| **Dataset** | [Data-Set folder](Data-Set/) | Raw sales data used in the project |
| **Images** | [images folder](images/) | Screenshots of all 4 dashboard pages |

---

## Project Workflow

```
1. SQL           Extract and clean the sales data
      ↓
2. Power BI      Load data, build calculated measures (DAX), design 4 report pages
      ↓
3. SQL           Re-calculate every KPI and chart total to verify Power BI
      ↓
4. Excel         Independent KPI recalculation with PASS/FAIL against the dashboard
      ↓
5. Storytelling  Turn the verified numbers into business insights
```

1. **Extract and clean in SQL:** null checks, duplicate checks, and a profit consistency check.
2. **Model and visualise in Power BI:** calculated measures for revenue, discount, net sales, cost and profit.
3. **Validate in SQL:** every dashboard KPI was recomputed with SQL queries (see [SQL Validation Queries](Documentation/SQL_Validation_Queries.pdf)).
4. **Cross-check in Excel:** the [KPI Cards workbook](Documentation/KPI_Cards_Dashboard_Check.xlsx) gives a third, independent check.

---

## Dataset

The dataset has one row per sold line item with these columns:

| Column | Business purpose |
|---|---|
| Category, Sub_Category | Product classification |
| Product_Name | Product identification |
| Quantity | Units sold |
| Unit_Price_INR | Selling price per unit |
| Unit_Cost_INR | Cost per unit |
| Discount_Pct | Discount percentage |
| Order_ID | Order identification |
| Customer_Name | Customer identification |
| Date | Transaction date |
| City, State, Region | Customer geography |
| Sales_Channel | Online, Store or Marketplace |
| Payment_Method | Cash, Credit Card, Debit Card, Net Banking or UPI |

The dataset has no direct Revenue or Profit column, so these were created as calculated measures:

| Measure | Formula |
|---|---|
| Gross Revenue | Quantity × Unit_Price_INR |
| Discount Amount | Gross Revenue × Discount % |
| Net Sales | Gross Revenue − Discount Amount |
| Total Cost | Quantity × Unit_Cost_INR |
| Profit | Net Sales − Total Cost |

Dataset folder: [Data-Set](Data-Set/)

---

## KPI Definitions

Full DAX code: [KPI and DAX Measures Reference](Documentation/KPI_and_DAX_Measures_Reference.pdf)

| KPI | Definition | Value |
|---|---|---|
| Total Revenue | Gross revenue before discount | 5.07M |
| Net Revenue (Net Sales) | Revenue after discount | 4.53M |
| Total Cost | Quantity × unit cost | 3.64M |
| Total Profit | Net Sales − Total Cost | 888.35K |
| Profit Margin % | Total Profit ÷ Net Sales | 19.62% |
| Total Orders | Distinct Order_ID | 100 |
| Total Quantity Sold | Sum of quantity | 449 |
| Total Customers | Distinct customers | 31 |
| Repeat Customers | Customers with more than one order | 29 |
| Average Order Value | Net Sales ÷ Total Orders | 45.27K |
| Average Selling Price | Net Sales ÷ Quantity Sold | 10.08K |
| Avg Discount % | Average discount percentage | 10.75% |
| Total Products / Categories | Distinct products / categories | 12 / 3 |
| Loss Making Products | Products with negative profit | 0 |
| Online / Store / Marketplace Sales | Net Sales by channel | 1.00M / 1.15M / 2.38M |

---

## Dashboard Pages and Stories

### 1. Executive Sales Overview

<img src="images\01_Executive_Sales_Overview.png" alt="Executive Sales Overview" width="100%">

**KPI cards:** Total Revenue · Net Revenue · Total Profit · Profit Margin · Total Orders · Avg Discount %
**Charts:** Month by Net Revenue (with a seasonal background for January to December) · Region by Net Revenue · Category by Total Profit

#### The story
The business generated **5.07M in gross revenue**. After an average discount of **10.75%**, net revenue was **4.53M**, and the company kept **888.35K as profit, a healthy 19.62% margin**, across **100 orders**.

Sales are strongly **seasonal**. Revenue starts the year at about 0.2M a month, falls to **0.03M in March**, then climbs through May and June (0.45M, 0.50M). The real surge is **August to October (0.86M, 0.92M, 0.61M)**, which together bring about **2.39M, roughly 53% of annual net revenue**, with **September as the peak**. November collapses to **0.03M** before recovering to **0.28M** in December. This tells management when to build stock and run campaigns, and that the post-festive slump needs a plan.

Regionally the business is well balanced. **South (1.31M, 29%)** and **North (1.29M, 28.43%)** lead, followed by **East (1.12M, 24.83%)**, while **West (0.8M, 17.73%)** is the weakest region.

By category, **Electronics earns the most profit (0.53M)**, then **Furniture (0.32M)**, while **Office Supplies adds only 0.03M**.

---

### 2. Product Analysis

<img src="images/02_Product_Analysis.png" alt="Product Analysis" width="100%">

**KPI cards:** Total Products · Total Category · Total Quantity Sold · ASP · Total Cost · Loss Making Products · Loss Status
**Charts:** Category by Total Revenue · Sub-Category by Total Profit · Top 10 Products by Net Revenue · Loss-Making Products

#### The story
The portfolio is compact: **12 products in 3 categories**, **449 units sold** at an average selling price of **10.08K**, with a total cost of **3.64M**. The most important health check is positive: **there are no loss-making products**, so the Loss-Making Products table is empty and the status card reads "No Loss-Making Products".

The mix is heavily tilted towards **Electronics, which is 72.82% of revenue**, followed by **Furniture (25.77%)** and **Office Supplies (1.42%)**. In sub-categories, **Computers lead profit at 0.36M**, followed by **Chairs (0.20M)** and **Mobiles (0.12M)**.

One product dominates: **Laptop Pro 14 delivers 1.99M net revenue, about 44% of the company total**, far ahead of Smartphone X (0.87M). That is a strength but also a **concentration risk**. Furniture items (Office Chair, Ergonomic Chair, Bookshelf, Study Table) form a solid second pillar.

---

### 3. Customer and Regional Analysis

<img src="images/03_Customer_Regional_Analysis.png" alt="Customer and Regional Analysis" width="100%">

**KPI cards:** Total Customers · Repeat Customers · AOV
**Charts:** Top 10 Customers by Net Revenue · State by Net Revenue · Top 10 Cities by Net Revenue · Region by Net Revenue

#### The story
Customer loyalty is a clear strength. Of **31 customers, 29 are repeat buyers (about 94%)**, and the **average order value is 45.27K**.

Revenue is moderately concentrated. **Customer 016 alone contributes 0.66M**, and the top three customers (016, 028, 011) bring about **1.57M, roughly 35% of net revenue**.

Geographically, **Delhi leads with 0.64M**, followed by **Bihar (0.57M)** and **Tamil Nadu (0.55M)**. At city level, Delhi, Patna and Chennai are the top three. At the other end, **Karnataka (0.01M) and Rajasthan (0.00M) are almost untapped**, which points to a clear **expansion opportunity**. Regionally, South and North together deliver over 57% of net revenue.

---

### 4. Sales Channel Analysis

<img src="images/04_Sales_Channel_Analysis.png" alt="Sales Channel Analysis" width="100%">

**KPI cards:** Online Sales · Store Sales · Marketplace Sales · Net Revenue
**Charts:** Sales Channel Net Revenue · Channel Sales % · Total Profit by Sales Channel · Channel vs Payment Method

#### The story
**Marketplace is the biggest channel with 2.38M (52.46% of sales)**, followed by **Store (1.15M, 25.41%)** and **Online (1.00M, 22.13%)**.

Size is not the same as efficiency. **Store has the best profit margin, about 24%** (0.28M profit on 1.15M sales). Marketplace earns the most profit in absolute terms (**0.42M**) but at a lower margin of about 18%, and Online sits near 19% (0.19M on 1.00M).

Payment behaviour differs sharply by channel. **Marketplace is driven by UPI (887.8K) and Net Banking (666.5K)**, **Store is Cash-led (650.7K)**, and **Online leans on Debit Card (363.2K)**. Overall, **UPI is the most-used method (1.23M)**, ahead of Cash (1.04M).

---

## Validation and Accuracy

Every number on the dashboard was verified in more than one way:

| Check | How | Result |
|---|---|---|
| SQL re-calculation | [SQL Validation Queries](Documentation/SQL_Validation_Queries.pdf): each KPI and chart recomputed in SQL, plus a master PASS/FAIL query | KPIs matched |
| Excel re-calculation | [KPI Cards Excel Check](Documentation/KPI_Cards_Dashboard_Check.xlsx): KPI cards recalculated from raw data | KPIs matched |
| Internal consistency | Margin = 888.35K ÷ 4.53M = 19.62% · AOV = 4.53M ÷ 100 = 45.27K · ASP = 4.53M ÷ 449 = 10.08K | Consistent |
| Totals reconcile | Region, channel, category, state and month totals all add up to Net Revenue (differences are rounding only) | Consistent |

---

## Key Insights and Recommendations

| # | Insight | Recommendation |
|---|---|---|
| 1 | About **53%** of net revenue comes from **August to October** | Plan inventory and campaigns around these months; design a November retention offer |
| 2 | **Laptop Pro 14** is about **44%** of net revenue | Diversify with more Electronics and Furniture SKUs to reduce dependency |
| 3 | **Marketplace** brings volume, **Store** brings margin | Protect Marketplace volume, and push Store/Online mix to lift overall margin |
| 4 | **Karnataka and Rajasthan** are almost untapped | Launch regional campaigns and channel partnerships there |
| 5 | **94%** of customers are repeat buyers | Build loyalty and upsell programmes around top customers |
| 6 | **Office Supplies** contributes only 1.42% of revenue | Bundle with Electronics and Furniture, or review the range |
| 7 | **UPI** is the leading payment method | Run UPI-linked offers, especially on Marketplace |

---

## Project Presentation

A ready-to-present deck is included: [Retail_Sales_Dashboard_Presentation.pptx](Retail_Sales_Dashboard_Presentation.pptx) (open in PowerPoint, or import into Canva).

| Slides | Content |
|---|---|
| 1 to 4 | Title, objective and workflow, 8 business questions answered, executive summary |
| 5 to 8 | The four dashboard pages, each with a screenshot, the story and 3 key points |
| 9 to 12 | Full-size view of each dashboard page |
| 13 to 15 | Insights and recommendations, how the numbers were verified, thank you |

Speaker notes with the full story are written into every slide.

---

## Business Requirement Document (BRD)

The full BRD is available as PDF: [English](%28BRD%29-Business-Requirement-Document/Retail_Sales_Performance_Analysis_Project_Brief_EN.pdf) · [Hinglish](%28BRD%29-Business-Requirement-Document/Retail_Sales_Performance_Analysis_Project_Brief.pdf). Summary:

| Item | Detail |
|---|---|
| Company | ABC Retail Group |
| Department | Sales & Business Intelligence |
| Project | Retail Sales Performance Dashboard |
| Assigned by | Data Analytics Manager |
| Assigned to | Junior Data Analyst |

**Objective:** Management wants to understand how the company is performing in terms of sales, profit, customers, products and sales channels.

**Required dashboard pages**

| Page | Required visuals | Delivered |
|---|---|---|
| 1. Executive Sales Overview | Monthly sales trend (line chart), Region-wise sales (bar chart), Category-wise profit (donut chart) | Delivered, with an area chart for the monthly trend and a donut for region |
| 2. Product Analysis | Top 10 products by revenue, Category-wise sales, Sub-category-wise profit, Loss-making products | Delivered |
| 3. Customer & Regional Analysis | Top 10 customers, State-wise sales, City-wise revenue, Sales by region | Delivered |
| 4. Sales Channel Analysis | Online vs offline sales, Payment method analysis, Sales channel profitability | Delivered (channel sales, channel vs payment matrix, profit by channel) |

**Required KPIs (12):** Total Revenue, Total Net Sales, Total Cost, Total Profit, Profit Margin %, Total Orders, Total Quantity Sold, Total Customers, Average Order Value, Average Selling Price, Total Discount, Repeat Customers.

---

## How to Open This Project

1. Clone or download this repository.
2. Open the `.pbix` file from [Power Bi Deshbord](Power%20Bi%20Deshbord/) in **Power BI Desktop**.
3. If asked, point the data source to the file in [Data-Set](Data-Set/), then click **Refresh**.
4. Read the KPI formulas in [Documentation](Documentation/) and re-run the [SQL validation queries](Documentation/SQL_Validation_Queries.pdf) on your own database to confirm the numbers.

---

## Skills Demonstrated

SQL (data extraction, cleaning, validation) · Power BI (data modelling, dashboard design) · DAX (measures, calculated columns) · Excel (KPI cross-checking) · Business analysis (BRD, KPIs, storytelling) · Data validation and documentation

---

## Author

**[Pramod Kumar]** · Junior Data Analyst
[LinkedIn](www.linkedin.com/in/pramod-kumar-5485a3374) · [GitHub](https://github.com/PramodKuamrEric/Power-Bi-Projects) · [pramodkumarrajoriya11@gmail.com](mailto:your-email@example.com)

⭐ If you found this project useful, please star the repository.

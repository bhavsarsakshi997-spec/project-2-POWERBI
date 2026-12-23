##Projact Power BI Dashboard
https://drive.google.com/file/d/1uZSpu6KQiMaEOUDIwW0jTJpHzlwm25Mr/view?usp=drive_link


<div align="center">

# 🛍️ Myntra Sales & Product Analytics Dashboard

### An end-to-end, interactive Power BI report that turns raw e-commerce data into clear business decisions

<br>

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/Language-DAX-0A0A3C?style=for-the-badge)
![Power Query](https://img.shields.io/badge/ETL-Power%20Query-5B3A9E?style=for-the-badge)
![Domain](https://img.shields.io/badge/Domain-E--Commerce%20%2F%20Fashion%20%26%20Beauty-E86E3C?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-2E9E3F?style=for-the-badge)

<br>

<img src="images/home_page.png" alt="Dashboard Home Page" width="900">

</div>

---

## 📌 Table of Contents

1. [Project Overview](#1--project-overview)
2. [Business Problem & Objectives](#2--business-problem--objectives)
3. [Dashboard Preview](#3--dashboard-preview)
4. [Report Navigation (Home Page)](#4--report-navigation-home-page)
5. [Page 1 – Sales Overview (Deep Dive)](#5--page-1--sales-overview-deep-dive)
6. [Page 2 – Product Analysis (Deep Dive)](#6--page-2--product-analysis-deep-dive)
7. [Key Insights](#7--key-insights)
8. [Business Recommendations](#8--business-recommendations)
9. [KPIs & Measures Explained](#9--kpis--measures-explained)
10. [Data Model](#10--data-model)
11. [Data Preparation (Power Query)](#11--data-preparation-power-query)
12. [Design & UX Decisions](#12--design--ux-decisions)
13. [Tools & Technologies](#13--tools--technologies)
14. [Repository Structure](#14--repository-structure)
15. [How to Run This Project](#15--how-to-run-this-project)
16. [Skills Demonstrated](#16--skills-demonstrated)
17. [Future Improvements](#17--future-improvements)
18. [FAQ](#18--faq)
19. [Author & Contact](#19--author--contact)

---

## 1. 📖 Project Overview

Online fashion and beauty retail generates thousands of orders every day across many brands, product categories and cities. Looking at this data in raw tables makes it very hard to answer simple questions such as *"Which brand earns the most?"*, *"Which city tier should we focus on?"* or *"Are too many orders getting cancelled or returned?"*

This project solves that problem with a **three-page interactive Power BI report** built on Myntra sales data:

| Page | Purpose |
|---|---|
| 🏠 **Home** | Landing page with clean navigation to the analysis pages |
| 📊 **Sales Overview** | Understand *how much* is being sold, *where* and *by whom* (orders, revenue, city tiers, categories, brands) |
| 🧩 **Product Analysis** | Understand *what* is being sold (product mix, inventory by size, top products, brand revenue, order status) |

> 📅 **Data as of:** 11-Dec-2026

### What makes this dashboard useful

- ✅ **At-a-glance KPIs** for orders and revenue
- ✅ **Interactive slicers** for Brand, Category and City Tier
- ✅ **Cross-filtering** so every click updates the related visuals
- ✅ **Consistent corporate theme** (navy, purple and orange) with clean spacing
- ✅ **Story-driven layout**: summary first, details next

---

## 2. 🎯 Business Problem & Objectives

### Business problem
The business needs a single place to monitor sales performance, product mix and order fulfilment, without writing queries or opening spreadsheets.

### Objectives

| # | Objective | Answered by |
|---|---|---|
| 1 | Measure overall sales performance (orders and revenue) | KPI cards on Sales Overview |
| 2 | Identify which **city tiers** drive the most orders and revenue | City Tier donut and revenue chart |
| 3 | Find the **best-performing categories** | Orders by Category chart |
| 4 | Compare **brands** by orders and by revenue | Orders by Brand and Brand Performance charts |
| 5 | Understand the **product catalogue mix** | Product Distribution donut |
| 6 | Monitor **inventory by size** | Size-wise Inventory chart |
| 7 | Find the **top revenue-generating products** | Top 10 Products table |
| 8 | Track **order fulfilment health** (delivered, shipped, cancelled, returned) | Order Status donut |

---

## 3. 🖼️ Dashboard Preview

### 🏠 Home Page
<div align="center">
<img width="1257" height="706" alt="Screenshot 2026-12-14 004018" src="https://github.com/user-attachments/assets/370c64b3-55f9-41e1-a83f-2ed8abbc4f0c" />

</div>

<br>

### 📊 Sales Overview
<div align="center">
<img width="1267" height="712" alt="image" src="https://github.com/user-attachments/assets/973ceef1-a24b-4617-a582-56ab0608d0e6" />


</div>

<br>

### 🧩 Product Analysis
<div align="center">
<img width="1242" height="792" alt="Screenshot 2026-12-14 000107" src="https://github.com/user-attachments/assets/61145a3e-9ffb-41c7-90b4-2782852c25c2" />

</div>

---

## 4. 🧭 Report Navigation (Home Page)

The Home page works like the front door of the report. It shows the report title, the **"Data as of"** date, and two large cards that take the user straight to an analysis page.

| Element | What it does |
|---|---|
| **Sales Overview card** | Button with page navigation action to the *SALES OVERVIEW* page |
| **Product Analysis card** | Button with page navigation action to the *Product Analysis* page |
| **Header** | Shows the brand logo, report title and data refresh date |

**Why a Home page?** It gives first-time users a clear starting point, avoids clutter, and makes the report feel like a finished product instead of a collection of charts.

---

## 5. 📊 Page 1 – Sales Overview (Deep Dive)

This page answers: **"How is the business performing, and where are the orders coming from?"**

### 5.1 Layout

```
┌──────────────────────────────────────────────────────────────┐
│  Header: Logo | SALES OVERVIEW | Data as of 11-Dec-2026      │
├──────────┬──────────────┬──────────────┬─────────────────────┤
│ Slicers  │ Total Order  │ Total Revenue│ Orders by City Tier │
│ Brand    │    (KPI)     │    (KPI)     │      (Donut)        │
│ Category ├──────────────┴──────────────┴─────────────────────┤
│ City Tier│ Orders by Category (Column) │ Orders by Brand (Bar) │
└──────────┴─────────────────────────────┴───────────────────────┘
```

### 5.2 Slicers (left panel)

| Slicer | Field | Usage |
|---|---|---|
| **Brand Name** | Brand | Select one or many brands (for example Adidas, HRX, Levis, Nike) |
| **Category** | Product category | Filter by Dresses, Face Wash, Handbags, Heels, Kids Wear and more |
| **City Tier** | Tier 1 / Tier 2 / Tier 3 | Compare metro vs smaller cities |

All three slicers filter every visual on the page together, so you can answer questions like *"How many Nike orders came from Tier 2 cities in the Heels category?"* in a couple of clicks.

### 5.3 KPI Cards

| KPI | Value in default view | Meaning |
|---|---|---|
| **Total Order** | **124K** | Count of orders for the current slicer selection |
| **Total Revenue** | **875.05M** | Total revenue generated by those orders |

### 5.4 Visual-by-visual explanation

#### 🍩 Total Orders by City Tier
| City Tier | Orders | Share |
|---|---|---|
| Tier 2 | 62K | **49.98%** |
| Tier 1 | 46K | **37.49%** |
| Tier 3 | 16K | **12.53%** |

**How to read it:** Almost half of all orders come from Tier 2 cities. Tier 3 is the smallest segment, which shows room for growth.

#### 📊 Total Orders by Category
Shows the number of orders for each product category, sorted from highest to lowest. In the default view the leading categories are:

1. **Kids Wear** (about 17.8K orders)
2. **School Shoes** (about 16.2K)
3. **Face Wash** (about 11.8K)
4. **Lipstick** (about 10.3K)
5. **Perfume** (about 9.8K)
6. **T-Shirts** (about 9.2K)

**How to read it:** The chart has a horizontal scroll bar, so more categories are available beyond the six shown.

#### 📊 Total Orders by Brand Name
A horizontal bar chart ranking brands by order count. **Nike, H&M, HRX and Zara** lead the list, followed by US Polo, Campus, Roadster, Adidas, Puma and Levis. The gaps between brands are small, which means demand is spread across many brands rather than concentrated in one.

> 💡 **Tip:** Click any bar to cross-filter the whole page. For example, clicking **Nike** instantly updates the KPIs, city tier donut and category chart for Nike only. Click again to reset.

---

## 6. 🧩 Page 2 – Product Analysis (Deep Dive)

This page answers: **"What products are we selling, how much stock do we hold, which products and brands earn the most, and how healthy is order fulfilment?"**

### 6.1 Layout

```
┌──────────────────────────────────────────────────────────────┐
│  Header: Logo | PRODUCT ANALYSIS | Data as of 11-Dec-2026    │
├───────────────────────┬─────────────────┬────────────────────┤
│ Product Distribution  │ Size-wise       │ City Tier Analysis │
│ (Donut + Total 2.5K)  │ Inventory       │ by Revenue         │
├───────────────────────┴──┬──────────────┴──┬─────────────────┤
│ Top 10 Products by       │ Brand           │ Order Status    │
│ Revenue (Table)          │ Performance     │ Distribution    │
│                          │ by Revenue      │ (Donut)         │
└──────────────────────────┴─────────────────┴─────────────────┘
```

### 6.2 Visual-by-visual explanation

#### 🍩 Product Distribution (Total Products: 2.5K)
Shows how the **2.5K products** in the catalogue are split across categories.

| Category | Products | Share of catalogue |
|---|---|---|
| Kids Wear | 332 | 13.28% |
| School Shoes | 304 | 12.16% |
| Face Wash | 220 | 8.80% |
| Lipstick | 195 | 7.80% |
| Jeans | 182 | 7.28% |
| Perfume | 182 | 7.28% |

The remaining categories (T-Shirts, Sneakers, Heels, Tops, Dresses, Shirts and others) each hold roughly 5% to 7% of the catalogue.

**How to read it:** The catalogue is well balanced. No single category dominates, and Kids Wear and School Shoes have the widest range of products.

#### 📦 Size-wise Inventory (Units)
| Rank | Size | Approx. inventory |
|---|---|---|
| 1 | **M** | about 490K units |
| 2 | **L** | about 380K units |
| 3 | **S** | about 375K units |
| 4 | **XS** | about 250K units |
| 5 | **XL** | about 250K units |

**How to read it:** Medium is the most stocked size, which matches typical customer demand. XS and XL hold the least stock, so these sizes should be watched for stock-outs.

#### 🏙️ City Tier Analysis by Revenue
| Rank | City Tier | Revenue |
|---|---|---|
| 1 | **Tier 2** | highest |
| 2 | **Tier 1** | second |
| 3 | **Tier 3** | lowest |

**How to read it:** Revenue follows the same order pattern as order volume. Tier 2 is the strongest market, while Tier 3 earns about a quarter of Tier 2's revenue.

#### 🏆 Top 10 Products by Revenue (Table)
A table showing the products with the highest **Net Revenue**, with a total row. Total revenue of these 10 products: **17,651,491.33**.

| Rank | Product | Net Revenue |
|---|---|---|
| 1 | Heels Product 174 | 1,871,726.24 |
| 2 | Heels Product 406 | 1,862,232.24 |
| 3 | Face Wash Product 414 | 1,802,162.35 |
| 4 | Kids Wear Product 262 | 1,799,820.08 |
| 5 | Perfume Product 391 | 1,765,369.55 |
| 6 | School Shoes Product 25 | 1,760,564.70 |
| 7 | School Shoes Product 138 | 1,736,728.81 |
| 8 | School Shoes Product 471 | 1,731,610.00 |
| 9 | Face Wash Product 17 | 1,700,028.91 |
| 10 | Jeans Product 385 | 1,621,248.45 |

**How to read it:** Revenue is spread across categories (Heels, Face Wash, Kids Wear, Perfume, School Shoes and Jeans), and the top products are close in value. The table uses a **Top N filter** (shown by the filter icon), so the number of products shown is easy to change.

#### 🏷️ Brand Performance by Revenue
A horizontal bar chart ranking brands by revenue. Order from highest to lowest in the default view:

**Nike → Puma → US Polo → HRX → H&M → Zara → Adidas → Roadster → Levis → Campus**

**How to read it:** Nike is the top revenue brand. Note that the *revenue* ranking differs from the *order count* ranking (for example, Puma is near the bottom of the top 10 by orders but second by revenue), which may indicate a higher average order value for some brands.

#### 🍩 Order Status Distribution (Total Order: 134K)
| Status | Orders | Share |
|---|---|---|
| ✅ Delivered | 33.65K | 25.09% |
| ❌ Cancelled | 33.63K | 25.08% |
| 🚚 Shipped | 33.46K | 24.95% |
| 🔁 Returned | 33.36K | 24.88% |

**How to read it:** Only about a quarter of orders are in the *Delivered* state, while cancelled and returned orders together account for roughly half of all orders. This is the most important area to investigate for improving fulfilment and customer satisfaction.

> 📝 **Note on order totals:** The Sales Overview page shows **124K** orders because it reflects the slicer selection in the screenshot (some brands, categories and tiers are unticked), while the Product Analysis page shows the **134K** total for the full dataset. Selecting **Select all** on every slicer shows the complete numbers.

---

## 7. 💡 Key Insights

| # | Insight | Evidence |
|---|---|---|
| 1 | 🏙️ **Tier 2 cities are the engine of the business** | About 50% of all orders and the highest revenue |
| 2 | 📉 **Tier 3 is under-penetrated** | Only 12.5% of orders and the lowest revenue |
| 3 | 👶 **Kids Wear and School Shoes dominate** | Top two categories by both orders and catalogue size |
| 4 | 🏆 **Nike is the leading brand by revenue** | Ranked first in Brand Performance by Revenue |
| 5 | 📏 **Size M is the most stocked** | Roughly 490K units, nearly double XS and XL |
| 6 | ⚠️ **Fulfilment risk is high** | Cancelled (25.08%) and Returned (24.88%) orders together are about half of all orders |
| 7 | ⚖️ **Demand is evenly spread across brands** | Order counts for the top 10 brands are close to each other |
| 8 | 🧱 **Top products are evenly valued** | The top 10 products range from about 1.62M to 1.87M |

---

## 8. ✅ Business Recommendations

1. **Investigate cancellations and returns first.** With about half of orders cancelled or returned, even a small improvement here has a larger revenue impact than any marketing campaign. Analyse by brand, category and city tier to find the root cause.
2. **Invest in Tier 3 cities.** Run targeted offers, faster delivery options and local-language support to grow the smallest segment.
3. **Protect Tier 2 growth.** Keep stock and delivery capacity strong in the highest-performing tier.
4. **Rebalance size inventory.** Review XS and XL stock levels against actual sales to avoid stock-outs on popular sizes and overstock on others.
5. **Double down on top categories.** Kids Wear and School Shoes drive volume, so make sure the best-selling products are always in stock and well promoted.
6. **Study brand pricing and average order value.** Brands that rank higher on revenue than on orders (such as Puma) may offer useful pricing or bundling lessons for others.

---

## 9. 📐 KPIs & Measures Explained

| KPI / Measure | Definition | Used in |
|---|---|---|
| **Total Orders** | Count of distinct orders in the current filter context | Sales Overview, Order Status |
| **Total Revenue** | Sum of revenue for the selected orders | Sales Overview |
| **Net Revenue** | Revenue after discounts (and deductions where applicable) | Top 10 table, Brand and City Tier revenue charts |
| **Total Products** | Count of distinct products | Product Distribution |
| **Inventory (Units)** | Units in stock, grouped by size | Size-wise Inventory |
| **Order Share %** | Orders of a segment divided by total orders | Donut charts |


### Example DAX (reference)

> ⚠️ The measures below are **reference examples**. Column and table names must be adjusted to match the actual data model in the `.pbix` file.

```DAX
Total Orders =
DISTINCTCOUNT ( Orders[Order_ID] )

Total Revenue =
SUM ( Orders[Revenue] )

Net Revenue =
SUMX ( Orders, Orders[Revenue] - Orders[Discount] )

Total Products =
DISTINCTCOUNT ( Products[Product_ID] )

Order Share % =
DIVIDE (
    [Total Orders],
    CALCULATE ( [Total Orders], ALL ( Orders ) )
)

Cancelled Orders =
CALCULATE ( [Total Orders], Orders[Order_Status] = "Cancelled" )

Cancellation Rate % =
DIVIDE ( [Cancelled Orders], [Total Orders] )
```

---

## 10. 🗂️ Data Model

The report is built on a **star-schema style** model: one central fact table connected to descriptive dimension tables. This keeps the model fast and the DAX simple.

<img width="1732" height="437" alt="Screenshot 2026-12-14 004350" src="https://github.com/user-attachments/assets/bad49ac1-792f-43d0-8611-09807cf6f96f" />



```
              ┌────────────┐
              │  Products  │
              └─────┬──────┘
                    │
┌──────────┐   ┌────┴─────┐   ┌───────────┐
│  Brands  ├───┤  Orders  ├───┤  Cities   │
└──────────┘   │  (Fact)  │   │ (Tier)    │
               └────┬─────┘   └───────────┘
                    │
              ┌─────┴──────┐
              │ Order Status│
              └────────────┘
```

| Table | Type | Key fields (typical) |
|---|---|---|
| Orders | Fact | Order ID, Product ID, Brand, City, Order Status, Revenue, Net Revenue |
| Products | Dimension | Product ID, Product Name, Category, Size |
| Brands | Dimension | Brand Name |
| Cities | Dimension | City, City Tier |

> 📝 Update this table to match the exact tables and columns used in `project_1_power_Bi.pbix`.

---

## 11. 🧹 Data Preparation (Power Query)

Typical cleaning and transformation steps used before building visuals:

- ✔️ Removed duplicate rows and null values
- ✔️ Corrected data types (dates, numbers, text)
- ✔️ Standardised text values (brand names, categories)
- ✔️ Grouped cities into **Tier 1, Tier 2 and Tier 3**
- ✔️ Created calculated columns such as Net Revenue
- ✔️ Handled blank city tiers (visible as the *(Blank)* option in the slicer)

---

## 12. 🎨 Design & UX Decisions

| Element | Choice | Reason |
|---|---|---|
| **Header** | Dark navy bar with logo, title and data date | Strong brand identity and clear context |
| **Colour palette** | Navy `#0A0A3C`, Purple `#5B3A9E`, Blue `#1020AA`, Orange `#E86E3C` | Professional look with enough contrast between categories |
| **Chart titles** | Bold and centred | Instant clarity on what each visual shows |
| **Donut charts** | Used for share and composition | Easy to read percentage splits |
| **Bar and column charts** | Used for ranking and comparison | Most accurate way to compare values |
| **Slicers on the left** | Fixed panel | Familiar filter placement that does not hide the charts |
| **Page tabs** | *SALES OVERVIEW* and *Product Analysis* | Simple, predictable navigation |
| **White space** | Cards on a light grey background | Clean, uncluttered look |

---

## 13. 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| ![Power BI](https://img.shields.io/badge/-Power%20BI%20Desktop-F2C811?logo=powerbi&logoColor=black) | Report design and visualisation |
| ![Power Query](https://img.shields.io/badge/-Power%20Query-5B3A9E) | Data cleaning and transformation |
| ![DAX](https://img.shields.io/badge/-DAX-0A0A3C) | Measures and calculations |
| ![GitHub](https://img.shields.io/badge/-GitHub-181717?logo=github) | Version control and project hosting |

---

## 14. 📁 Repository Structure

```
📦 Myntra-PowerBI-Dashboard
 ┣ 📄 project_1_power_Bi.pbix      # Power BI report file
 ┣ 📄 README.md                    # Project documentation (this file)
 ┗ 📂 images
    ┣ 🖼️ home_page.png             # Home / navigation page
    ┣ 🖼️ sales_overview.png        # Sales Overview page
    ┗ 🖼️ product_analysis.png      # Product Analysis page
```

---

## 15. 🚀 How to Run This Project

### Requirements
- **Power BI Desktop** (free): https://powerbi.microsoft.com/desktop
- Windows 10 or later

### Steps

1. **Clone or download** this repository
   ```bash
   git clone https://github.com/your-username/Myntra-PowerBI-Dashboard.git
   ```
2. Open **`project_1_power_Bi.pbix`** in Power BI Desktop.
3. If asked, click **Refresh** to reload the data. If the data source path has changed, go to **Home → Transform data → Data source settings** and update the file path.
4. Start from the **Home** page and use the cards to navigate.
5. Use the **slicers** on the Sales Overview page and click on chart elements to explore.

### How to reset filters
Click an empty area of the page, or choose **Select all** on each slicer, to return to the full dataset view.

---

## 16. 🎓 Skills Demonstrated

- Data cleaning and transformation with **Power Query**
- Data modelling (star schema, relationships)
- Writing **DAX** measures and calculated columns
- **Data visualisation** and chart selection
- Dashboard **UX design** (layout, colour, navigation)
- Interactive features: **slicers, cross-filtering, Top N filter, page navigation**
- **Business storytelling**: turning numbers into insights and recommendations

---

## 17. 🔮 Future Improvements

- [ ] Add a **Date / Time trend** page (monthly and weekly sales trend)
- [ ] Add **cancellation and return rate** KPIs with conditional colours
- [ ] Add **drill-through** from brand or category to a detail page
- [ ] Add **tooltips** with extra metrics on hover
- [ ] Add **bookmarks** for one-click views (for example, "Tier 3 focus")
- [ ] Add **Average Order Value** and **Revenue per Product** KPIs
- [ ] Publish to **Power BI Service** with scheduled refresh
- [ ] Enable **row-level security** for brand or region managers

---

## 18. ❓ FAQ

**Q1. Why do Total Orders show 124K on one page and 134K on another?**
The Sales Overview page reflects the slicer selection (some items unticked), while the Product Analysis page shows the full dataset total. Select all values in the slicers to see matching numbers.

**Q2. What does "Data as of 11-Dec-2026" mean?**
It is the date up to which the data in the report is available.

**Q3. What is a City Tier?**
Cities are grouped into **Tier 1** (large metros), **Tier 2** (mid-sized cities) and **Tier 3** (smaller cities) so performance can be compared by market size.

**Q4. Can I use my own data?**
Yes. Replace the source in Power Query with a file that has the same columns, then click **Refresh**.

**Q5. Why are some brands missing from the chart?**
A scroll bar is present on the bar charts. Scroll down to see all brands, or check that the slicers are not filtering them out.

---

## 19. 👤 Author & Contact

<div align="center">

### **Bhavsar Sakshi**
*Data Analyst | Power BI | SQL | Excel*

💻 **GitHub:** [github.com/your-username](https://github.com/bhavsarsakshi997)

<br>

### ⭐ If you found this project helpful, please give it a star! ⭐

<br>

*Made with ❤️ and Power BI*

</div>

---

> **Disclaimer:** This project is created for learning and portfolio purposes. Brand names and logos belong to their respective owners.

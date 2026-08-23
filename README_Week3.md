# Global Superstore — Advanced BI Dashboard & KPI Development

**AnalystLab Africa Consulting | Data Analytics Internship Program — Week 3**
*(Continuity project — builds on Week 2's Global Superstore Executive Dashboard)*

## 📌 Project Overview

This project extends the Week 2 Power BI dashboard into a deeper, more advanced business intelligence deliverable, using the same [Global Superstore Dataset](https://www.kaggle.com/datasets/apoorvaappz/global-super-store-dataset) (51,290 orders, 2011–2014), as required by the Week 3 dataset-continuity rule.

As a Data Analyst at AnalystLab Africa Consulting, the objective was to perform advanced business analysis, develop additional KPIs and DAX measures, investigate concrete business problems, and expand the dashboard from 2 to 4 interactive pages — turning it into a genuine executive diagnostic tool rather than a static reporting view.

## ❓ Business Questions Answered (cumulative, Week 2 + Week 3)

1. What is the overall sales performance of the company, and how is it growing?
2. Which regions, markets and categories generate the highest sales and profit?
3. Which customer segments and individual customers contribute the most revenue and profit?
4. Which product categories, sub-categories, and individual products perform best — and worst?
5. Which products are the most / least profitable?
6. What time-based and seasonal trends can be observed?
7. Are discounts negatively affecting profitability, and at what threshold?
8. What recommendations should management implement to improve business performance?

## 🗂️ Repository Structure

```
├── Global_Superstore_Dashboard.pbix              # Power BI project file (4-page dashboard, updated model & measures)
├── Dashboard_Export.pdf                           # Static export of all 4 dashboard pages
├── Project_Continuity_Summary.docx                # Week 2 → Week 3 continuity summary
├── Advanced_Data_Analysis.docx                    # Deep-dive analysis: sales, profit, products, regions, customers, discounts
├── DAX_Measures_Documentation.docx                # Full documentation of all 14 DAX measures
├── Business_Insights_Recommendations_Report.docx  # 3 investigated problems, 5 insights, 6 evidence-based recommendations
├── BI_Overview_Report.pdf                         # (Week 2) BI role & dashboard purpose overview
├── Executive_Summary_Report.pdf                   # (Week 2) Original executive summary
└── README.md
```

## 🖥️ Dashboard Structure (4 pages)

| Page | Focus | Key Question |
|---|---|---|
| **1. Overview** | Executive KPIs, geographic performance (map, region × category) | "Where are we?" |
| **2. Income and Profitability** | Segment, category, sub-category performance, quarterly trend | "Where does our performance come from?" |
| **3. Trends, Growth & Discounts** | YoY growth, monthly trend, discount analysis by category/sub-category | "How are we evolving, and what affects profitability?" |
| **4. Products, Customers & Business Diagnostic** | Top/Bottom 8 products, customer value map (Sales vs Profit), loss-making order rate | "Where exactly is value created or destroyed?" |

All slicers (Year, Category, Segment) are synchronized across the 4 pages for consistent cross-page filtering.

## 🔍 Methodology

1. **Review of Week 2 findings** — used as the foundation to guide deeper Week 3 investigation (see `Project_Continuity_Summary.docx`).
2. **Advanced Business Analysis** — sales performance, profitability by category/sub-category, product-level performance, regional performance, customer & segment analysis, and discount analysis (new this week).
3. **KPI & DAX Development** — 14 total measures (5 foundational + 9 advanced), including year-over-year growth measures built on a dedicated `Calendrier` date table with `SAMEPERIODLASTYEAR`.
4. **Time-Based Analysis** — corrected chronological monthly trend (Jan–Dec), quarterly progression, and YoY growth tracking.
5. **Business Problem Investigation** — 3 problems investigated in depth: High Sales/Low Profit at category level (Furniture), loss-making sub-category and products (Tables), and discount impact on profitability.
6. **Insights & Recommendations** — 5 business insights and 6 evidence-based, prioritized recommendations for management.

## 📊 Key Findings (Week 3 additions)

| Metric | Value |
|---|---|
| Sales Growth (YoY) | **+51.54%** |
| Profit Growth (YoY) | **+52.34%** |
| Total Customers | **1,590** |
| Average Discount | **14.29%** |
| Loss-Making Order Rate | **30.12%** (≈7,538 of 25,035 orders) |
| Category punching above its weight | **Technology** — 37.53% of sales, 45.23% of profit |
| Category underperforming | **Furniture** — 32.52% of sales, only 19.44% of profit |
| Most-discounted sub-category | **Tables** (~30% avg. discount) — also the only loss-making sub-category |
| Top 20 customers profitability | **All profitable** — no key-account risk detected |

**Top insight:** While the business grows in a healthy, balanced way (profit growth closely tracking sales growth), nearly a third of individual orders are unprofitable — a risk invisible at the sub-category level, driven primarily by excessive discounting above an approximate 20% threshold.

## ✅ Recommendations (Summary)

1. Cap discounts on Tables at a maximum of 15%.
2. Require managerial review for any order with a discount above 20%.
3. Rebalance category mix investment toward Technology.
4. Renegotiate standard discount bands for Tables, Binders, and Machines.
5. Develop loyalty/upsell programs targeting top-20 key accounts (all currently profitable).
6. Track Loss-Making Order Rate monthly as a recurring management KPI.

Full details are available in `Business_Insights_Recommendations_Report.docx` and `Advanced_Data_Analysis.docx`.

## 🛠️ Tools & Techniques

- Microsoft Power BI Desktop
- Power Query (data cleaning & transformation)
- DAX — including `SAMEPERIODLASTYEAR`, `CALCULATE`, `DISTINCTCOUNT`, `DIVIDE`
- Dedicated date table (`Calendrier`) marked as Date Table for time intelligence
- Interactive 4-page dashboard: KPI cards, map, bar/column/line/scatter charts, matrix with conditional formatting, Top N / Bottom N filters, synchronized slicers

## ▶️ How to Open

1. Install [Power BI Desktop](https://www.microsoft.com/en-us/power-platform/products/power-bi/downloads) (Windows).
2. Open `Global_Superstore_Dashboard.pbix`.
3. If prompted, refresh the data source connection to your local copy of the [Global Superstore Dataset](https://www.kaggle.com/datasets/apoorvaappz/global-super-store-dataset).

## 👤 Author

Josfrid AGBADOGBE, Data Analytics Intern, AnalystLab Africa Consulting
*Week 3 — Advanced Data Analysis, KPI Development & Business Intelligence Dashboard*

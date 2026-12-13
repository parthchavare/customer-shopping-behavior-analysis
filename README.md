# Customer Shopping Behavior Analysis

An end-to-end retail data analytics project using **Python, MySQL, and Power BI** to understand customer spending patterns, product preferences, purchase behavior, loyalty, and subscription adoption. The project transforms raw shopping data into business insights and actionable recommendations through data preparation, SQL analysis, and interactive visualization.

## Business Problem

A retail company wants to better understand its customers to improve sales, customer satisfaction, and long-term loyalty. The central business question is:

> How can the company leverage consumer shopping data to identify trends, improve customer engagement, and optimize marketing and product strategies?

## Tools and Technologies

| Tool | Purpose |
| --- | --- |
| Python (pandas) | Data inspection, cleaning, transformation, and feature engineering |
| Jupyter Notebook | Reproducible data preparation workflow |
| MySQL | Structured business analysis using SQL |
| SQLAlchemy and PyMySQL | Python-to-MySQL database integration |
| Power BI | Interactive dashboard and KPI visualization |
| Microsoft Word and PowerPoint | Project reporting and stakeholder presentation |

## Dataset Overview

### Dataset Source

- **Dataset:** Shopping Trends And Customer Behaviour Dataset
- **Published by:** Sahil Islam007
- **Platform:** Kaggle
- **License:** CC0: Public Domain
- **Source:** [Original Dataset](https://www.kaggle.com/datasets/sahilislam007/shopping-trends-and-customer-behaviour-dataset)

- **Original dimensions:** 3,900 rows × 18 columns.
- **Processed dimensions:** 3,900 rows × 19 columns.
- **Coverage:** 3,900 unique customer IDs, 25 products, four product categories.
- **Currency:** USD.

| Attribute group | Examples |
| --- | --- |
| Demographics | Age, gender, location |
| Purchase details | Product, category, purchase amount, season, size, color |
| Customer behavior | Previous purchases, purchase frequency, review rating, subscription status |
| Transaction preferences | Shipping type, payment method |
| Promotions | Discount applied, promo code used |

## Project Workflow

```mermaid
flowchart LR
    A[Raw CSV] --> B[Python: EDA and Cleaning]
    B --> C[Feature Engineering]
    C --> D[MySQL Database]
    D --> E[SQL Business Analysis]
    D --> F[Power BI Dashboard]
    E --> G[Report and Presentation]
    F --> G
```

### 1. Data Preparation and Exploratory Analysis

- Inspected dataset structure, descriptive statistics, and missing values using pandas.
- Imputed 37 missing review ratings (0.95% of records) using the median rating within each product category.
- Standardized column names to snake_case and renamed the purchase amount field.
- Removed `promo_code_used` after verifying that its values were identical to `discount_applied` in this dataset.
- Created two features: `age_group` and `purchase_frequency_days`.
- Loaded the processed DataFrame into the MySQL `customer_behavior.customer` table using SQLAlchemy and PyMySQL.

**Age segmentation:** Quartile-based binning using `pd.qcut()`.

| Age group | Age range (years) |
| --- | --- |
| Young Adult | 18–31 |
| Adult | 32–44 |
| Middle-aged | 45–57 |
| Senior | 58–70 |

**Purchase frequency mapping:** Weekly = 7 days; Fortnightly and Bi-Weekly = 14; Monthly = 30; Quarterly and Every 3 Months = 90; Annually = 365. These are approximate day intervals for categorical frequencies.

### 2. SQL-Based Business Analysis

The SQL script addresses ten business questions using aggregations, filtering, subqueries, conditional expressions, common table expressions (CTEs), and window functions.

| # | Business question | Key result |
| --- | --- | --- |
| 1 | Revenue by gender | Male: $157,890; Female: $75,191 |
| 2 | Discount users spending above average | 839 customers |
| 3 | Top five products by average rating | Gloves lead at 3.86/5 |
| 4 | Standard vs. Express shipping spend | $58.46 vs. $60.48 |
| 5 | Subscriber vs. non-subscriber spending | $59.49 vs. $59.87 |
| 6 | Products with highest discount usage | Hat leads at 50.00% |
| 7 | Customer segmentation | 2,721 loyal; 1,096 returning; 83 new |
| 8 | Top products within each category | Jewelry, Blouse/Pants (tied), Sandals, Jacket |
| 9 | Repeat buyers and subscriptions | 958 subscribed; 2,518 not subscribed among repeat buyers |
| 10 | Revenue by age group | Young Adults lead at $62,143 |

Customer segments are defined by previous purchases: New = 1 or missing; Returning = 2–15; Loyal = more than 15 in the observed dataset. Repeat buyers are defined separately as customers with more than five previous purchases. Outerwear contains only two products, so its top-three query returns two rows.

### 3. Power BI Dashboard

![Customer Behavior Dashboard](dashboard.png)

The interactive dashboard presents four KPIs, subscription distribution, revenue and purchase counts by product category and age group, and slicers for subscription status, gender, category, and shipping type.

[Open Power BI dashboard file](Customer%20Behavior%20Dashboard.pbix)

## Key Findings

| KPI | Value |
| --- | ---: |
| Total customers | 3,900 |
| Total revenue | $233,081 |
| Average purchase amount | $59.76 |
| Average review rating | 3.75/5 |
| Subscription adoption | 27.00% |
| Loyal customer share | 69.77% |

- **Category performance:** Clothing leads with $104,264 in revenue (44.73% of total) and 1,737 purchases.
- **Gender distribution:** Male customers contribute 67.74% of revenue, but female customers have a slightly higher average purchase amount ($60.25 vs. $59.54). Customer population should be considered when interpreting revenue differences.
- **Subscription behavior:** Subscribers spend $0.38 less per recorded purchase on average. Higher subscription adoption does not necessarily imply higher transaction value.
- **Repeat purchases:** Repeat buyers have a 27.56% subscription rate versus 22.41% among other buyers, a descriptive difference of approximately 5.15 percentage points. This comparison supplements the original SQL count output.
- **Age groups:** Young Adults generate the most revenue, although revenue is relatively evenly distributed across the four groups.
- **Product performance:** Gloves have the highest average rating (3.86/5), while half of recorded Hat purchases used discounts.

## Business Recommendations

| Recommendation | Proposed action |
| --- | --- |
| Improve subscription adoption | Test targeted subscription benefits among repeat buyers and measure conversion and purchase frequency. |
| Strengthen customer loyalty | Reward returning customers and evaluate changes in repeat purchasing. |
| Evaluate discount effectiveness | Test promotional strategies and collect cost and margin data before assessing profitability. |
| Optimize product positioning | Feature highly rated and frequently purchased products in campaigns. |
| Refine targeted marketing | Compare customer counts, average spending, and campaign outcomes across age and shipping groups before allocating budget. |

## Repository Structure

```text
.
├── README.md
├── dashboard.png
├── customer_shopping_behavior.csv
├── customer_behavior_analysis.ipynb
├── customer_behavior_sql_queries.sql
├── Customer Behavior Dashboard.pbix
├── Business Problem  Document.pdf
├── Customer Shopping Behavior Analysis (new).pdf
└── Customer-Shopping-Behavior-Analysis.pptx
```

## Getting Started

**Prerequisites:** Python 3, Jupyter Notebook, MySQL 8.0 or later (for CTEs and window functions), and Power BI Desktop.

1. Clone or download the repository and open a terminal in the project directory.
2. Install the Python dependencies:

   ```bash
   python -m pip install pandas sqlalchemy pymysql notebook
   ```

3. Create the database in MySQL:

   ```sql
   CREATE DATABASE IF NOT EXISTS customer_behavior;
   ```

4. Open `customer_behavior_analysis.ipynb` in Jupyter. Configure the database connection with your own local credentials. Do not commit passwords to GitHub; use environment variables instead. Run the notebook in order to clean the data and populate the `customer` table. **Note:** the notebook uses `if_exists="replace"`, which replaces an existing table of the same name.
5. Open and execute `customer_behavior_sql_queries.sql` in MySQL Workbench or another MySQL client.
6. Open `Customer Behavior Dashboard.pbix` in Power BI Desktop. Update the data source connection and credentials as required, then refresh the report. Install a compatible MySQL connector if prompted.

## Project Deliverables

- [Business Problem Statement](Business%20Problem%20%20Document.pdf)
- [Raw Dataset](customer_shopping_behavior.csv)
- [Python Notebook](customer_behavior_analysis.ipynb)
- [SQL Business Queries](customer_behavior_sql_queries.sql)
- [Power BI Dashboard](Customer%20Behavior%20Dashboard.pbix)
- [Detailed Project Report (PDF)](Customer%20Shopping%20Behavior%20Analysis%20%28new%29.pdf)
- [Stakeholder Presentation (PowerPoint)](Customer-Shopping-Behavior-Analysis.pptx)

## Limitations

- The findings describe the supplied dataset and may not generalize to the broader retail market.
- Detailed transaction timestamps, product costs, profit margins, and sales-channel indicators are not available; time-series, profitability, and online/offline comparisons are therefore limited or unsupported.
- Observed associations do not establish causation. Discount usage alone does not demonstrate discount effectiveness.
- Age and loyalty segments are analytical definitions, not independently validated customer classifications.

## Conclusion

This project demonstrates an end-to-end data analytics workflow, from raw data preparation and relational database integration to SQL-based business analysis, interactive dashboard development, and stakeholder communication. The findings provide a foundation for evaluating customer engagement, product performance, and retail marketing strategies.

## Author

**Parth Chavare** — Data Analytics Portfolio Project

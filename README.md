# Customer Shopping Behavior Analysis

An end-to-end data analytics project that explores customer purchasing patterns, demographics, product preferences, and loyalty drivers for a leading retail company. The analysis aims to help management leverage consumer shopping data to optimize marketing strategies, enhance customer engagement, and drive repeat purchases.

---

## 📌 Table of Contents
1. [Project Overview](#-project-overview)
2. [Directory Structure](#-directory-structure)
3. [Dataset Summary](#-dataset-summary)
4. [Methodology & Workflow](#-methodology--workflow)
   - [Phase 1: Data Preparation & Cleaning (Python)](#phase-1-data-preparation--cleaning-python)
   - [Phase 2: Relational Database Loading](#phase-2-relational-database-loading)
   - [Phase 3: Database Queries & Analysis (SQL)](#phase-3-database-queries--analysis-sql)
   - [Phase 4: Dashboard & Visualization (Power BI)](#phase-4-dashboard--visualization-power-bi)
5. [Key Analytical Insights](#-key-analytical-insights)
6. [Business Recommendations](#-business-recommendations)
7. [Getting Started](#-getting-started)

---

## 🔍 Project Overview

This project addresses the core business question: 
> **"How can the company leverage consumer shopping data to identify trends, improve customer engagement, and optimize marketing and product strategies?"**

### Deliverables:
- **Python-based pipeline**: For data cleaning, feature engineering, and ingestion.
- **SQL Analysis**: Deep dives into demographics, loyalty, and purchasing trends using PostgreSQL.
- **Power BI Dashboard**: An interactive dashboard visualizing high-level KPIs, categories, age distributions, and subscription status.
- **Executive Deliverables**: PDF report and a detailed presentation deck summarizing insights and recommendations.

---

## 📁 Directory Structure

```text
├── Business Problem Document.pdf             # Project requirements and problem statement
├── Customer Shopping Behavior Analysis.pdf   # Comprehensive analysis report & findings
├── Customer behavior.pbix                    # Power BI Interactive Dashboard
├── README.md                                 # Project documentation
├── Data/
│   ├── customer_shopping_behavior.csv        # Raw dataset (3,900 records)
│   └── Customer-Shopping-Behavior-Analysis.pptx # Stakeholder presentation deck
└── Notebook/
    ├── sale1.ipynb                           # Jupyter Notebook (ETL and preprocessing)
    └── cleaned_custo.csv                     # Preprocessed data exported from Python
```

### File Links:
* 📄 **Problem Statement**: [Business Problem Document.pdf](file:///home/nawaz/myproject/DA/Sales1/Business%20Problem%20Document.pdf)
* 📊 **Analysis Report**: [Customer Shopping Behavior Analysis.pdf](file:///home/nawaz/myproject/DA/Sales1/Customer%20Shopping%20Behavior%20Analysis.pdf)
* 📓 **ETL Notebook**: [sale1.ipynb](file:///home/nawaz/myproject/DA/Sales1/Notebook/sale1.ipynb)
* 📈 **Dashboard**: [Customer behavior.pbix](file:///home/nawaz/myproject/DA/Sales1/Customer%20behavior.pbix)
* 💾 **Raw Data**: [customer_shopping_behavior.csv](file:///home/nawaz/myproject/DA/Sales1/Data/customer_shopping_behavior.csv)

---

## 📊 Dataset Summary

The analysis uses customer transaction data from **3,900 purchases** containing **18 attributes**:

* **Customer Demographics**: `Age`, `Gender`, `Location`, `Subscription Status`.
* **Purchase Details**: `Item Purchased`, `Category` (Clothing, Accessories, Footwear, Outerwear), `Purchase Amount (USD)`, `Size`, `Color`, `Season`.
* **Shopping Behavior**: `Discount Applied`, `Promo Code Used`, `Previous Purchases`, `Frequency of Purchases`, `Review Rating`, `Shipping Type`, `Payment Method`.

---

## ⚙️ Methodology & Workflow

### Phase 1: Data Preparation & Cleaning (Python)
Implemented in [sale1.ipynb](file:///home/nawaz/myproject/DA/Sales1/Notebook/sale1.ipynb):
1. **Handling Missing Values**: Imputed 37 missing values in `Review Rating` using the **median rating of each product category**.
2. **Column Standardization**: Normalized header names to `snake_case` (e.g. `Purchase Amount (USD)` -> `purchase_amount`).
3. **Data Redundancy Check**: Verified that `discount_applied` and `promo_code_used` were 100% redundant; dropped `promo_code_used` to maintain clean data.
4. **Feature Engineering**:
   - Created **`age_group`** by binning customer ages into *Young Adult*, *Adult*, *Middle-age*, and *Senior*.
   - Created **`purchase_frequency_days`** by mapping qualitative frequencies (e.g. *Weekly*, *Monthly*, *Annually*) into numerical days.
5. **Output**: Exported the processed dataset to [cleaned_custo.csv](file:///home/nawaz/myproject/DA/Sales1/Notebook/cleaned_custo.csv).

### Phase 2: Relational Database Loading
Ingested data directly from Python into a PostgreSQL database using `SQLAlchemy` and `psycopg2-binary`:
- **Database**: `customer_behavior`
- **Table**: `customer`

### Phase 3: Database Queries & Analysis (SQL)
Analyzed critical business queries under PostgreSQL, focusing on:
1. **Revenue by Gender**: Compares revenue contribution between male and female segments.
2. **High-Spending Discount Users**: Identifies customers utilizing discounts who still spend above the average purchase amount.
3. **Top 5 Products by Rating**: Isolates products with the highest average reviews.
4. **Shipping Type Impact**: Evaluates standard vs. express shipping spend patterns.
5. **Subscription Financial Value**: Measures average spend and total revenue across subscribers and non-subscribers.
6. **Discount Dependence**: Highlights items most frequently bought with discounts (e.g. Hats, Sneakers).
7. **Customer Segmentation**: Segmented customers into *Loyal* (>15 previous purchases), *Returning*, and *New*.
8. **Product Category Leaders**: Finds the top 3 best-selling products in Accessories, Clothing, Footwear, and Outerwear.

### Phase 4: Dashboard & Visualization (Power BI)
Created an interactive dashboard ([Customer behavior.pbix](file:///home/nawaz/myproject/DA/Sales1/Customer%20behavior.pbix)) to monitor:
- Key Performance Indicators: Total customers, average spend ($59.76), average review rating (3.75).
- Percentage of customers by Subscription Status (27% Subscribers vs. 73% Non-Subscribers).
- Revenue and sales volume by Category.
- Demographics breakdown (Revenue & Sales by Age Group).
- Slicers for granular analysis by subscription status, gender, product category, and shipping type.

---

## 💡 Key Analytical Insights

* **Revenue Division**: Male customers generated **$157,890** in revenue, compared to **$75,191** from female customers.
* **Top-Rated Products**: Gloves (3.86/5.0), Sandals (3.84/5.0), and Boots (3.82/5.0) are the highest-rated product offerings.
* **Subscribers vs. Non-Subscribers**:
  - Non-subscribers generated **$170,436** in total revenue (2,847 customers).
  - Subscribers generated **$62,645** (1,053 customers).
  - Average spend remains similar between both groups (~$59.49 for subscribers vs. ~$59.87 for non-subscribers), suggesting that subscriptions do not currently drive higher individual ticket sizes.
* **Discount Dependence**: Hats (50.0%) and Sneakers (49.66%) represent the highest proportion of discounted sales, signifying margin vulnerabilities.
* **Customer Segments**: The database shows **3,116 Loyal customers**, **701 Returning customers**, and **83 New customers**.

---

## 🚀 Business Recommendations

1. **Maximize Subscription Value**: Leverage the 27% subscriber base by introducing subscription-only perks, bundle discounts, or early access to new seasonal products to increase their average order value.
2. **Loyalty Program Revamp**: Introduce a tiered loyalty program focusing on migrating the 701 "Returning" customers into the "Loyal" segment (>15 previous purchases).
3. **Optimize Promotional Margins**: Tighten promotional discount margins on discount-dependent categories like Hats and Sneakers, shifting them toward value-adds instead of price cuts.
4. **Targeted Campaigns**:
   - Target the high-revenue *Young Adult* and *Middle-aged* groups with customized social campaigns.
   - Upsell express shipping packages to customers purchasing premium items.

---

## 🛠️ Getting Started

### Prerequisites
- Python 3.10+
- PostgreSQL
- Power BI Desktop (to view the dashboard)

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/lordnawaz/Customer-Behavior-Analysis-.git
   cd Customer-Behavior-Analysis-
   ```
2. Set up virtual environment and install dependencies:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   pip install pandas numpy matplotlib seaborn sqlalchemy psycopg2-binary
   ```
3. Run the ETL Jupyter notebook to clean and load data into PostgreSQL:
   ```bash
   jupyter notebook Notebook/sale1.ipynb
   ```
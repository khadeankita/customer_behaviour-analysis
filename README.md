# 🛍️ Customer Shopping Behaviour Analysis

## 📌 Overview

This project analyzes customer shopping behavior using a retail transaction dataset to uncover insights into purchasing patterns, customer demographics, spending habits, loyalty, and subscription behavior.

The project follows a complete Data Analytics workflow, including data cleaning, exploratory data analysis (EDA), SQL-based business analysis using PostgreSQL, dashboard development in Power BI, and business reporting.

The goal is to transform raw customer transaction data into actionable insights that support data-driven business decisions.

---

## 📊 Dataset

The dataset contains customer transaction records from a retail shopping platform.

### Dataset Information

* **Rows:** 3,900
* **Columns:** 18

### Key Features

* Customer ID
* Age
* Gender
* Location
* Subscription Status
* Item Purchased
* Category
* Purchase Amount
* Review Rating
* Previous Purchases
* Discount Applied
* Promo Code Used
* Shipping Type
* Season
* Color
* Size
* Frequency of Purchases

### Data Quality

* 37 missing values found in the **Review Rating** column.
* Missing ratings were imputed using category-wise median values.

---

## 🛠️ Tools & Technologies

| Tool                 | Purpose                   |
| -------------------- | ------------------------- |
| Python               | Data Analysis & Cleaning  |
| Pandas               | Data Manipulation         |
| NumPy                | Numerical Operations      |
| Matplotlib           | Data Visualization        |
| Seaborn              | Exploratory Data Analysis |
| PostgreSQL           | SQL Analysis              |
| Power BI             | Dashboard Development     |
| Microsoft PowerPoint | Presentation of Findings  |

---

## 🔄 Project Workflow

### 1. Data Loading

* Imported dataset into Python.
* Explored dataset structure and data types.
* Checked for missing values and duplicates.

### 2. Data Cleaning

* Handled missing review ratings.
* Standardized column names.
* Removed inconsistencies.
* Prepared dataset for analysis.

### 3. Exploratory Data Analysis (EDA)

Performed analysis on:

* Customer demographics
* Purchase amount distribution
* Product categories
* Shopping frequency
* Subscription behavior
* Customer ratings

### 4. Feature Engineering

Created new analytical features:

* Age Groups
* Spending Levels
* Loyalty Score
* Purchase Frequency in Days

### 5. SQL Analysis (PostgreSQL)

Business questions were answered using SQL queries, including:

* Revenue by gender
* Subscriber vs non-subscriber spending
* Top-rated products
* Discount usage analysis
* Customer segmentation
* Revenue by age group
* Repeat buyer analysis

### 6. Power BI Dashboard

Developed an interactive dashboard to visualize:

* Revenue trends
* Customer demographics
* Product performance
* Subscription insights
* Shopping behavior patterns

### 7. Reporting & Presentation

* Created a detailed project report.
* Prepared a PowerPoint presentation highlighting key findings and recommendations.

---

## 📈 Dashboard Highlights

The Power BI dashboard includes:

* KPI Cards

  * Total Revenue
  * Average Purchase Amount
  * Total Customers

* Customer Analysis

  * Age Distribution
  * Gender Distribution
  * Subscription Status

* Product Analysis

  * Top Purchased Products
  * Category Performance

* Spending Analysis

  * Purchase Amount by Age Group
  * Spending Levels

* Loyalty & Retention Analysis

  * Previous Purchases
  * Loyalty Segmentation

---

## 🔍 Key Insights

* Clothing emerged as the most popular product category.
* Blouse was the most frequently purchased item.
* Male customers contributed a significant share of purchases.
* Subscription status influences customer spending behavior.
* Customers using discounts often continue spending above average.
* Highly rated products present strong opportunities for promotion.
* Loyal customers generate substantial revenue and should be targeted through retention programs.

---

## 💡 Business Recommendations

* Focus marketing campaigns on the Clothing category.
* Promote top-selling products through personalized offers.
* Expand customer loyalty programs.
* Increase subscription adoption through exclusive benefits.
* Implement targeted discounts for high-value customers.
* Leverage customer segmentation for personalized marketing.
* Use predictive analytics to improve future business decisions.

---

## 📂 Project Structure

```text
Customer-Shopping-Behaviour-Analysis/
│
├── data/
│   └── customer_shopping_behavior.csv
│
├── notebooks/
│   └── customer_shopping_behaviour_analysis.ipynb
│
├── sql/
│   └── customer-shopping_database.sql
│
├── dashboard/
│   └── customer_behaviour dashboard.pbix
│
├── reports/
│   ├── Customer Behaviour report.docx
│   └── CustomerBehavior-ppt.pptx
│
└── README.md
```

## ▶️ How to Run

### Clone Repository

```bash
git clone https://github.com/yourusername/customer-shopping-behaviour-analysis.git
cd customer-shopping-behaviour-analysis
```

### Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn
```

### Run Analysis

```bash
jupyter notebook
```

Open the notebook and execute all cells.

### Run SQL Queries

1. Import the cleaned dataset into PostgreSQL.
2. Execute queries from the `business_queries.sql` file.

### Open Dashboard

Open the `.pbix` file in Power BI Desktop to interact with the dashboard.

---

## 🎯 Skills Demonstrated

* Data Cleaning
* Exploratory Data Analysis (EDA)
* Feature Engineering
* SQL Querying
* PostgreSQL
* Data Visualization
* Power BI Dashboard Development
* Business Intelligence
* Report Writing
* Data Storytelling

---



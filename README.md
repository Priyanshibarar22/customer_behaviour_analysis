# Customer Shopping Behavior Analysis

A data analytics project analyzing retail transaction data to uncover customer spending patterns, product trends, and subscription behavior — using Python for data cleaning and EDA, SQL Server for business analysis, Power BI for dashboarding, and Gamma for the final presentation.

---

## Overview

This project explores customer shopping behavior using transactional retail data to answer key business questions around revenue drivers, customer segmentation, and product performance. The workflow covers the full analytics pipeline: data cleaning and exploration in Python, structured business analysis in SQL Server, an interactive Power BI dashboard, a written report, and a stakeholder-ready presentation built with Gamma.

**Objective:** Turn raw transactional data into clear, actionable insights that support strategic business decisions.

---

## Dataset

- **Records:** 3,900 customer transactions
- **Fields:** 18 columns covering demographics, purchase details, and shopping behavior
- **Key columns:** Age, Gender, Location, Item Purchased, Category, Purchase Amount, Season, Discount Applied, Subscription Status, Review Rating, Shipping Type, Frequency of Purchases
- **Data quality:** Missing values identified in `Review Rating` and handled during cleaning

---

## Tools

| Purpose | Tool |
|---|---|
| Data cleaning & EDA | Python (Pandas) |
| Business analysis | SQL Server |
| Dashboarding | Power BI |
| Reporting | Word / PDF |
| Presentation | Gamma |

---

## Steps

**1. Data Loading & Cleaning (Python)**
- Loaded the dataset and inspected structure using `df.info()` and `.describe()`
- Handled missing values in `Review Rating`
- Standardized column names for consistency
- Engineered new features (e.g., age groups, purchase frequency)
- Removed redundant columns after a data consistency check

**2. Exploratory Data Analysis (Python)**
- Analyzed spending patterns across demographics and categories
- Identified trends in discounts, ratings, and shipping preferences

**3. SQL Analysis (SQL Server)**
- Loaded the cleaned dataset into SQL Server
- Wrote queries to answer business questions, including:
  - Revenue by gender and age group
  - High-spending discount users
  - Top-rated and best-selling products
  - Subscriber vs. non-subscriber comparison
  - Customer segmentation (New / Returning / Loyal)

**4. Dashboard (Power BI)**
- Built an interactive dashboard with filters for category, gender, subscription status, and shipping type
- Visualized revenue, sales, and customer distribution across key segments

**5. Report**
- Documented methodology, findings, and business recommendations in a written report

**6. Presentation (Gamma)**
- Converted key findings into a concise, visual presentation for stakeholders using Gamma

---

## Dashboard

The Power BI dashboard includes:
- KPI cards for total customers and average purchase amount
- Subscription status breakdown
- Revenue and sales by product category
- Revenue and sales by age group
- Interactive filters for gender, category, and shipping type

---

## Results

- Identified clear revenue differences across gender and age groups
- Found that non-subscribers contribute the majority of total revenue, highlighting a conversion opportunity
- Pinpointed products most dependent on discounts, informing pricing strategy
- Segmented customers into New, Returning, and Loyal groups to guide retention efforts
- Delivered recommendations on subscription promotion, loyalty programs, discount policy, and targeted marketing

---


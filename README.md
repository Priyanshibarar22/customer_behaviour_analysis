# 🛍️ Customer Shopping Behavior Analysis
---

## 📌 Project Overview

This project analyzes transactional retail data to answer key business questions around customer segmentation, revenue drivers, and shopping behavior. The workflow spans the full analytics pipeline — from raw data cleaning to a decision-ready interactive dashboard — and concludes with concrete, data-backed business recommendations.

**Goal:** Uncover insights into spending patterns, customer segments, product preferences, and subscription behavior to guide strategic business decisions.

---

## 🗂️ Dataset Summary

| Attribute | Details |
|---|---|
| **Rows** | 3,900 transactions |
| **Columns** | 18 features |
| **Demographics** | Age, Gender, Location, Subscription Status |
| **Purchase Details** | Item Purchased, Category, Purchase Amount, Season, Size, Color |
| **Behavioral Signals** | Discount Applied, Promo Code Used, Previous Purchases, Frequency of Purchases, Review Rating, Shipping Type |
| **Data Quality** | 37 missing values in `Review Rating`, resolved via imputation |

---

## 🔧 Tech Stack & Workflow

| Stage | Tools |
|---|---|
| Data Cleaning & Feature Engineering | Python (Pandas) |
| Structured Business Analysis | SQL (PostgreSQL) |
| Visualization & Reporting | Power BI |

### 1. Data Preparation (Python)
- Loaded and explored the dataset using `pandas`, `df.info()`, and `.describe()`
- Handled missing values in `Review Rating` via **category-wise median imputation**
- Standardized column names to `snake_case` for consistency
- **Feature engineering:**
  - `age_group` — binned customer ages into segments
  - `purchase_frequency_days` — derived from purchase cadence data
- Ran a data consistency check and dropped the redundant `promo_code_used` column (highly correlated with `discount_applied`)
- Loaded the cleaned DataFrame into **PostgreSQL** for downstream SQL analysis

### 2. Business Analysis (SQL)
Ten targeted SQL queries were designed to answer real business questions, including:
1. Revenue comparison by gender
2. High-spending customers who used discounts
3. Top 5 products by average rating
4. Purchase amount comparison across shipping types
5. Subscriber vs. non-subscriber spend and revenue
6. Products most dependent on discounts
7. Customer segmentation (New / Returning / Loyal)
8. Top 3 best-selling products per category
9. Correlation between repeat purchases and subscription status
10. Revenue contribution by age group

### 3. Dashboard (Power BI)
An interactive **Customer Behaviour Dashboard** was built with slicers for Subscription Status, Gender, Category, and Shipping Type, featuring:
- KPI cards for total customers and average purchase amount
- Subscription status breakdown (donut chart)
- Revenue and sales by category
- Revenue and sales by age group

---

## 📊 Key Insights

| Question | Finding |
|---|---|
| **Revenue by Gender** | Male customers generated **$157,890** vs. **$75,191** from female customers |
| **Top Rated Products** | Gloves (3.86★), Sandals (3.84★), Boots (3.82★), Hat (3.80★), Skirt (3.78★) |
| **Shipping & Spend** | Express shipping customers spend slightly more on average (**$60.48** vs. **$58.46** for Standard) |
| **Subscribers vs. Non-Subscribers** | Non-subscribers drive **~73% of total revenue** ($170,436 vs. $62,645), despite similar average spend (~$59–60) |
| **Discount-Dependent Products** | Hats (50%), Sneakers (49.7%), Coats (49.1%) rely most heavily on discounts to sell |
| **Customer Segments** | **Loyal: 3,116** \| Returning: 701 \| New: 83 — an overwhelmingly retained customer base |
| **Repeat Buyers & Subscriptions** | Only **958 of 3,476** repeat buyers (>5 purchases) are subscribers — a large untapped conversion opportunity |
| **Revenue by Age Group** | Fairly even spread — Young Adults lead ($62,143), followed by Middle-aged, Adult, and Senior segments |

---

## 💡 Business Recommendations

- **Boost Subscriptions** — Promote exclusive subscriber-only benefits to convert the large non-subscriber revenue base
- **Customer Loyalty Programs** — Reward repeat buyers to accelerate movement into the "Loyal" segment
- **Review Discount Policy** — Rebalance discount-heavy categories (Hats, Sneakers, Coats) to protect margins
- **Product Positioning** — Feature top-rated products (Gloves, Sandals, Boots) more prominently in campaigns
- **Targeted Marketing** — Prioritize high-revenue age groups and express-shipping users for personalized offers

---


⭐ If you found this project useful or insightful, consider giving it a star!

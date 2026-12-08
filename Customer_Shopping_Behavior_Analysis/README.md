# Customer Shopping Behavior Analysis

An end-to-end data analytics project, from raw data to an interactive dashboard: data cleaning in Python, business analysis in SQL, and a Power BI dashboard.

---

## 📌 Overview

This project analyzes customer shopping behavior using retail purchase data. The goal is to understand spending patterns, customer segments, product preferences and subscription behavior, and to turn them into business recommendations.

**Python (cleaning & feature engineering) → PostgreSQL (business analysis) → Power BI (dashboard)**

---

## 🗂️ Dataset

- **Rows:** 3,900 customers (one purchase record each)
- **Columns:** 18
- **Key features:**
  - Customer demographics (Age, Gender, Location, Subscription Status)
  - Purchase details (Item Purchased, Category, Purchase Amount, Season, Size, Color)
  - Shopping behavior (Discount Applied, Promo Code Used, Previous Purchases, Frequency of Purchases, Review Rating, Shipping Type)
- **Data quality:** 37 missing values in Review Rating, no duplicate rows or customer IDs

---

## 🛠️ Tools & Technologies

| Category | Tools |
|---|---|
| Programming | Python (pandas, SQLAlchemy) |
| Database | PostgreSQL |
| Visualization | Power BI (DAX measures) |
| Environment | Jupyter Notebook |

---

## 🔄 Project Steps

### 1. Data Cleaning (Python)
- Loaded the CSV with pandas and checked structure (`df.info()`), summary statistics and missing values
- Filled the 37 missing review ratings with the **median rating of each product category**
- Renamed all columns to snake_case
- Confirmed that `discount_applied` and `promo_code_used` are identical in all 3,900 rows and dropped `promo_code_used`

### 2. Feature Engineering
- `age_group`: ages split into four equal-sized groups (Young Adult 18–31, Adult 32–44, Middle-aged 45–57, Senior 58–70)
- `purchase_frequency_days`: purchase frequency converted to days (e.g. Weekly = 7, Quarterly = 90)

### 3. Database Load
- Loaded the cleaned DataFrame into a PostgreSQL table called `customer`. The password is typed in when the cell runs and is never stored in the notebook.

### 4. SQL Analysis
Ten business questions answered in PostgreSQL:
1. Revenue and average spend by gender
2. Discount users who spent more than the average purchase amount
3. Top 5 products by average review rating
4. Average purchase amount: Standard vs. Express shipping
5. Subscribers vs. non-subscribers: customers, average spend, total revenue
6. Top 5 products by share of discounted purchases
7. Customer segmentation: New, Returning, Loyal
8. Top 3 products per category (ties kept with `RANK()`)
9. Subscription rate among repeat buyers (more than 5 previous purchases)
10. Revenue and average spend by age group

### 5. Power BI Dashboard
- Imports the `public.customer` table from PostgreSQL
- DAX measures: Number of Customers, Average Purchase Amount, Average Review Rating
- Slicers for subscription status, gender, category and shipping type

---

## 📊 Dashboard

KPI cards, subscription split, revenue and customer counts by category, and revenue and customer counts by age group:

![Customer Behavior Dashboard](screenshots/dashboard.png)

Filtered to **Clothing** with **Free Shipping**: 294 customers, average purchase $61.99, 24.8% subscribers:

![Dashboard filtered to Clothing and Free Shipping](screenshots/dashboard_filtered.png)

---

## 📈 Key Results

| Question | Result |
|---|---|
| Revenue by gender | Men bring in $157,890 vs. $75,191 from women, but only because they are 68% of customers. Average spend per customer is almost the same (women $60.25, men $59.54). |
| Revenue by age group | Average spend is about $59–60 in every age group. Young Adults lead total revenue ($62,143) because they are the largest group. |
| Customer segments | New (1–10 previous purchases): 784 · Returning (11–30): 1,567 · Loyal (31–50): 1,549 |
| Subscriptions | 27% of customers subscribe. Subscribers spend slightly less per purchase ($59.49 vs. $59.87). |
| Repeat buyers | 27.6% of repeat buyers subscribe, the same rate as all customers, so buying often does not go together with subscribing. |
| Discounts | Hat (50.0%), Sneakers (49.7%) and Coat (49.1%) have the highest share of discounted purchases. |
| Shipping | Express customers spend a little more on average than Standard ($60.48 vs. $58.46). |
| Ratings | Top rated: Gloves (3.86), Sandals (3.84), Boots (3.82). All products sit between 3.6 and 3.9. |

---

## 💡 Business Recommendations

- **Rethink the subscription offer:** subscribers don't spend more per purchase, so test benefits that raise basket size before pushing sign-ups.
- **Grow the Loyal segment:** target the 1,567 Returning customers with rewards that move them past 30 purchases.
- **Review discounts on Hats, Sneakers and Coats:** about half of these sales are discounted, so check whether the discounts protect margin.
- **Target by behavior, not age or gender:** spend per customer barely differs between groups, while shipping choice and discount use separate customers more clearly.

---

## ⚠️ Data Notes

This is a public practice dataset, and it has some patterns that real data would not:

- No female customer has a discount or a subscription, so filtering the dashboard to Female + Subscribed shows no data.
- "Bi-Weekly" and "Fortnightly", and "Quarterly" and "Every 3 Months", mean the same thing. `purchase_frequency_days` maps each pair to the same value.
- Accessories such as jewelry and backpacks also have clothing sizes (S–XL).
- There is no purchase date, so the analysis has no time trends (only Season).

---

## ▶️ How to Run

### Prerequisites
- Python 3 with Jupyter (Anaconda recommended)
- PostgreSQL with a database called `customer_behavior`
- Power BI Desktop

### Steps

```bash
git clone https://github.com/ramaalmoujahed/Power_BI.git
cd Power_BI/Customer_Shopping_Behavior_Analysis
pip install pandas sqlalchemy psycopg2-binary jupyter
```

1. Open `customer_shopping_behavior_cleaning.ipynb` and run all cells. It reads `customer_shopping_behavior.csv` from the same folder and asks for your PostgreSQL password in the last cell.
2. Run the queries in `customer_shopping_behavior.sql` against the `customer` table (PostgreSQL syntax).
3. Open `customer_behavior_dashboard.pbix` in Power BI Desktop. The data is already saved in the file. To refresh, go to **Transform data → Data source settings** and point it to your own PostgreSQL server.

---

## 📁 Project Structure

```
Customer_Shopping_Behavior_Analysis/
├── customer_shopping_behavior.csv              raw dataset (3,900 rows × 18 columns)
├── customer_shopping_behavior_cleaning.ipynb   cleaning, feature engineering, PostgreSQL load
├── customer_shopping_behavior.sql              10 business questions (PostgreSQL)
├── customer_behavior_dashboard.pbix            Power BI dashboard
├── screenshots/
│   ├── dashboard.png                           full dashboard
│   └── dashboard_filtered.png                  filtered to Clothing + Free Shipping
└── README.md
```

---

## 📬 Contact

For questions or collaboration, reach out on [GitHub](https://github.com/ramaalmoujahed).

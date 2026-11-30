# CustomerLoyaltyAnalysis
I analyzed a U.S. retail dataset end-to-end using Python, MySQL, and Power BI—from outlier-resistant data cleaning and automated SQL loading to 10 business queries and an interactive dashboard.
Customer Shopping Behavior Analysis (Python, MySQL & Power BI)
An end-to-end retail analytics project examining 3,900 customer transactions and $233,081 in total revenue across all 50 U.S. states. This project demonstrates a complete data workflow—from outlier-resistant data cleaning and automated ETL in Python, to business-driven querying in MySQL, and executive visualization in Power BI.
Executive Summary
Total Revenue: $233,081 across 3,900 orders
Average Order Value (AOV): $59.76
Average Review Rating: 3.75 / 5.0
Core Insight (The Subscription Paradox): While 79.9% of the customer base consists of Loyal buyers (>10 prior purchases), 73% remain unsubscribed—and subscribers spend virtually the same per order as non-subscribers ($59.49 vs. $59.87).
Tech Stack & Architecture
Stage
Tooling
Purpose
1. Data Cleaning & ETL
Python (pandas, SQLAlchemy, pymysql)
Data auditing, null imputation, feature engineering, deduplication, and automated database ingestion.
2. Analytical Layer
MySQL
10 structured business queries using aggregations, subqueries, CTEs, and window functions (ROW_NUMBER()).
3. Visualization
Power BI
Interactive executive dashboard with dynamic Gender, Category, and Shipping slicers.

Data Cleaning & Feature Engineering (CustomerBehaviour.ipynb)
Before loading the raw dataset (customer_shopping_behavior.csv, 3,900 rows × 18 columns) into MySQL, five key transformations were applied:
Outlier-Resistant Null Imputation: Identified 37 missing values in review_rating (0.95% of records). Imputed missing ratings using the category-level median rather than the global mean to preserve product-line distributions and prevent outlier skew.
Schema Standardization: Converted all 18 column headers to lowercase snake_case and renamed purchase_amount_(usd) to purchase_amount_usd.
Age Group Binning: Engineered age_groups via equal-frequency quartile binning (pd.qcut, q=4) into four cohorts: Young Adults, Adults, Middle Age, and Old.
Numeric Frequency Mapping: Converted qualitative purchase cadences into purchased_frequency_days (Weekly = 7, Fortnightly / Bi-Weekly = 14, Monthly = 30, Quarterly / Every 3 Months = 90, Annually = 365).
Redundancy Removal: Verified a 100% match between discount_applied and promo_code_used across all rows and dropped promo_code_used, resulting in 19 clean columns loaded into customer_analysis.customer_data.
Key Business Insights (MySQL Analysis)
All 10 analytical queries are documented in customer_data_sql_analysis.sql. Highlights include:
Business Question
Key Finding
Q1. Revenue by Gender
Male shoppers generate $157,890 (67.7%) vs. Female shoppers at $75,191 (32.3%).
Q2. High-Spend Discount Users
A notable segment of discount users still spends well above the $59.76 store average (e.g., 64–97 baskets).
Q3. Top 5 Rated Products
Gloves (3.86), Sandals (3.84), Boots (3.82), Hat (3.80), and Handbag (3.78).
Q4. Express vs. Standard Shipping
Express shoppers spend $60.48 on average vs. $58.46 for Standard (+$2.02 lift).
Q5. Subscriber vs. Non-Subscriber
Non-subscribers drive $170,436 (2,847 buyers, $59.87 avg) vs. Subscribers at $62,645 (1,053 buyers, $59.49 avg).
Q6. Highest Discount Dependency
Hat (50.00%), Sneakers (49.66%), Coat (49.07%), Sweater (48.17%), and Pants (47.37%).
Q7. Customer Loyalty Segments
Loyal (>10 orders): 3,116 (79.9%)
Q8. Top Sellers per Category
Clothing: Blouse (171), Pants (171), Shirt (169)
Q9. Repeat Buyer Subscriptions
Among repeat buyers (>5 orders), 2,518 (72.4%) are unsubscribed vs. 958 (27.6%) subscribed.
Q10. Revenue by Age Group
Young Adults (62,143)lead,followedbyMiddleAge(59,197), Adults (55,978),andOld(55,763).

Power BI Dashboard
The interactive dashboard (Customer_Behaviour.pbix) tracks core KPIs alongside dynamic slicers for Gender, Category, and Shipping Type.
Tip: Replace the path below with your uploaded dashboard screenshot in the repository (e.g., images/dashboard.png).
Strategic Recommendations
Redesign the Subscription Value Proposition: Target the 2,518 unsubscribed repeat buyers by bundling Free Express Shipping and early access perks instead of relying on flat discounts.
Audit Margin-Heavy Promotions: Reduce blanket ~50% discount rates on Hats, Sneakers, and Coats by introducing minimum-spend thresholds (e.g., $65+) to lift average order value.
Optimize Core Inventory & Cross-Selling: Prioritize Size M and L stock depth in Clothing (44.5% of total volume) and cross-sell top-rated Accessories/Footwear (Gloves, Sandals, Boots) at checkout.
Expand Female & New-Customer Acquisition: Launch targeted acquisition campaigns for female shoppers (currently 32.3% of revenue) and first-time buyers (2.1% of the base).
Repository Structure
├── CustomerBehaviour.ipynb          # Python EDA, cleaning, feature engineering & MySQL ETL
├── customer_data_sql_analysis.sql   # 10 MySQL business analysis queries
├── Customer_Behaviour.pbix          # Power BI interactive dashboard
├── images/
│   └── dashboard.png                # Dashboard preview screenshot
└── README.md                        # Project documentation



How to Run Locally
Clone the repository:
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>



Install Python dependencies:
pip install pandas sqlalchemy pymysql matplotlib seaborn



Configure MySQL & Run the Notebook:
Create a MySQL database named customer_analysis.
Update the database credentials in CustomerBehaviour.ipynb (recommended: use environment variables rather than hardcoded passwords).
Run all cells to clean the data and populate the customer_data table.
Execute SQL Queries & Open Power BI:
Run customer_data_sql_analysis.sql in MySQL Workbench.
Open Customer_Behaviour.pbix in Power BI Desktop to explore the interactive visuals.


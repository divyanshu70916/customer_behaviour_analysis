🛍️ Customer Shopping Behavior Analysis

An end-to-end data analytics project that explores customer shopping behavior using Python, PostgreSQL, and Power BI. The goal is to uncover insights into spending patterns, customer segments, product preferences, and subscription behavior to guide strategic business decisions.

📑 Table of Contents
Project Overview
Tech Stack
Dataset
Workflow
Python: Data Cleaning & EDA
SQL: Business Analysis
Power BI Dashboard
Key Findings
Business Recommendations
Repository Structure
How to Run
📌 Project Overview

This project analyzes transactional data from 3,900 purchases across multiple product categories. It follows a complete analytics pipeline:

Clean and prepare the data in Python (pandas)
Load it into PostgreSQL for structured business analysis
Visualize insights in an interactive Power BI dashboard
🛠 Tech Stack
Tool	Purpose
Python (pandas)	Data loading, cleaning, feature engineering
PostgreSQL	Business-question analysis with SQL
Power BI	Interactive dashboard and visualization
Jupyter Notebook	EDA and documentation
📂 Dataset
Rows: 3,900
Columns: 18
Missing data: 37 values in the Review Rating column

Key features

Group	Columns
Customer demographics	Age, Gender, Location, Subscription Status
Purchase details	Item Purchased, Category, Purchase Amount (USD), Season, Size, Color
Shopping behavior	Discount Applied, Promo Code Used, Previous Purchases, Frequency of Purchases, Review Rating, Shipping Type, Payment Method
🔄 Workflow
Raw CSV  ──►  Python (clean + engineer features)  ──►  PostgreSQL  ──►  SQL analysis  ──►  Power BI dashboard
1. Python: Data Cleaning & EDA
Data loading – Imported the dataset using pandas.
Initial exploration – Used df.info() to inspect structure and df.describe() for summary statistics.
Missing data handling – Imputed missing Review Rating values using the median rating of each product category.
Column standardization – Renamed columns to snake_case for readability and consistency.
Feature engineering
age_group – created by binning customer ages
purchase_frequency_days – derived from purchase frequency data
Data consistency check – Verified that discount_applied and promo_code_used were redundant, then dropped promo_code_used.
Database integration – Connected Python to PostgreSQL and loaded the cleaned DataFrame for SQL analysis.
2. SQL: Business Analysis

Ten business questions were answered using PostgreSQL:

#	Analysis	Description
1	Revenue by Gender	Total revenue from male vs. female customers
2	High-Spending Discount Users	Customers who used discounts but still spent above the average purchase amount
3	Top 5 Products by Rating	Products with the highest average review ratings
4	Shipping Type Comparison	Average purchase amount for Standard vs. Express shipping
5	Subscribers vs. Non-Subscribers	Average spend and total revenue by subscription status
6	Discount-Dependent Products	Top 5 products with the highest percentage of discounted purchases
7	Customer Segmentation	Classified customers as New, Returning, or Loyal
8	Top 3 Products per Category	Most purchased products within each category
9	Repeat Buyers & Subscriptions	Whether customers with >5 purchases are more likely to subscribe
10	Revenue by Age Group	Total revenue contribution of each age group
3. Power BI Dashboard

An interactive Customer Behavior Dashboard presents the insights visually.

KPIs

👥 3.9K customers
💵 $59.76 average purchase amount
⭐ 3.75 average review rating

Visuals

% of customers by subscription status
Revenue and sales by category
Revenue and sales by age group

Filters: Subscription Status, Gender, Category, Shipping Type

📊 Key Findings

Revenue by gender

Gender	Revenue
Male	$157,890
Female	$75,191

Subscribers vs. non-subscribers

Status	Customers	Avg. Spend	Total Revenue
Yes	1,053	$59.49	$62,645
No	2,847	$59.87	$170,436

Shipping type – average purchase amount

Shipping	Avg. Purchase
Express	$60.48
Standard	$58.46

Top 5 products by average rating

Rank	Product	Avg. Rating
1	Gloves	3.86
2	Sandals	3.84
3	Boots	3.82
4	Hat	3.80
5	Skirt	3.78

Most discount-dependent products

Product	Discount Rate
Hat	50.00%
Sneakers	49.66%
Coat	49.07%
Sweater	48.17%
Pants	47.37%

Customer segments

Segment	Customers
Loyal	3,116
Returning	701
New	83

Revenue by age group

Age Group	Total Revenue
Young Adult	$62,143
Middle-aged	$59,197
Adult	$55,978
Senior	$55,763

Highlights

Male customers generate roughly 2x the revenue of female customers.
Only 27% of customers are subscribed, and subscribers spend about the same per purchase as non-subscribers, leaving room for subscription growth.
Most customers (~80%) fall in the Loyal segment; very few are new.
Express-shipping customers spend slightly more per order.
Clothing and Accessories lead in both revenue and sales volume.
Revenue is fairly evenly distributed across age groups, with Young Adults slightly ahead.
💡 Business Recommendations
Boost subscriptions – Promote exclusive benefits for subscribers.
Customer loyalty programs – Reward repeat buyers to move them into the "Loyal" segment.
Review discount policy – Balance sales boosts with margin control.
Product positioning – Highlight top-rated and best-selling products in campaigns.
Targeted marketing – Focus on high-revenue age groups and express-shipping users.
🗂 Repository Structure
├── data/
│   └── customer_shopping_behavior.csv
├── notebooks/
│   └── eda_and_cleaning.ipynb
├── sql/
│   └── business_analysis.sql
├── dashboard/
│   └── customer_behavior_dashboard.pbix
├── images/
│   └── dashboard_preview.png
└── README.md

Adjust the structure above to match your actual repository layout.

▶️ How to Run
Clone the repository
bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
Install dependencies
bash
pip install pandas numpy sqlalchemy psycopg2-binary jupyter
Run the Python notebook to clean the data and load it into PostgreSQL
(update the database credentials in the connection string first).
Run the SQL queries in sql/business_analysis.sql using pgAdmin, DBeaver, or psql.
Open the Power BI file (.pbix) and refresh the data source to point at your database.
🙌 Author

Your Name
GitHub · LinkedIn

⭐ If you found this project useful, consider giving it a star!

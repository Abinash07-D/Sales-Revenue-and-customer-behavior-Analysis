# Sales-Revenue-and-customer-behavior-Analysis
Customer Shopping Behavior Analysis is a data analytics project that analyzes 3,900+ customer transactions to uncover purchasing patterns, customer segments, and revenue insights. The project uses Python for data cleaning &amp; feature engineering, PostgreSQL for business analysis using SQL, and Power BI for interactive dashboards .
# 🛒 Customer Shopping Behavior Analysis

## 📌 Project Overview
This project analyzes customer shopping behavior using transactional data from **3,900 purchases** across multiple product categories.

The main objective is to identify:
- Customer spending patterns
- Product preferences
- Subscription behavior
- Customer segmentation
- Revenue insights

The project combines **Python, SQL, and Power BI** to perform end-to-end data analysis and create business recommendations.

---

## 📊 Dataset Summary
- Total Rows: 3,900
- Total Columns: 18

### Key Features:
- Customer Demographics:
  - Age
  - Gender
  - Location
  - Subscription Status

- Purchase Details:
  - Item Purchased
  - Category
  - Purchase Amount
  - Season
  - Size
  - Color

- Shopping Behavior:
  - Discount Applied
  - Promo Code Used
  - Previous Purchases
  - Frequency of Purchases
  - Review Rating
  - Shipping Type

- Missing Values:
  - 37 missing values found in Review Rating column

---

## 🧹 Data Cleaning & Preparation (Python)
Steps performed:
- Data Loading using pandas
- Initial Exploration using `.info()` and `.describe()`
- Missing Value Imputation using median ratings
- Column Standardization (snake_case naming)
- Feature Engineering:
  - age_group column creation
  - purchase_frequency_days calculation
- Removed redundant columns
- Uploaded cleaned data to PostgreSQL database

---

## 🗄️ SQL Business Analysis (PostgreSQL)

### Key Analysis Performed:
1. Revenue Comparison by Gender
2. High-Spending Discount Customers
3. Top 5 Products by Rating
4. Shipping Type Purchase Analysis
5. Subscribers vs Non-Subscribers Spending
6. Discount Dependent Products
7. Customer Segmentation:
   - New
   - Returning
   - Loyal
8. Top 3 Products in Each Category
9. Repeat Buyer Subscription Behavior
10. Revenue Contribution by Age Group

---

## 📈 Power BI Dashboard
Built an interactive dashboard to visualize:
- Revenue Trends
- Customer Segments
- Product Performance
- Subscription Insights
- Purchase Behavior

---

## 💡 Business Recommendations
- Increase subscription benefits
- Introduce loyalty reward programs
- Optimize discount strategies
- Promote top-rated products
- Focus marketing on high-revenue customer groups

---

## 🛠️ Tech Stack
- Python (Pandas, Data Cleaning, Feature Engineering)
- PostgreSQL (SQL Analysis)
- Power BI (Dashboard & Visualization)

---

## 📂 Project Structure

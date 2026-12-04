# 🛍️ Customer Shopping Behaviour Analysis

## 📌 Project Overview

Customer Shopping Behaviour Analysis is a data analytics project focused on understanding customer purchasing patterns, spending habits, product preferences, and customer loyalty.

The main objective of this project is to analyze customer shopping data and generate meaningful business insights that can help businesses understand their customers and make better decisions.

This project uses Python, Pandas, and MySQL to perform data cleaning, feature engineering, database management, and SQL-based analysis.

## 🎯 Project Objectives

- Analyze customer purchasing patterns and spending behaviour.
- Identify popular products and product categories.
- Understand customer preferences and shopping habits.
- Analyze discount usage and customer loyalty.
- Examine revenue across different customer segments.
- Extract meaningful insights using SQL queries.

## 🛠️ Tools & Technologies

| Technology | Purpose |
|---|---|
| Python | Data preparation and transformation |
| Pandas | Data cleaning and manipulation |
| Jupyter Notebook | Interactive data analysis |
| MySQL | Database management |
| SQL | Data analysis and business queries |
| SQLAlchemy | Python and MySQL connectivity |
| PyMySQL | MySQL database connection |
| GitHub | Project version control |

## 📂 Dataset Description

The project uses a customer shopping behaviour dataset containing **3,900 customer records**.

The original dataset contains 18 columns, including:

- Customer ID
- Age
- Gender
- Item Purchased
- Category
- Purchase Amount (USD)
- Location
- Size
- Color
- Season
- Review Rating
- Subscription Status
- Shipping Type
- Discount Applied
- Promo Code Used
- Previous Purchases
- Payment Method
- Frequency of Purchases

## 🔄 Project Workflow

### 1. Data Import and Exploration – Python

- Imported the dataset using Pandas.
- Explored the dataset using `head()`, `info()`, and `describe()`.
- Checked the dataset structure, columns, and data types.
- Identified missing values.

### 2. Data Cleaning – Pandas

- Handled 37 missing values in the Review Rating column using the median rating of each product category.
- Standardized column names into lowercase with underscores.
- Removed the redundant `promo_code_used` column after comparing it with `discount_applied`.
- Verified the cleaned dataset.

### 3. Feature Engineering – Python

Created two new columns:

- **age_group:** Categorized customers into Young Adult, Adult, Middle-aged, and Senior using `pd.qcut()`.
- **purchase_frequency_days:** Converted purchase frequency categories into numerical day intervals using a dictionary and the `map()` function.

After cleaning and feature engineering, the dataset contained **3,900 records and 19 columns**.

### 4. Database Integration – MySQL

- Created a MySQL database named `customer_behaviour`.
- Connected Python to MySQL using SQLAlchemy and PyMySQL.
- Loaded the cleaned Pandas DataFrame into a MySQL table named `customer`.
- Verified the uploaded records using MySQL Workbench.

### 5. SQL Analysis – MySQL

Developed 16 SQL queries to explore customer shopping behaviour and answer business-related questions.

The queries cover:

- Total customer records and unique product categories.
- Average, minimum, and maximum purchase amounts.
- Customer spending and discount usage.
- Top-selling products.
- Revenue by product category.
- Customer distribution by age group and gender.
- Payment method analysis.
- INNER JOIN, LEFT JOIN, and RIGHT JOIN.
- Subqueries and filtering.
- Customer purchase frequency.
- Product ranking using window functions.

## 📊 SQL Concepts Practised

- SELECT and DISTINCT
- WHERE and BETWEEN
- COUNT(), SUM(), AVG(), MIN(), MAX()
- GROUP BY and HAVING
- ORDER BY and LIMIT
- INNER JOIN, LEFT JOIN, RIGHT JOIN
- Subqueries
- Aggregate functions
- RANK() window function

## 📁 Project Structure

```text
Customer-Shopping-Behaviour-Analysis/
│
├── README.md
│
├── Customer_Shopping_Behaviour_Analysis.ipynb
│
├── Customer_Behaviour_Analysis.sql
│
├── customer_shopping_behaviour.xlsx
│
└── customer_shopping_behaviour.csv
```

## 🚀 How to Run This Project

### Step 1: Clone the Repository

```bash
git clone <your-github-repository-url>
```

### Step 2: Install Required Libraries

```bash
pip install pandas sqlalchemy pymysql openpyxl jupyter
```

### Step 3: Open Jupyter Notebook

```bash
jupyter notebook
```

Open `Customer_Shopping_Behaviour_Analysis.ipynb` and execute the notebook cells.

### Step 4: Configure MySQL

- Install MySQL Server and MySQL Workbench.
- Create a database named `customer_behaviour`.
- Update the MySQL connection details in the notebook.
- Run the Python code to load the cleaned dataset into MySQL.

### Step 5: Execute SQL Queries

- Open `Customer_Behaviour_Analysis.sql` in MySQL Workbench.
- Select the `customer_behaviour` database.
- Execute the SQL queries to explore customer shopping behaviour.

**Note:** The `product_details` table used for JOIN practice is created from distinct products and categories in the existing customer dataset.

## 💡 Skills Demonstrated

- Data Cleaning and Preprocessing
- Exploratory Data Analysis
- Feature Engineering
- Python and Pandas
- MySQL Database Management
- SQL Query Writing
- Database Connectivity
- Business Problem Solving
- Data Analysis and Interpretation

## 👩‍💻 About Me

I am a Computer Science student specializing in Data Analytics, interested in using data to solve business problems and generate meaningful insights.

I am continuously developing my skills in Python, SQL, MySQL, and data analytics through practical projects and hands-on learning.

## ⭐ Acknowledgement

This project was developed for learning and portfolio purposes, inspired by customer shopping behaviour data analysis tutorials.

Thank you for visiting my project! ⭐

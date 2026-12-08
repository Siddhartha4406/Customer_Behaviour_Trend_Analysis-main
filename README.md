# Customer Shopping Behavior Analysis

This project looks at customer shopping data to understand purchasing patterns and what may influence the way people shop. I used Python to prepare the data, PostgreSQL and SQL to explore it, and Power BI to present the findings in an interactive dashboard.

The aim was to turn raw purchase records into useful insights about customers, products, discounts, subscriptions, and shipping preferences.

## Project Overview

The analysis explores questions such as:

- Which customer groups contribute more to revenue?
- Which product categories and products perform well?
- Do discounts relate to differences in customer spending?
- How do subscription customers compare with non-subscribers?
- Are shipping preferences linked to differences in spending?
- How can customers be grouped based on their purchase history?

## Business Problem

Retail businesses collect information every time a customer makes a purchase. Looking at that information in an organised way can help businesses understand customer preferences, improve engagement, and make better decisions about products and marketing.

In this project, I explored shopping data to identify useful patterns and turn them into practical business recommendations.

## Tools and Technologies

- **Python:** Pandas, NumPy, SQLAlchemy, OpenPyXL
- **PostgreSQL**
- **SQL**
- **Power BI**
- **Jupyter Notebook**

## Dataset

The dataset contains **3,900 purchase records** and **18 attributes**. It includes information about customer demographics, products, purchase history, payment methods, shipping preferences, discounts, reviews, and subscription status.

There were **37 missing values** in the Review Rating column, which were handled during preprocessing.

## Project Workflow

### 1. Data Preparation with Python

I used Pandas to inspect and prepare the dataset. The preprocessing steps included:

- Exploring the dataset and checking its structure.
- Identifying missing values.
- Filling missing Review Rating values using the median.
- Creating additional features, including age groups and purchase frequency.
- Cleaning and transforming the data.
- Loading the cleaned data into PostgreSQL.

### 2. Database Integration

The cleaned data was imported into PostgreSQL using SQLAlchemy. PostgreSQL was used to store the prepared data and run queries for further analysis.

### 3. SQL Analysis

I used SQL to explore different aspects of customer and product performance, including:

- Revenue by gender and product category.
- Top-selling products.
- Average purchase value.
- Discount usage.
- Subscription impact.
- Customer segments and high-value customers.
- Shipping preferences.
- Payment method distribution.
- Customer loyalty.

### 4. Power BI Dashboard

I created an interactive Power BI dashboard to make the results easier to explore. It includes views of:

- Revenue by gender.
- Customers using high-value discounts.
- Top-rated products.
- Shipping preferences.
- Subscription patterns.
- Customer segments.
- Business recommendations.

## Key Findings

The analysis highlighted a few patterns in the dataset:

- Female customers generated slightly more total revenue than male customers.
- Customers who used discounts while spending above the average were identified as a potentially valuable segment.
- Blouses and Dresses had the highest customer ratings.
- Customers choosing Express Shipping spent approximately **12% more** than customers choosing Standard Shipping.
- Subscription customers showed higher spending and contributed a large share of overall revenue.

These are patterns observed in this dataset and should be understood in the context of the records analysed.

## Business Recommendations

Based on the analysis, some possible actions for a retail business are:

- Offer useful benefits to encourage subscription sign-ups.
- Build loyalty initiatives for returning customers.
- Create targeted offers for high-value customer groups.
- Feature highly rated products in marketing campaigns.
- Review premium shipping options and customer demand.
- Use customer segments to make marketing more relevant.

## Project Structure

```text
Customer-Shopping-Behavior-Analysis/
├── Dataset/
│   └── customer_shopping_behavior.xlsx
├── Python/
│   └── Customer_Shopping_Analysis.ipynb
├── SQL/
│   └── PostgreSQL_Queries.sql
├── PowerBI/
│   └── Customer_Shopping_Dashboard.pbix
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Sai123-ux-glitch/Customer-Shopping-Behavior-Analysis.git
cd Customer-Shopping-Behavior-Analysis
```

### 2. Install the Python dependencies

```bash
pip install pandas numpy sqlalchemy openpyxl jupyter
```

### 3. Start Jupyter Notebook

```bash
jupyter notebook
```

Open the analysis notebook and run its cells to prepare the data and load it into PostgreSQL.

### 4. Set up PostgreSQL

- Install and start PostgreSQL.
- Create a database for the project.
- Update the database connection details in the notebook with your own local credentials.

Example connection settings:

```python
username = "postgres"
password = "your_password"
host = "localhost"
port = "5432"
database = "customer_behavior"
```

### 5. Run the SQL analysis

Open `PostgreSQL_Queries.sql` in your SQL editor and run the queries against the database.

### 6. Open the dashboard

Open `Customer_Shopping_Dashboard.pbix` in Power BI Desktop to explore the dashboard.

## Skills Practised

This project gave me practical experience with:

- Data cleaning and preprocessing.
- Exploratory data analysis.
- Feature engineering.
- PostgreSQL and database integration.
- Writing SQL queries.
- Data visualisation with Power BI.
- Customer segmentation.
- Retail analytics and communicating business insights.

## About Me

**Sai Vardhan**

GitHub: [Sai123-ux-glitch](https://github.com/Sai123-ux-glitch)

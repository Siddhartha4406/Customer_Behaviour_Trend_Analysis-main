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

- **Python:** Pandas, SQLAlchemy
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

I wrote 10 SQL queries covering:

- Revenue by gender and age group.
- Discount users who spent at or above the average.
- Top-rated, most purchased and most discounted products.
- Spending by shipping type and subscription status.
- Customer segments and repeat buyers.

### 4. Power BI Dashboard

I created an interactive Power BI dashboard with:

- Number of customers, average purchase amount and average review rating.
- Share of customers by subscription status.
- Revenue and sales by category and age group.
- Filters for subscription status, gender, category and shipping type.

![Dashboard](Screenshot_Dashboard.png)

## Key Findings

- Male customers generated more revenue ($157,890) than female customers ($75,191), mainly because there are more of them.
- 839 customers used a discount and spent at or above the average.
- Gloves, Sandals and Boots had the highest average ratings, by small margins.
- Express Shipping purchases averaged about **3.5% more** than Standard ($60.48 vs $58.46).
- Subscribers did not spend more per purchase ($59.49 vs $59.87) and contributed about 27% of revenue.

These are patterns observed in this dataset and do not show cause and effect.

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
├── dataset.csv
├── Customer_behavior_trend_analysis.ipynb
├── customer_behavior_sql_queries.sql
├── customer_behavior_dashboard.pbix
├── Screenshot_Dashboard.png
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Siddhartha4406/Customer-Shopping-Behavior-Analysis.git
cd Customer-Shopping-Behavior-Analysis
```

### 2. Install the Python dependencies

```bash
pip install pandas sqlalchemy psycopg2-binary jupyter
```

### 3. Start Jupyter Notebook

```bash
jupyter notebook
```

Open the analysis notebook and run its cells to prepare the data and load it into PostgreSQL. Change the CSV path in the first cell to `dataset.csv`.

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

Open `customer_behavior_sql_queries.sql` in your SQL editor and run the queries against the database.

### 6. Open the dashboard

Open `customer_behavior_dashboard.pbix` in Power BI Desktop to explore the dashboard.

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

**Dinesh Siddhartha**

I am a 4th-year student at IITP, interested in building a career in the data field, with skills in Machine Learning (ML).

GitHub: [Siddhartha4406](https://github.com/Siddhartha4406)

LinkedIn: [dineshsiddhartha](https://www.linkedin.com/in/dineshsiddhartha/)

Email: dineshsiddhartha1708@gmail.com

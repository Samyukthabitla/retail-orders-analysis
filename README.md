# Retail Orders Data Analysis Project

## Project Overview

This project focuses on analyzing retail order data using Python, SQL Server, and SQL queries.

The dataset was downloaded from Kaggle and cleaned using Python in Jupyter Notebook. After preprocessing, the cleaned data was loaded into SQL Server for performing business analysis using SQL queries.

---

## Technologies Used

- Python
- Pandas
- Jupyter Notebook
- SQL Server
- SQL
- Kaggle API

---

## Dataset

Dataset Source:

Retail Orders Dataset from Kaggle

---

## Project Workflow

### Step 1: Download Dataset

Used Kaggle API to download the dataset.

```python
import kaggle
!kaggle datasets download ankitbansal06/retail-orders -f orders.csv
```

---

### Step 2: Extract ZIP File

```python
import zipfile

zip_ref = zipfile.ZipFile('orders.csv.zip')
zip_ref.extractall()
zip_ref.close()
```

---

### Step 3: Data Cleaning

Performed the following operations:

- Handled null values
- Renamed column names
- Converted date columns
- Created derived columns
- Removed unnecessary columns

Example:

```python
df.columns = df.columns.str.lower()
df.columns = df.columns.str.replace(' ','_')
```

---

### Step 4: Feature Engineering

Created new columns:

- discount
- sale_price
- profit

```python
df['profit'] = df['sale_price'] - df['cost_price']
```

---

### Step 5: Load Data into SQL Server

```python
df.to_sql('df_orders', con=conn , index=False, if_exists='append')
```

---

## SQL Business Analysis

### 1. Top 10 Highest Revenue Generating Products

```sql
select top 10 product_id,sum(sale_price) as sales
from df_orders
group by product_id
order by sales desc
```

---

### 2. Top 5 Highest Selling Products in Each Region

```sql
with cte as (
select region,product_id,sum(sale_price) as sales
from df_orders
group by region,product_id)

select * from (
select *,
row_number() over(partition by region order by sales desc) as rn
from cte) A
where rn<=5
```

---

### 3. Month Over Month Growth Comparison

Compared sales between 2022 and 2023.

```sql
with cte as (
select year(order_date) as order_year,
month(order_date) as order_month,
sum(sale_price) as sales
from df_orders
group by year(order_date),month(order_date)
)

select order_month,
sum(case when order_year=2022 then sales else 0 end) as sales_2022,
sum(case when order_year=2023 then sales else 0 end) as sales_2023
from cte
group by order_month
order by order_month
```

---

### 4. Highest Sales Month for Each Category

```sql
with cte as (
select category,
format(order_date,'yyyyMM') as order_year_month,
sum(sale_price) as sales
from df_orders
group by category,format(order_date,'yyyyMM')
)

select * from (
select *,
row_number() over(partition by category order by sales desc) as rn
from cte
) a
where rn=1
```

---

### 5. Sub-Category with Highest Profit Growth

```sql
with cte as (
select sub_category,
year(order_date) as order_year,
sum(sale_price) as sales
from df_orders
group by sub_category,year(order_date)
),

cte2 as (
select sub_category,
sum(case when order_year=2022 then sales else 0 end) as sales_2022,
sum(case when order_year=2023 then sales else 0 end) as sales_2023
from cte
group by sub_category
)

select top 1 *,
(sales_2023-sales_2022)
from cte2
order by (sales_2023-sales_2022) desc
```

---

## Key Learnings

- Data Cleaning using Pandas
- Feature Engineering
- SQL Window Functions
- Common Table Expressions (CTEs)
- SQL Aggregations
- Loading Data into SQL Server
- Business Data Analysis

---

## Future Improvements

- Power BI Dashboard Integration
- Automating ETL Process
- Advanced Sales Forecasting
- Deploying Analysis Pipeline

---

## Author

Samyuktha Reddy
# Zepto SQL Data Analysis Project  

A SQL-based data exploration, cleaning, and analysis project using Zepto-style e-commerce product data.  

This repository contains an end-to-end SQL workflow for analyzing product-level data from a dataset (`zepto_v2.csv`). It includes data ingestion, exploratory data analysis (EDA), data cleaning, and business-driven insights using SQL queries.

---

## 📁 Repository Contents

- **`Zepto_SQL_data_analysis.sql`** — SQL script containing:  
  - Table creation statements  
  - Data exploration queries  
  - Data cleaning logic  
  - Analytical queries for pricing, discounts, stock availability, revenue estimates, and product segmentation  

- **`zepto_v2.csv`** — Cleaned, structured dataset representing product inventory and pricing, with fields such as sku_id, category, MRP, discounted price, stock availability, weight/quantity, etc.  

---

## 📊 Project Overview

This project simulates a real-world retail analytics workflow using SQL. The dataset resembles e-commerce inventory data (inspired by Zepto) and helps answer key business questions:

### ✨ Goals  
- Explore the raw data: number of products, categories, in-stock vs out-of-stock counts, duplicates, nulls.  
- Clean invalid or erroneous data (e.g., products with MRP = 0).  
- Transform pricing to usable formats (e.g., from paise to rupees).  
- Analyze product pricing, discounts, stock, weight — and derive business-relevant insights.  

### 🔍 Sample Analyses  
- **Top 10 Best-Value Products** — Highest discount %: helps highlight items offering maximum customer savings.  
- **Out-of-Stock High-MRP Products** — Showcases potential lost revenue / restocking opportunities.  
- **Estimated Revenue by Category** — (discounted price × available quantity) per category.  
- **Premium Products with Low Discounts** — MRP > ₹500 but discount <10%: useful for premium-segment promotions.  
- **Top Discounted Categories (by Avg Discount)** — Helps design category-based promotions or markdowns.  
- **Price per Gram Analysis (for products >100g)** — Highlights products giving best per-gram value.  
- **Product Segmentation by Weight** — “Low” (< 1 kg), “Medium” (< 5 kg), “Bulk” (≥ 5 kg) — useful for inventory / logistics planning.  
- **Total Inventory Weight by Category** — Useful for warehousing / supply-chain planning.  

---
## 📁 Dataset Overview
The dataset was sourced from [Kaggle](https://www.kaggle.com/datasets/palvinder2006/zepto-inventory-dataset/data?select=zepto_v2.csv) and was originally scraped from Zepto’s official product listings. It mimics what you’d typically encounter in a real-world e-commerce inventory system.

Each row represents a unique SKU (Stock Keeping Unit) for a product. Duplicate product names exist because the same product may appear multiple times in different package sizes, weights, discounts, or categories to improve visibility – exactly how real catalog data looks.

🧾 Columns:
- **sku_id:** Unique identifier for each product entry (Synthetic Primary Key)

- **name:** Product name as it appears on the app

- **category:** Product category like Fruits, Snacks, Beverages, etc.

- **mrp:** Maximum Retail Price (originally in paise, converted to ₹)

- **discountPercent:** Discount applied on MRP

- **discountedSellingPrice:** Final price after discount (also converted to ₹)

- **availableQuantity:** Units available in inventory

- **weightInGms:** Product weight in grams

- **outOfStock:** Boolean flag indicating stock availability

- **quantity:** Number of units per package (mixed with grams for loose produce)

## 🔧 Project Workflow

Here’s a step-by-step breakdown of what we do in this project:

### 1. Database & Table Creation
We start by creating a SQL table with appropriate data types:

```sql
CREATE TABLE zepto (
  sku_id SERIAL PRIMARY KEY,
  category VARCHAR(120),
  name VARCHAR(150) NOT NULL,
  mrp NUMERIC(8,2),
  discountPercent NUMERIC(5,2),
  availableQuantity INTEGER,
  discountedSellingPrice NUMERIC(8,2),
  weightInGms INTEGER,
  outOfStock BOOLEAN,
  quantity INTEGER
);
```

### 2. Data Import
- Loaded CSV using pgAdmin's import feature.

 - If you're not able to use the import feature, write this code instead:
```sql
   \copy zepto(category,name,mrp,discountPercent,availableQuantity,
            discountedSellingPrice,weightInGms,outOfStock,quantity)
  FROM 'data/zepto_v2.csv' WITH (FORMAT csv, HEADER true, DELIMITER ',', QUOTE '"', ENCODING 'UTF8');
```
- Faced encoding issues (UTF-8 error), which were fixed by saving the CSV file using CSV UTF-8 format.

### 3. 🔍 Data Exploration
- Counted the total number of records in the dataset

- Viewed a sample of the dataset to understand structure and content

- Checked for null values across all columns

- Identified distinct product categories available in the dataset

- Compared in-stock vs out-of-stock product counts

- Detected products present multiple times, representing different SKUs

### 4. 🧹 Data Cleaning
- Identified and removed rows where MRP or discounted selling price was zero

- Converted mrp and discountedSellingPrice from paise to rupees for consistency and readability
  
### 5. 📊 Business Insights
- Found top 10 best-value products based on discount percentage

- Identified high-MRP products that are currently out of stock

- Estimated potential revenue for each product category

- Filtered expensive products (MRP > ₹500) with minimal discount

- Ranked top 5 categories offering highest average discounts

- Calculated price per gram to identify value-for-money products

- Grouped products based on weight into Low, Medium, and Bulk categories

- Measured total inventory weight per product category



---

## 🚀 Getting Started  

1. Clone the repo  
   ```bash
   git clone https://github.com/shabreensowkathali-ship-it/zepto-SQL-data-analysis-project.git
   cd zepto-SQL-data-analysis-project


2. **Open zepto_SQL_data_analysis.sql**

    This file contains:

      - Table creation

      - Data exploration

      - Data cleaning

      - SQL Business analysis
  
3. **Load the dataset into pgAdmin or any other PostgreSQL client**

      - Create a database and run the SQL file

      - Import the dataset (convert to UTF-8 if necessary)


## 📜 License

MIT — feel free to fork, star, and use in your portfolio.



## Authors


👨‍💻 About the Author

Hey, I’m Shabreen, a Data Analyst. I break down complex data topics into simple, practical content that actually helps you land a job.


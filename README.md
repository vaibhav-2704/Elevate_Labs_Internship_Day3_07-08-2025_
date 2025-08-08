# 🧠 Retail Sales Analysis Dashboard

This Power BI project was developed as part of an internship with the objective of designing a comprehensive and interactive dashboard for business stakeholders. The project followed a structured, rules-based approach and delivered both a dynamic Power BI dashboard and a presentation-ready summary.


## 🎯 Objective

Design an interactive Power BI dashboard that provides stakeholders with clear insights into sales performance, customer behavior, and product trends.


## 📦 Deliverables

* ✅ **Interactive Power BI Dashboard**
* ✅ **PowerPoint Summary Report**


## 🧾 Dataset Overview

* **Source:** Kaggle – Retail Sales Dataset
* **Key Fields Used:**

  *  `Date`, `Customer ID`, `Gender`, `Age`
  * `Product Category`, `Quantity`, `Price per Unit`, `Total Amount`


## 🧠 Key Features Implemented

### ✅ Dashboard Design (Multi-Page)

**Page 1: 📊 Executive Overview**

* KPI Cards: Total Sales, Estimated Profit, Avg Spend, Sales Growth %
* Slicers: Age Group, Month, Year, Gender, Product Category
* Navigation Buttons (Overview | Trends | Insights)

**Page 2: 📈 Sales Trends**

* Time-series charts showing sales and profit trends over time
* Line chart comparing category-wise performance
* Month-over-month growth using DAX + Date Table

**Page 3: 🧠 Customer & Product Insights**

* Funnel chart to visualize segmentation
* Donut/bar charts: Sales by Gender, Age Group, Product Category
* Ribbon Chart : Product category by Month Year


## 📐 DAX Measures Used

| Measure                        | DAX Formula                                                                                        |
| ------------------------------ | -------------------------------------------------------------------------------------------------- |
| **Total Sales**                | `Total Sales = SUM(retail_sales_dataset[Total Amount])`                                            |
| **Estimated Profit**           | `Estimated Profit = [Total Sales] * 0.25`                                                          |
| **Average Spend per Customer** | `Avg Spend per Customer = DIVIDE([Total Sales], DISTINCTCOUNT(retail_sales_dataset[Customer ID]))` |
| **Previous Month Sales**       | `Previous Month Sales = CALCULATE([Total Sales], DATEADD('Date'[Date], -1, MONTH))`                |
| **Sales Growth %**             | `Sales Growth % = DIVIDE([Total Sales] - [Previous Month Sales], [Previous Month Sales])`          |
| **Total Orders**               | `Total Orders = COUNTROWS(retail_sales_dataset)`                                                   |
| **Average Order Value (AOV)**  | `AOV = DIVIDE([Total Sales], [Total Orders])`                                                      |


## 🎨 Visual & UX Design

* 🎯 KPI Cards with emojis for visual clarity
* 🎨 Consistent color themes across pages
* 📅 Time slicers and filters for interactivity
* 🧭 Navigation buttons between all pages
* ✨ Clean layout and professional storytelling for stakeholders


## 🛠 Tools Used

* **Power BI Desktop**
* **DAX (Data Analysis Expressions)**
* **PowerPoint (for Summary Report)**
* **Kaggle Dataset for Mock Sales Data**

<img width="1277" height="717" alt="Screenshot 2025-08-08 141714" src="https://github.com/user-attachments/assets/28eb6068-b697-41d0-b2fc-028b5f7c6862" />

<img width="1280" height="728" alt="Screenshot 2025-08-08 141738" src="https://github.com/user-attachments/assets/cf158994-3105-40a0-b563-4bb1236ed2a5" />

<img width="1275" height="716" alt="Screenshot 2025-08-08 141754" src="https://github.com/user-attachments/assets/8c7bc69b-dcee-4665-8f79-fc0f7f7e933b" />

**Author:**

**Saloora Vaibhav**




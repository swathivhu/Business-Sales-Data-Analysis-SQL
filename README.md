##### **# 📊 Business Sales Data Analysis using SQL**



###### **## 📌 Project Overview**



This project focuses on analyzing business sales data using SQL to extract meaningful insights related to revenue, customer behavior, order status performance, and monthly sales trends.  

The objective is to demonstrate how SQL can be used for real-world business data analysis and decision-making.



---



###### **## 🎯 Business Objective**



The main goals of this project are:

\- To calculate total and category-wise revenue

\- To analyze customer spending behavior

\- To identify revenue loss due to cancelled orders

\- To understand monthly sales trends

\- To evaluate order status performance and cancellation rates



---



###### **## 🗂 Dataset Description**



The dataset represents transactional sales data from a business.



\### Table: `sales`



| Column Name   | Data Type | Description |

|--------------|----------|-------------|

| order\_id     | INTEGER  | Unique identifier for each order |

| order\_date   | TEXT     | Date when the order was placed |

| customer\_id  | INTEGER  | Unique identifier for customers |

| category     | TEXT     | Product category (Electronics, Clothing, Home, etc.) |

| status       | TEXT     | Order status (Shipped, Pending, Cancelled) |

| amount       | REAL     | Total order value |



---



###### **## 🛠 Tools \& Technologies Used**



\- SQL (SQLite / MySQL compatible)

\- DB Browser for SQLite / MySQL Workbench

\- GitHub (for project hosting)



---



###### **## 🧱 Database Schema**



A single fact table was used to store order-level transactional data.



```sql

CREATE TABLE sales (

&nbsp;   order\_id INTEGER,

&nbsp;   order\_date TEXT,

&nbsp;   customer\_id INTEGER,

&nbsp;   category TEXT,

&nbsp;   status TEXT,

&nbsp;   amount REAL

);



*SQL Analysis \& Key Queries*



###### 1️⃣ **Total Revenue from Shipped Orders**



SELECT SUM(amount) AS total\_revenue

FROM sales

WHERE status = 'Shipped';



Insight: Shows actual realized revenue after excluding cancelled and pending orders.



###### 2️⃣ **Category-wise Revenue Analysis**



SELECT category, SUM(amount) AS revenue

FROM sales

WHERE status = 'Shipped'

GROUP BY category

ORDER BY revenue DESC;



Insight: Identifies top-performing product categories.



###### 3️⃣ **Revenue Lost Due to Cancelled Orders**



SELECT SUM(amount) AS lost\_revenue

FROM sales

WHERE status = 'Cancelled';



Insight: Highlights the financial impact of order cancellations.



###### 4️⃣ **Monthly Sales Trend**



SELECT substr(order\_date, 1, 7) AS month,

&nbsp;      SUM(amount) AS monthly\_sales

FROM sales

WHERE status = 'Shipped'

GROUP BY month

ORDER BY month;



Insight: Helps identify seasonality and sales growth patterns.



###### 5️⃣ **Top Customers by Total Spend**



SELECT customer\_id, SUM(amount) AS total\_spent

FROM sales

WHERE status = 'Shipped'

GROUP BY customer\_id

ORDER BY total\_spent DESC;



Insight: Reveals high-value customers contributing most to revenue.



###### 6️⃣ **Cancellation Rate**



SELECT 

&nbsp;   ROUND(

&nbsp;       (COUNT(CASE WHEN status = 'Cancelled' THEN 1 END) \* 100.0) / COUNT(\*), 

&nbsp;       2

&nbsp;   ) AS cancellation\_percentage

FROM sales;



Insight: Measures operational efficiency and customer satisfaction risk.



###### **Key Business Insights**



* Electronics is the highest revenue-generating category.



* Cancelled orders contribute to significant revenue loss.



* Sales show an increasing trend across months.



* A small group of customers contributes a large share of total revenue.



* Order cancellations highlight areas for operational improvement.



###### **Conclusion**



This project demonstrates how SQL can be effectively used to analyze business data and generate actionable insights. By focusing on revenue, customer behavior, and order performance, the analysis supports data-driven business decision-making and highlights areas for growth and optimization.



###### **Future Enhancements**



* Add customer demographic data for deeper analysis



* Perform cohort analysis for customer retention



* Integrate data visualization using Power BI or Tableau



* Expand dataset for yearly trend analysis




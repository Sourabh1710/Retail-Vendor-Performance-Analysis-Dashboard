# Vendor Performance Analysis Dashboard

*An end-to-end data analysis project to evaluate vendor performance in the retail sector, from data ingestion and transformation using SQL and Python to an interactive Power BI dashboard designed to provide actionable insights.*

---

### **Dashboard Screenshot**

![Vendor Performance Dashboard Screenshot](https://github.com/Sourabh1710/Retail-Vendor-Performance-Analysis-Dashboard/blob/main/Vendor%20Performance%20Dashboard.png)

---

### Table of Contents
* [Problem Statement](#problem-statement)
* [Project Workflow](#project-workflow)
* [Tech Stack](#tech-stack)
* [Power BI Dashboard Overview](#power-bi-dashboard-overview)
* [How to Use](#how-to-use)
* [Project Structure](#project-structure)

---

### Problem Statement

In the competitive retail and wholesale industry, optimizing profitability is paramount. This requires effective management of inventory, sales, and vendor relationships. The company faces challenges related to **inefficient pricing strategies**, **poor inventory turnover**, and **over-dependency on a small number of vendors**. Without a clear, data-driven view of performance, it's difficult to identify which brands are underperforming, which vendors are most valuable, and where capital is unnecessarily locked up in unsold stock.

The objective of this project is to analyze comprehensive sales and inventory data to build a powerful performance dashboard. This tool will empower stakeholders to:
*   Identify underperforming brands that require promotional and pricing adjustments.
*   Recognize top-performing vendors to strengthen strategic partnerships.
*   Analyze the impact of bulk purchasing on unit costs.
*   Assess inventory turnover to reduce holding costs and improve efficiency.

---

### Project Workflow

This project follows a complete, end-to-end data analysis pipeline, mirroring a standard process in a corporate environment. The final Power BI dashboard is the culmination of several data processing and analysis stages.

**1. Data Ingestion & Database Creation**
*   Multiple raw data files (in CSV format) containing information on sales, purchases, inventory, and vendors were loaded.
*   Using Python (`Pandas`, `SQLAlchemy`), these CSV files were ingested and structured into tables within a central SQLite database. This creates a robust, queryable foundation for analysis.

**2. SQL-based Data Transformation & Aggregation**
*   The initial data was fragmented across several large tables. To create a meaningful dataset for analysis, complex SQL queries were written.
*   `JOIN` and `GROUP BY` clauses were used to merge tables (e.g., `purchases`, `sales`, `vendor_invoice`) and aggregate data to the required vendor-brand level.
*   Query performance was a key consideration. To handle large joins efficiently, intermediate summary tables were created first, which were then joined together. This optimization is crucial for working with large-scale data.

**3. Feature Engineering with Python**
*   The aggregated table from the SQL stage was loaded into a `Pandas` DataFrame for further enrichment.
*   Several new, insightful features were engineered to provide deeper business context, including:
    *   **`Gross Profit`**: `Total Sales Dollars` - `Total Purchase Dollars`
    *   **`Profit Margin (%)`**: (`Gross Profit` / `Total Sales Dollars`) * 100
    *   **`Stock Turnover`**: `Total Sales Quantity` / `Total Purchase Quantity`
    *   **`Unsold Inventory Value`**: (`Total Purchase Quantity` - `Total Sales Quantity`) * `Purchase Price`

**4. Final Dataset Export for Power BI**
*   The final, cleaned, and feature-rich dataset was exported as a single CSV file. This file serves as the clean and consolidated data source for the Power BI dashboard, ensuring that the dashboard runs efficiently and is built on reliable data.

---

### Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=sql&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

---

### Power BI Dashboard Overview

The interactive dashboard provides a holistic view of vendor performance, enabling quick and effective decision-making.

*   **KPI Cards:** At the top, key performance indicators provide an at-a-glance summary of the business:
    *   **Total Sales ($):** Overall revenue generated.
    *   **Total Purchase ($):** Total cost of goods acquired from vendors.
    *   **Gross Profit ($):** The direct profit from sales (`Sales - Purchases`).
    *   **Profit Margin (%):** The average profitability percentage across all sales.
    *   **Unsold Capital ($):** A critical metric calculated with DAX (`Unsold Inventory Value`), showing the total capital tied up in unsold inventory.

*   **Purchase Contribution % (Top 10):** A donut chart that visually breaks down the contribution of the top 10 vendors to the total purchase volume. It highlights vendor dependency, revealing that **65.69%** of all purchases come from just these 10 vendors.

*   **Top Vendors & Brands by Sales:** Two horizontal bar charts that rank the highest-performing vendors and brands based on total sales revenue, making it easy to identify key partners and popular products.

*   **Low Performing Vendors:** A funnel chart that identifies the top 5 vendors with the **lowest inventory turnover rates**. These vendors may be associated with slow-moving stock, indicating a need for inventory management optimization or a re-evaluation of the partnership.

*   **Low Performing Brands:** A scatter plot designed to identify strategic opportunities. It plots brands based on their sales volume vs. their profit margin. The brands highlighted in **red** are "Target Brands"—those with **low sales but high profit margins**. These are prime candidates for marketing campaigns or promotional activities to boost sales without sacrificing profitability.

---

### How to Use

1.  Clone this repository to your local machine.
2.  Make sure you have **Power BI Desktop** installed.
3.  Open the `Vendor Performance Dashboard.pbix` file.
4.  Interact with the dashboard by clicking on different vendors, brands, or chart segments to see the data filter dynamically.

---

### Project Structure
```
    Vendor Performance Analysis Dashboard/
    |
    ├── Vendor Performance.pbix # The Power BI project file
    ├── Vendor Performance Dashboard.png # A screenshot of the final dashboard
    └── README.md # This file
```
---

## 👤 Author
**Sourabh Sonker**                                                                                                                 
**Aspiring Data Scientist**
---

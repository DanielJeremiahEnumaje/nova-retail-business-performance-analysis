# 📊 NovaRetail Business Performance & Profitability Analysis

**A Business Intelligence Project | Microsoft Power BI | Data Analytics**

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow?logo=powerbi)
![DAX](https://img.shields.io/badge/DAX-Data%20Analysis-blue)
![Business Intelligence](https://img.shields.io/badge/Business-Intelligence-1B365D)
![Project Status](https://img.shields.io/badge/Status-Completed-success)

---

## 📌 1. Project Overview

The NovaRetail Business Performance Analysis is an end-to-end Business Intelligence project developed using Microsoft Power BI to evaluate business performance across sales, revenue, product profitability and order fulfillment.

The project transforms retail business data into interactive dashboards and analytical insights, enabling stakeholders to monitor key performance indicators, understand revenue contributions, evaluate product profitability and investigate operational performance.

The analysis covers the period **January 2025 – November 2026**, with a focus on identifying business performance patterns and supporting data-driven decision-making.

**Project Objective:** To provide a comprehensive understanding of NovaRetail's business performance by connecting sales performance, profitability and operational efficiency through data analysis and visualization.

## 🎯 2. Business Objectives

The primary objectives of this project are to:

- Evaluate overall revenue and gross profit performance.
- Analyse revenue contributions across different sales channels.
- Identify product categories and sub-categories driving business revenue and profitability.
- Examine the relationship between product discounts and gross margins.
- Evaluate shipping performance and customer return rates across regions.
- Monitor year-over-year revenue performance.
- Develop an analytical framework that supports strategic and operational decisions.

## ❓ 3. Business Questions

The analysis addresses the following business questions:

1. How does NovaRetail perform in terms of total revenue and gross profit?
2. How does revenue change over time?
3. Which sales channels contribute most to total revenue?
4. Which product categories generate the strongest revenue and gross margins?
5. How do product sub-categories compare in terms of revenue and profitability?
6. Does discounting have an impact on gross margin?
7. How do average shipping days and return rates differ across regions?
8. Which products demonstrate strong revenue and profitability performance?
9. What opportunities exist to improve business profitability and fulfillment efficiency?

## 🛠️ 4. Tools and Technologies

| Tool | Application |
|---|---|
| Microsoft Power BI | Dashboard development and reporting |
| Power Query | Data preparation and transformation |
| DAX | KPI calculations and analytical measures |
| Data Modelling | Establishing table relationships |
| Data Visualization | Presenting business insights |
| Microsoft Excel | Supporting data handling and preparation |

## 🗂️ 5. Data Model and Architecture

The project uses a dimensional modelling approach based on a **Star Schema Architecture**.

The model contains a central fact table, three dimension tables and a dedicated measures table.

### Data Model Components

| Table | Role |
|---|---|
| Fact_Sales | Central sales transaction fact table |
| Dim_Product | Product and category information |
| Dim_Customer | Customer and regional information |
| Dim_Date | Date and time intelligence |
| Measures (2) | Centralised DAX measures |

### Relationship Structure

The model uses one-to-many (1:*) relationships with single-direction cross-filtering.

The dimension tables provide descriptive attributes for analysing the sales transactions in the central fact table.

### Data Model Screenshot

![NovaRetail Data Model](Screenshots/Data-Model-Findings.png.png)

## 📈 6. Dashboard Development and Analysis

The Power BI report consists of three main analytical pages.

### Page 1: Executive Overview

This page provides a high-level overview of business performance.

**Key analytical components:**
- Total Revenue
- Gross Profit
- Revenue Year-over-Year Growth
- Average Shipping Days
- Return Rate
- Total Orders
- Average Order Value
- Revenue and Gross Profit Monthly Trend
- Revenue by Sales Channel
- Revenue and Gross Margin by Product Category

**Business purpose:** To provide management with a consolidated view of business performance and identify important revenue and profitability trends.

![Executive Overview Dashboard](Screenshots/executive-overview.png.png)

### Page 2: Profitability & Fulfillment

This page investigates product profitability and operational performance.

**Key analytical components:**
- Sub-Category Revenue vs. Gross Margin %
- Category Discount Impact on Gross Margin %
- Shipping Days and Return Rate by Region
- Top Performing Products & Profitability Matrix
- Product category, year and regional filtering

**Business purpose:** To understand how product performance, discounting and fulfillment operations influence overall business performance.

![Profitability and Fulfillment Dashboard](Screenshots/Profitability-Fulfillment.png.png)

### Page 3: Data Model & Findings

This page presents the data architecture, modelling methodology and business findings.

**Key components:**
- Star schema data architecture
- Fact and dimension table structure
- One-to-many relationships
- Single-direction cross-filtering
- Data preparation and DAX methodology
- Business findings and executive action plan

**Business purpose:** To demonstrate the analytical foundation behind the report and connect the data model with business decision-making.

![Data Model and Findings](Screenshots/data-model-findings.png)

## 🧮 7. DAX Measures and KPIs

The project incorporates DAX measures to support business performance monitoring and analytical comparisons.

The measures include:

| DAX Measure | Analytical Purpose |
|---|---|
| Total Revenue | Measures overall sales revenue |
| Gross Profit | Evaluates profitability |
| Gross Margin % | Measures profit relative to revenue |
| Revenue YoY % | Evaluates year-over-year revenue growth |
| Total Orders | Measures order volume |
| Avg Order Value | Evaluates average revenue per order |
| Avg Shipping Days | Measures shipping duration |
| Return Rate % | Evaluates product return performance |
| Avg Discount % | Measures average discounting |

These measures support the report's KPI cards, trend analysis, product comparisons and regional performance analysis.

## 🔍 8. Key Findings and Business Insights

The project examines several important business performance relationships.

### Revenue Performance
The monthly revenue and gross profit trend provides a basis for evaluating business performance over time and identifying periods of growth or decline.

### Sales Channel Performance
Revenue distribution across sales channels helps identify the channels contributing most to overall business revenue.

### Product Profitability
Comparing product revenue with gross margin helps distinguish high-revenue products from products that deliver stronger profitability.

### Discount Impact
Comparing average discount percentages with gross margins helps investigate whether discounting is associated with reduced profitability.

### Fulfillment Performance
Regional comparisons of shipping days and return rates help identify operational differences that may require further investigation.

### Business Implications
The analysis provides a foundation for:
- Reviewing sales channel performance.
- Improving product-level profitability monitoring.
- Evaluating discounting strategies.
- Investigating regional fulfillment performance.
- Supporting evidence-based business decisions.

*Note: These are the analytical findings areas represented in the report. Specific numerical conclusions and quantified recommendations should be added after validating the dashboard results.*

## 💡 9. Business Recommendations

Based on the analytical areas covered in the project, the following are recommended areas for management review:

1. **Sales Channel Optimization:** Review the performance of individual sales channels and identify opportunities to strengthen revenue contribution.

2. **Profitability Monitoring:** Monitor gross margins alongside revenue to ensure that sales growth translates into sustainable profitability.

3. **Discount Management:** Evaluate discounting strategies and their relationship with product margins.

4. **Product Performance Management:** Identify products with strong revenue and profitability performance to support inventory and sales planning.

5. **Fulfillment Improvement:** Investigate regions with comparatively higher shipping durations or return rates to identify potential operational improvements.

6. **Performance Monitoring:** Use the established KPIs to monitor business performance and support regular management reporting.

## 📁 10. Project Files and Resources

The complete project resources are organised in this repository.

| Resource | Description | Access |
|---|---|---|
| Power BI Report | Complete interactive Power BI project | [Download PBIX](PowerBI/NovaRetail%20Analysis.pbix) |
| Executive Overview | Main business performance dashboard | [View Screenshot](Screenshots/executive-overview.png) |
| Profitability & Fulfillment | Product and operational analysis | [View Screenshot](Screenshots/profitability-fulfillment.png) |
| Data Model & Findings | Data architecture and findings | [View Screenshot](Screenshots/data-model-findings.png) |
| Documentation | Supporting project documentation | [Open Folder](Documentation/) |

## 🚀 11. How to Access the Project

To explore the complete analysis:

1. Open the Power BI report using Microsoft Power BI Desktop.
2. Navigate through the three report pages.
3. Explore the available slicers and filters.
4. Examine the KPIs and visual comparisons.
5. Review the data model and business findings.

**Power BI Desktop:** [Download Microsoft Power BI Desktop](https://www.microsoft.com/en-us/download/details.aspx?id=58494)

**Interactive Online Report:** [Insert Power BI Service Report Link Here, If Published](#)

## 👨‍💻 12. About the Analyst

**Daniel Jeremiah Enumaje**

Aspiring Data Analyst | Business Intelligence | Data Visualization

I am passionate about transforming raw business data into meaningful insights that support strategic planning and informed decision-making.

My analytical interests include business performance analysis, sales analytics, profitability analysis, data visualization and business intelligence.

**Technical Skills:**
- Microsoft Excel
- SQL
- Microsoft Power BI
- DAX
- Power Query
- Python
- Data Cleaning
- Data Modelling
- Exploratory Data Analysis

### Connect With Me

- **GitHub:** [DanielJeremiahEnumaje](https://github.com/DanielJeremiahEnumaje)
- **LinkedIn:** [Add Your LinkedIn Profile Link Here](https://www.linkedin.com/)
- **Portfolio:** [Explore My GitHub Projects](https://github.com/DanielJeremiahEnumaje)

---

## ⭐ Project Summary

The NovaRetail Business Performance Analysis demonstrates the application of Power BI, data modelling, DAX and business intelligence techniques to investigate sales performance, product profitability and fulfillment operations.

The project highlights the importance of connecting revenue performance with profitability and operational efficiency to support better business decisions.

**Thank you for visiting this project. Feedback and professional suggestions are welcome.**

If you find this project useful, consider giving the repository a ⭐ star.

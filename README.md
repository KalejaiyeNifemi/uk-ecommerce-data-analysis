# UK E-Commerce Sales — Data Analysis Project

An end-to-end data analysis project covering data cleaning, 
exploratory analysis, SQL querying, and visualisation of a 
UK home & lifestyle e-commerce dataset.

## Project Overview
- **Dataset:** 5,050 orders across 3 years (2022–2024)
- **Products:** 6 categories — Home & Kitchen, Garden & Outdoor, 
  Office & Stationery, Bedding & Bath, Health & Beauty, Toys & Games
- **Countries:** UK (62%) + 9 international markets

## Tools Used
- **Python** — Pandas, Matplotlib, Seaborn (Jupyter Notebook)
- **SQL** — SQLite via Python sqlite3 library
- **Excel** — Pivot Tables, Slicers, Charts

## Key Findings
- Total Revenue: £313,283 across 4,975 orders
- Average Order Value: £62.97
- Garden & Outdoor leads revenue (£83,184) despite Health & Beauty 
  leading on units sold
- November 2024 was the highest revenue month at ~£16,000
- Australian customers have the highest AOV at £77.69 — 
  24.6% above UK average
- February is consistently the weakest month across all 3 years

## Project Structure
| File | Description |
|------|-------------|
| `ecommerce_exploration.ipynb` | Exploration notebook |
| `ecommerce_analysis.ipynb` | Main analysis notebook |
| `uk_ecommerce_sales.csv` | Raw dataset |
| `uk_ecommerce_sales_clean.csv` | Cleaned dataset |
| `uk_ecommerce_sales.xlsx` | Excel dashboard with Pivot Tables |
| `uk_ecommerce_analysis_report.docx` | Full narrative analysis report |

## Analysis Workflow
1. **Data Generation** — Synthetic UK e-commerce dataset created with 
   realistic patterns and deliberate data quality issues
2. **Data Quality Audit** — Identified 5 issue types across 250 affected rows
3. **Data Cleaning** — Removed duplicates, fixed nulls, corrected invalid values
4. **KPI Analysis** — Revenue, orders, AOV, top products and categories
5. **SQL Queries** — Top category per month, repeat customers, AOV by country
6. **Visualisation** — 3 charts exported as PNG files
7. **Excel Dashboard** — Pivot Tables with interactive Category slicer
8. **Report** — Full narrative analysis document with embedded charts
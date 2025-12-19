# Vendor Metrics Analysis

## Overview
This project analyzes vendor performance, profitability, freight impact, and inventory risk using purchase and sales data. The objective is to identify loss-making vendors and SKUs, understand margin drivers, and highlight opportunities for inventory optimization.

---

## Business Questions Addressed
- Which vendors generate the highest revenue and profit?
- Which vendors and SKUs operate at a loss?
- How do freight costs impact vendor profitability?
- Where is inventory at risk due to low margins or slow movement?

---

## Tools & Technologies
- Python (Pandas, NumPy)
- SQL (SQLite)
- Jupyter Notebook
- Power BI

---

## Project Workflow
1. Data loading and cleaning from multiple sources  
2. Exploratory data analysis and validation  
3. Calculation of key metrics such as revenue, purchase cost, gross profit, and margins  
4. Vendor and SKU-level profitability and risk analysis  
5. Visualization through an executive Power BI dashboard  

---

## Dashboard
A Power BI dashboard was created to present:
- Executive summary KPIs  
- Vendor profitability and risk analysis  
- Inventory and SKU optimization insights  

The dashboard file is included in the repository.
---
## Dashboard Preview

### Executive Summary
![Executive Summary](dashboard_powerBI/screenshots/executive_summary.png)

### Vendor Risk & Profitability
![Vendor Risk & Profitability](dashboard_powerBI/screenshots/vendor_risk_profitability.png)

### Inventory, SKU & Vendor Optimization
![Inventory, SKU & Vendor Optimization](dashboard_powerBI/screenshots/inventory_optimization.png)

---

## Repository Structure 
- `Notebook/` – Jupyter notebooks for analysis  
- `Output/` – Final summarized outputs  
- `dashboard_powerBI/` – Power BI dashboard file  


---

## Data Note
Raw data files and database files are excluded from version control due to size constraints. The notebooks demonstrate the complete analysis logic and metric calculations.

---

## Future Improvements
- Time-series analysis of vendor performance  
- Scenario analysis for freight cost optimization  
- Automated data refresh and pipeline integration  

---

## Author
Saniya Shaikh


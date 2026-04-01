# Power BI Sales Insights

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)

## 📊 Overview

An interactive sales performance analysis dashboard built with Power BI, providing comprehensive insights into product sales performance across multiple countries with focus on Year-to-Date (YTD), Prior Year-to-Date (PYTD), and profitability analysis.

![Dashboard Preview](Preview_Dashboard.jpeg)

---

## 🎯 Key Features

### 1. **Time Period Filtering**
   - Filter data by year from **2022 to 2024**
   - Temporal trend analysis and period comparison

### 2. **Dynamic Metric Sorting**
   - Sort visualizations by:
     - **Sales** (Total sales in USD)
     - **Quantity** (Product sales volume)
     - **Gross Profit** (Sales profitability)

### 3. **Key Performance Indicators (KPI Cards)**
   - **YTD (Year-to-Date)** - Current year cumulative total
   - **PYTD (Prior Year-to-Date)** - Previous year cumulative total
   - **Δ YTD vs PYTD** - Variance between current and prior year
   - **Gross Profit %** - Profitability percentage

### 4. **Bottom 10 Countries Analysis**
   - Visualization of bottom 10 countries based on YTD vs PYTD variance
   - Identifies markets requiring special attention

### 5. **Waterfall Chart - Product Sales Changes**
   - Step-by-step product sales changes visualization
   - Identifies main contributors to sales increase/decrease
   - Cumulative impact analysis

### 6. **Combo Chart (Stacked Column + Line)**
   - Sales comparison and composition analysis
   - Stacked columns for detailed breakdown by product
   - Line chart for trend analysis

### 7. **Scatter Chart - Profitability Segmentation**
   - Account segmentation based on **Gross Profit %**
   - Identifies high vs low profitability accounts
   - Correlation analysis between sales volume and profit margin

---

## 💾 Data Source

**File:** `Plant_DTS.xls`

### Data Schema:
| Column         | Description                    | Type    |
|----------------|--------------------------------|---------|
| `Sales_USD`    | Total sales in US Dollars      | Numeric |
| `country_code` | Country code (BR, CN, FR, etc.)| Text    |
| `Date_Time`    | Transaction date and time      | Date    |
| `Account`      | Customer/Account name          | Text    |

### Geographic Coverage:
Global sales data including Brazil, China, France, Japan, Poland, Colombia, Sweden, Croatia, Portugal, Philippines, Argentina, New Zealand, United States, Canada, Norway, United Kingdom, Pakistan, South Africa, Spain, Mexico, Thailand, and more.

---

## 🚀 How to Use

### Prerequisites:
- **Microsoft Power BI Desktop** ([Download here](https://powerbi.microsoft.com/desktop/))

### Steps:
1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/powerbi-sales-insights.git
   cd powerbi-sales-insights
   ```

2. Open `Performance Report.pbix` in Power BI Desktop

3. Refresh data if needed (Home → Refresh)

4. Explore the dashboard:
   - Use slicers to filter by year
   - Use dropdown to sort by metrics
   - Hover for detailed tooltips
   - Click elements for cross-filtering

---

## 🎨 Business Insights

This dashboard answers key business questions:

1. **How is current year performance vs last year?** - KPI cards show YTD vs PYTD comparison
2. **Which markets need improvement?** - Bottom 10 Countries visualization
3. **Which products drive sales changes?** - Waterfall Chart shows contribution
4. **What are quarterly sales trends?** - Combo Chart displays trends and composition
5. **Which accounts are most profitable?** - Scatter Chart segments by profitability

---

## 🔧 Technical Details

### Sample DAX Measures:
```dax
YTD Sales = TOTALYTD(SUM(Sales[Sales_USD]), Sales[Date_Time])

PYTD Sales = CALCULATE([YTD Sales], SAMEPERIODLASTYEAR(Sales[Date_Time]))

Variance = [YTD Sales] - [PYTD Sales]

GP% = DIVIDE(SUM(Sales[Gross_Profit]), SUM(Sales[Sales_USD]), 0)
```

---

## 📝 Project Details

- **Data Period:** 2022-2024
- **Currency:** USD
- **Update Method:** Manual refresh from Excel source

---

**⭐ If you find this helpful, please star this repository!**

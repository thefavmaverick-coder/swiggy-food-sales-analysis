# Swiggy Food Sales & Performance Analysis

### Excel Dashboard | Sales Data Analysis

---

## 📌 Project Overview

This project analyzes a Swiggy food-sales dataset using Microsoft Excel to understand recorded sales performance across time, food type, and geographic dimensions.

The project transforms raw food-sales records into structured analysis and an interactive dashboard containing key performance indicators, time-based trends, food-type analysis, geographic analysis, city-level comparison, and interactive filters.

The overall analytical workflow is:

**Source Data → Data Preparation → Analysis → Visualization → Dashboard → Findings → Business Insights**

---

## 🎯 Business Objective

The objective of this analysis is to transform the available food-sales records into a clear analytical view that can help answer key business questions.

### Business Questions

- What is the recorded sales value?
- How does sales activity vary across time?
- Which food type contributes the most recorded sales value?
- Which states contribute the most?
- Which cities contribute the most?
- Which months and days show relatively higher or lower recorded sales?
- What patterns can be identified from the available data?
- What business insights can be derived from the analysis?

---

## 🎯 Project Objectives

The analysis was performed to:

- Understand the structure of the supplied food-sales dataset.
- Prepare the source data for analysis.
- Calculate key performance indicators.
- Analyze sales performance over time.
- Compare Veg and Non-Veg sales contribution.
- Analyze state-level sales performance.
- Identify the highest-sales cities.
- Create an interactive Excel dashboard.
- Present analytical findings visually.
- Develop business-oriented insights and recommendations.

---

# 📊 Dataset Overview

The dataset contains **197,430 records across 14 fields** and covers the period from **01 January 2025 to 31 August 2025**.

| Attribute | Value |
|---|---:|
| Records | 197,430 |
| Columns | 14 |
| Date Range | 01 Jan 2025 – 31 Aug 2025 |
| Cities | 168 |
| Restaurants | 13,153 |
| Categories | 47 |
| Food Types | 2 |

### Main Data Fields

The dataset contains information related to:

- State
- City
- Order Date
- Day
- Quarter
- Week
- Restaurant Name
- Location
- Category
- Dish Name
- Food Type
- Price (INR)
- Rating
- Rating Count

---

# 🗂️ Workbook Structure

The Excel workbook contains three main analytical sheets:

### 1. Swiggy Data

Contains the source food-sales records used for the analysis.

### 2. Analysis

Contains summarized analytical outputs used to evaluate:

- Sales performance
- Time-based performance
- Food-type contribution
- State-level performance
- City-level performance
- Key metrics

### 3. Dashboard

Contains the final interactive dashboard that presents the major analytical results in a consolidated visual format.

### Analytical Flow

**Swiggy Data → Analysis → Dashboard**

---

# 🛠️ Analysis Methodology

The analysis was performed using Microsoft Excel.

The `Order Date` field was used to support time-based analysis including:

- Monthly analysis
- Weekly analysis
- Day-of-week analysis

Categorical fields such as:

- State
- City
- Food Type
- Category
- Dish Name

were used to segment and compare recorded sales.

Numerical fields such as:

- Price (INR)
- Rating
- Rating Count

were used to calculate and summarize key metrics.

The summarized results were then converted into visualizations and incorporated into the final interactive dashboard.

---

# 📈 Dashboard Preview

![Swiggy Food Sales Dashboard](dashboard.png)

The dashboard provides a consolidated visual view of the analyzed data.

It combines KPI cards, time-based trends, food-type analysis, geographic analysis, Top 5 city comparison, and interactive slicers.

---

# 📊 Dashboard Components

## KPI Cards

The dashboard contains five main KPI cards:

- Total Sales
- Average Rating
- Average Price / Record
- Rating Count
- Total Records

## Time-Based Visualizations

The dashboard includes:

- Monthly Sales Trend
- Weekly Sales Trend
- Sales by Day of Week

## Food-Type Visualization

The dashboard compares:

- Veg
- Non-Veg

## Geographic Analysis

The dashboard includes:

- Sales by State
- Geographic Map
- Top 5 Cities by Sales

## Interactive Filters

The dashboard provides interactive slicers for:

- Month
- Category
- Dish Name

These filters allow the user to explore different segments of the dataset dynamically.

---

# 🔢 Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Sales | ₹53.01M |
| Average Rating | 4.34 |
| Average Price / Record | ₹268.51 |
| Rating Count | 5.59M |
| Total Records | 197.43K |

### KPI Definitions

**Total Sales**

Sum of the `Price (INR)` field across all records.

**Average Rating**

Mean value of the `Rating` field.

**Average Price / Record**

Mean `Price (INR)` across the source records.

**Rating Count**

Sum of the `Rating Count` values.

**Total Records**

Number of records in the supplied dataset.

> **Important:** The dataset does not contain an explicit Order ID. Therefore, Total Records represents the number of source records and should not automatically be interpreted as confirmed unique orders. Similarly, Average Price / Record should not automatically be interpreted as Average Order Value.

---

# 📅 Time-Based Analysis

## Monthly Sales Trend

The monthly analysis shows variation in recorded sales across the available months.

- **January:** approximately ₹6.83M
- **February:** approximately ₹6.27M

January represents the highest observed monthly sales in the analyzed period, while February represents the lowest.

The dataset covers January through August 2025, so it does not represent a complete calendar year.

---

## 📆 Day-of-Week Sales Analysis

The dashboard compares recorded sales across the days of the week.

- **Saturday:** approximately ₹7.78M
- **Tuesday:** approximately ₹7.36M

Saturday records the highest observed day-level sales, while Tuesday records the lowest.

---

## 📅 Weekly Sales Trend

Weekly analysis was used to understand changes in recorded sales across the available weeks.

The first and final weeks are partial periods. Therefore, they should be interpreted carefully and should not automatically be compared with complete weeks.

---

# 🥗 Food-Type Analysis

The dashboard compares recorded sales between Veg and Non-Veg food types.

| Food Type | Approx. Sales | Contribution |
|---|---:|---:|
| Veg | ₹34.18M | 64.5% |
| Non-Veg | ₹18.83M | 35.5% |

### Key Finding

Veg contributes approximately **64.5%** of recorded sales value, while Non-Veg contributes approximately **35.5%**.

Therefore, Veg represents the larger observed sales segment within the supplied dataset.

---

# 🌍 Geographic Analysis

Geographic analysis was performed at both state and city levels.

## State-Level Analysis

The dashboard includes a geographic map and state-level sales comparison.

**Karnataka** is the highest state-level contributor at approximately:

### ₹5.46M

Other major state-level contributors include:

- Uttar Pradesh — approximately ₹3.12M
- Maharashtra — approximately ₹3.02M
- Telangana — approximately ₹3.02M
- Gujarat — approximately ₹2.82M
- Punjab — approximately ₹2.81M
- West Bengal — approximately ₹2.66M
- Tamil Nadu — approximately ₹2.64M
- Rajasthan — approximately ₹2.50M

These values represent recorded sales within the supplied dataset.

---

# 🏙️ Top 5 Cities by Sales

The dashboard identifies the highest-sales cities in the analyzed data.

The Top 5 cities shown in the dashboard are:

1. Bengaluru
2. Lucknow
3. Hyderabad
4. Mumbai
5. New Delhi

### Highest-Sales City

**Bengaluru** is the highest-sales city in the analysis with approximately:

### ₹5.46M

---

# 🔍 Key Findings

The major findings from the analysis are:

1. The dataset contains **197,430 records**.
2. Total recorded sales value is approximately **₹53.01M**.
3. The average rating is **4.34**.
4. Average Price / Record is approximately **₹268.51**.
5. Veg contributes approximately **64.5%** of recorded sales value.
6. Non-Veg contributes approximately **35.5%**.
7. January records the highest monthly sales at approximately **₹6.83M**.
8. February records the lowest monthly sales at approximately **₹6.27M**.
9. Saturday records the highest day-level sales at approximately **₹7.78M**.
10. Tuesday records the lowest day-level sales at approximately **₹7.36M**.
11. Karnataka is the highest state-level contributor at approximately **₹5.46M**.
12. Bengaluru is the highest-sales city at approximately **₹5.46M**.
13. The first and final weeks are partial periods and should be interpreted carefully.

---

# 💡 Business Insights

The analysis indicates that recorded sales vary across time, food type, and geography.

The strong contribution from Veg indicates that vegetarian offerings represent a significant share of the recorded sales value within the supplied dataset.

The geographic analysis highlights Karnataka and Bengaluru as leading contributors. This provides an opportunity for deeper analysis of restaurant coverage, food categories, pricing, ratings, and food-type preferences in those locations.

The time-based analysis also shows differences across months and days. However, because the dataset covers only January through August 2025, the observed trends should not be treated as a complete annual seasonal pattern.

---

# 💼 Business Recommendations

### 1. Investigate High-Performing Locations

Further investigate Karnataka and Bengaluru to understand the factors associated with their strong recorded sales.

Potential areas for investigation include:

- Restaurant coverage
- Pricing
- Ratings
- Food categories
- Food type
- Restaurant performance

### 2. Monitor Vegetarian Sales Contribution

Veg contributes approximately 64.5% of recorded sales value.

Further analysis can be performed to understand which categories, dishes, restaurants, and locations are contributing to this performance.

### 3. Analyze Lower-Performing Locations

Lower-performing states and cities can be evaluated using additional dimensions such as:

- Average rating
- Price
- Restaurant count
- Food type
- Category
- Dish
- Customer demand indicators

### 4. Use Comparable Time Periods

Weekly and time-based comparisons should use complete and comparable periods wherever possible.

Partial weeks should be separated from full-week analysis to avoid misleading conclusions.

---

# ⚠️ Data Quality & Limitations

The analysis has several important limitations.

### No Explicit Order ID

The supplied dataset does not contain an explicit Order ID.

Therefore:

- Total Records represents the number of source records.
- Average Price / Record represents the mean Price (INR) per record.

These metrics should only be referred to as **Total Orders** or **Average Order Value** if it is confirmed that every source record represents one unique order.

### Incomplete Calendar Year

The dataset covers January through August 2025 only.

Therefore, it does not represent a complete calendar year.

### Partial Quarter

Q3 is only partially represented because the dataset ends in August 2025.

### Partial Weeks

The first and final weeks are partial periods and should not automatically be compared with complete weeks.

### Dataset Scope

The findings represent patterns observed within the supplied dataset.

They should not automatically be interpreted as complete company-wide Swiggy business performance.

---

# 📄 Project Documentation

A detailed project documentation file is included with the repository.

### Documentation

[View Project Documentation](./Swiggy_Food_Sales_Performance_Documentation.docx)

The documentation provides detailed information about:

- Project overview
- Business objective
- Dataset
- Analysis methodology
- KPI analysis
- Time analysis
- Food-type analysis
- Geographic analysis
- Dashboard
- Key findings
- Business recommendations
- Data quality and limitations

---

# 📊 Excel Analysis Workbook

The complete Excel analysis workbook is available here:

### [Open / Download Excel Analysis Workbook](./Swiggy_Food_Sales_Analysis.xlsb)

The workbook contains:

- Source data
- Analysis
- Dashboard
- Interactive filters
- Analytical visualizations

**Workbook format:** Excel Binary Workbook (`.xlsb`)

---

# 📁 Project Files

| File | Description |
|---|---|
| `Swiggy_Food_Sales_Analysis.xlsb` | Final Excel workbook containing source data, analysis, and dashboard |
| `Swiggy_Food_Sales_Performance_Documentation.docx` | Detailed project analysis and dashboard documentation |
| `dashboard.png` | Final dashboard preview |
| `README.md` | Project overview and analytical summary |

---

# 🛠️ Tools & Techniques

## Tool Used

**Microsoft Excel**

## Techniques Applied

- Data preparation
- Data organization
- KPI calculation
- PivotTables
- PivotCharts
- Slicers
- Time-based analysis
- Food-type analysis
- Geographic analysis
- City-level comparison
- Data visualization
- Dashboard development
- Business insight generation

---

# 📌 Project Outcome

The project converts a large food-sales dataset into a structured analytical solution consisting of:

**Source Data**

↓

**Data Analysis**

↓

**Interactive Dashboard**

↓

**Key Findings**

↓

**Business Insights**

↓

**Recommendations**

The final dashboard provides a consolidated visual representation of recorded sales performance across time, food type, states, and cities.

---

# 📚 Documentation & Workbook

### 📄 Detailed Documentation

[Open Project Documentation](./Swiggy_Food_Sales_Performance_Documentation.docx)

### 📊 Excel Workbook

[Open Excel Analysis Workbook](./Swiggy_Food_Sales_Analysis.xlsb)

### 🖼️ Dashboard Preview

[View Dashboard Image](./dashboard.png)

---

# Conclusion

This project demonstrates an end-to-end Excel data analysis workflow, starting from a large source dataset and progressing through data preparation, analytical calculations, visualization, dashboard development, findings, and business recommendations.

The analysis provides a structured view of recorded sales performance across time, food type, states, and cities while clearly documenting the assumptions and limitations associated with the available data.

The final Excel dashboard serves as the visual presentation layer of the analysis, allowing users to explore the summarized results through KPIs, charts, geographic visualization, and interactive filters.

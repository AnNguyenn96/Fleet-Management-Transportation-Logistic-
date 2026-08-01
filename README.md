# 🚛 Logistics Transportation Management Dashboard

## 📑 Table of Contents
- [Project Overview](#-project-overview)
- [Data Source](#-data-source)
- [Dataset Description](#-dataset-description)
- [Business Problem Statement](#-business-problem-statement)
- [Excel Techniques Used](#-excel-techniques-used)
- [Dashboard Features](#-dashboard-features)
- [Business Insights](#-business-insights)
- [Recommendations](#-recommendations)

---

## 📌 Project Overview
This project is an interactive Excel dashboard designed to analyse transportation and fleet operations. It provides visibility into transportation costs, trip activity, driver performance, and cargo movement to support operational decision-making and cost control.

The dashboard was built using Pivot Tables, Pivot Charts, VLOOKUP, slicers, and KPI cards to transform raw logistics data into actionable business insights.

---

## 📂 Data Source
This project uses a sample transportation dataset containing operational and financial information related to logistics and fleet management activities.

---

## 🗂 Dataset Description
The dataset includes the following fields:

- Trip Date
- Driver Name
- Buddy Name
- Truck ID
- Origin and Destination
- Trip Classification (Close, Far, Regular)
- Cargo Type
- Distance Travelled (km)
- Salary and Wage Costs
- Transportation Expenses

This data enables analysis of transportation costs, labour allocation, trip trends, and fleet utilisation.

---

## 🎯 Business Problem Statement

- How can transportation costs be monitored and controlled across different months and operational activities?
- How efficiently are drivers, labour costs, and fleet resources being utilised?
- What operational patterns in trip types, cargo movements, and route structures are driving overall performance?
- Where are opportunities to improve route planning, reduce one-way trips, and optimise transportation efficiency?

---

## 🛠 Excel Techniques Used

### Pivot Tables
Used to summarise transportation data by month, driver, trip type, and cargo category.

### Pivot Charts
Created charts to visualise cost trends, trip activity, and operational performance.

### VLOOKUP
Retrieved values from Pivot Tables to populate KPI cards and dynamic dashboard elements.

### Slicers
Added interactive filters to analyse data by month.

### Dashboard Design
Applied KPI cards, formatting, and layout principles to create a clear and user-friendly dashboard.

---

## 📊 Dashboard Features

- Total Transportation Expense
- Salary vs Wage Breakdown
- Driver and Buddy Income Analysis
- Trip Classification Overview
- Total Distance Travelled
- One-Way vs Return Trips
- Monthly Expense Trend
- Monthly Trip Trend
- Cargo Type Distribution
- Last 10 Trips Table

---

## 🔍 Business Insights
<p align="center">
    <img src="Transportation dashboard.png" alt="Employee Analysis" style="border-radius: 10px;">
    </br>
    Logistic Transportation Management Dashboard
</p>

### Labour costs are primarily driven by wages
Wages account for **56%** of total labour costs ($15,100 out of $27,200), indicating a strong reliance on trip-based or hourly compensation.

### Driver earnings were relatively consistent across key drivers.
Antoni and Jason each generated **$5,600**, , suggesting a balanced allocation of labour costs.

### Close trips dominate operations
Close trips represent **16 out of 24 trips (67%)**, showing that most transportation activity occurs on short-distance routes.

### One-way trips indicate route optimisation opportunities
One-way trips account for **67%** of all trips (16 out of 24), suggesting that vehicles may frequently return without cargo.

### Average trip distance is 36 km
A total of **868 km** was travelled across **24 trips**, resulting in an average trip distance of approximately **36 km**.

### Transportation costs vary significantly by month
March recorded the highest monthly transportation expense at **$4,000**, while several months were as low as **$1,000**, indicating fluctuating operational demand.

---

## 💡 Recommendations

| Area | Recommendation | Expected Benefit |
|------|----------------|-----------------|
| Route Planning | Increase return trips by securing backhaul loads | Reduce empty travel and fuel costs |
| Cost Management | Investigate months with unusually high expenses | Improve budget control |
| KPI Monitoring | Track cost per trip and cost per kilometre | Measure operational efficiency |
| Workforce Planning | Maintain balanced driver allocation | Improve resource utilisation |
| Capacity Planning | Use cargo and trip trends to forecast demand | Optimise fleet utilisation |

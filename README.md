# Food Delivery Performance Analysis

## Project Overview
This project analyzes food delivery performance using Python, Pandas, NumPy, Matplotlib, Seaborn, and Power BI.

The main objective is to understand the factors that influence food delivery time, such as traffic, weather, distance, festivals, city category, and multiple deliveries.

## Dataset Information
- Total Records: 38,964
- Total Original Columns: 22
- Dataset Format: CSV
- Dataset: Food Delivery Dataset

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Power BI
- Jupyter Notebook
- VS Code

## Project Workflow

1. Loaded the dataset using Pandas.
2. Explored dataset structure and statistical information.
3. Analyzed delivery time based on different factors.
4. Created charts and visualizations using Matplotlib and Seaborn.
5. Exported the analysis dataset to CSV.
6. Built an interactive dashboard using Power BI.

## Key Insights

- Traffic: Jam traffic has the highest average delivery time (31.44 minutes).
- Weather: Fog has the highest average delivery time (29.22 minutes).
- City Category: Semi-Urban has the highest average delivery time (49.69 minutes).
- Multiple Deliveries: Delivery time increases with the number of multiple deliveries.
- Festival: Average delivery time is higher during festivals (45.47 minutes).
- Order Period: Evening orders have the highest average delivery time (28.58 minutes).
- Distance: Distance and delivery time have a positive correlation of approximately 0.32.

## Power BI Dashboard

The interactive dashboard includes:
- Total Orders
- Average Delivery Time
- Maximum Delivery Time
- Minimum Delivery Time
- Traffic Analysis
- Weather Analysis
- City-wise Delivery Analysis
- Festival Impact
- Multiple Deliveries Analysis
- Order Period Analysis
- Distance vs Delivery Time

## Business Recommendations

- Improve delivery planning during heavy traffic.
- Consider weather conditions when estimating delivery times.
- Improve delivery coverage in Semi-Urban areas.
- Optimize multiple-delivery assignments.
- Plan additional delivery capacity during festivals.
- Monitor evening delivery demand.

## Project Files

- `step1.ipynb` – Python analysis notebook
- `food_delivery_final.csv` – Final analysis dataset
- `Food_Delivery_Analysis.pbix` – Power BI dashboard
- Analysis CSV files – Individual analysis results

## Conclusion

This project demonstrates how Python-based data analysis and Power BI visualization can be used to understand food delivery performance and identify useful business insights.
## Dashboard Preview

![Food Delivery Performance Dashboard](dashboard.png)

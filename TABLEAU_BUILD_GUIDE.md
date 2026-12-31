# Tableau Build Guide

## 1. Connect data
1. Open Tableau Public or Tableau Desktop.
2. Under Connect, choose **Text File**.
3. Select `ev_market_dataset.csv`.
4. Check that numeric fields are numbers and text fields are dimensions.

## 2. Create these calculated fields (optional)
- Total Units Sold: `SUM([Annual_Units_Sold])`
- Average Driving Range: `AVG([Driving_Range_km])`
- Average Customer Rating: `AVG([Customer_Satisfaction_5])`
- Average Vehicle Price: `AVG([Average_Price_USD])`

## 3. Build worksheets
1. **Sales by Manufacturer:** Manufacturer → Rows; Annual_Units_Sold → Columns; aggregation SUM; sort descending; Bar.
2. **Sales by Battery Technology:** Battery_Technology → Rows; SUM(Annual_Units_Sold) → Columns; Bar.
3. **Sales by Vehicle Category:** Vehicle_Category → Rows; SUM(Annual_Units_Sold) → Columns; Bar.
4. **Average Range by Category:** Vehicle_Category → Columns; AVG(Driving_Range_km) → Rows.
5. **Customer Rating by Manufacturer:** Manufacturer → Rows; AVG(Customer_Satisfaction_5) → Columns.
6. **Sales by Country:** Country → Rows; SUM(Annual_Units_Sold) → Columns.

## 4. Build KPI cards
Create separate sheets for SUM(Annual_Units_Sold), AVG(Driving_Range_km), AVG(Customer_Satisfaction_5), and AVG(Average_Price_USD). Put each measure on Text in the Marks card and enlarge the text.

## 5. Assemble dashboard
1. Click **New Dashboard**.
2. Add KPI cards across the top.
3. Add manufacturer and battery charts in the middle.
4. Add category and range charts below.
5. Add filters for Year, Country, Vehicle_Category and Battery_Technology.
6. For each filter choose **Apply to Worksheets → All Using This Data Source**.
7. Give it the title **Electric Vehicle Market Performance & Insights**.
8. Keep labels readable and use a consistent blue/white theme.

## 6. Publish Tableau version
In Tableau Public, sign in and choose **Save to Tableau Public**. Copy the public workbook URL once published. Never share your password.

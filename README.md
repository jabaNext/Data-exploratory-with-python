# Business Questions

This analysis aims to answer:

Which countries generate the most revenue?

What are the top-performing chocolate products?

Is there a relationship between boxes shipped and sales revenue?

How do sales fluctuate over time?

Which transactions represent extreme values?

## Exploratory Data Analysis
## Sales by Country

The dataset shows varying performance across different markets.

Top Revenue Countries
Country	Revenue
Australia	$1,137,367
UK	$1,051,792
India	$1,045,800
USA	$1,035,349
Canada	$962,899
New Zealand	$950,418
Insight

Australia generates the highest revenue, indicating strong demand and market penetration.

## Top-Selling Products

Top products by total revenue:

Product	Revenue
Smooth Silky Salty	$349,692
50% Dark Bites	$341,712
White Choc	$329,147
Peanut Butter Cubes	$324,842
Eclairs	$312,445
Insight

A small group of products contributes a significant portion of total revenue, suggesting high customer preference for these items.

## Shipment Distribution

Boxes shipped statistics:

Metric	Value
Average	162 boxes
Minimum	1 box
Maximum	709 boxes

Largest shipment:

Salesperson: Van Tuxwell

Country: Canada

Boxes Shipped: 709

Insight

Large shipments likely represent wholesale or distributor orders.

## Lowest Sales Transaction

Lowest recorded sale:

Product	Amount
99% Dark & Pure	$7
Insight

Some niche products generate very low sales, which may indicate low demand or limited marketing exposure.

## Sales vs Shipment Volume

Scatter plot analysis shows a strong positive relationship between:

Boxes shipped

Sales revenue

Correlation analysis confirms this relationship.

Insight

Higher shipment volumes consistently produce higher sales revenue.

## Sales Over Time

Time series analysis highlights fluctuations in sales activity across different dates.

Possible reasons include:

Seasonal demand

Promotional campaigns

Regional purchasing patterns

# Key Findings
## Market Performance

Australia, UK, and India represent high-performing markets.

## Product Concentration

A small number of chocolate products drive a large share of revenue.

## Bulk Orders Matter

Large shipments significantly impact total revenue.

## Revenue Distribution

Sales vary widely from $7 to $22,050, indicating different customer segments.

## Business Recommendations
## Expand in High-Revenue Markets

Focus marketing and distribution in:

Australia

UK

India

USA

Potential strategies:

regional promotions

expanded retail partnerships

targeted advertising

## Promote Best-Selling Products

Increase visibility for top products:

Smooth Silky Salty

50% Dark Bites

White Choc

Marketing ideas:

bundle deals

featured promotions

loyalty discounts

## Strengthen Wholesale Strategy

Since large shipments generate high revenue:

Possible actions:

bulk pricing discounts

distributor partnerships

B2B sales programs

## Reevaluate Low-Performing Products

Products with extremely low sales should be reviewed.

Options:

improve marketing

adjust pricing

discontinue underperforming products

# Project Structure
Chocolate-Sales-Analysis
│
├── data
│   └── Chocolate Sales.csv
│
├── notebooks
│   └── chocolate_sales_analysis.ipynb
│
├── visuals
│   ├── sales_by_country.png
│   ├── product_sales.png
│   ├── sales_vs_boxes.png
│   └── time_series_sales.png
│
└── README.md

🚀 Skills Demonstrated

Data Cleaning

Exploratory Data Analysis

Data Visualization

Business Insight Generation

Python Data Analysis

Analytical Thinking

📌 Conclusion

This project demonstrates how Python-based data analysis can transform raw sales data into actionable business insights, enabling organizations to make data-driven decisions regarding markets, products, and sales strategy.

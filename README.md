This notebook performs an exploratory data analysis (EDA) on an E-commerce Sales Dataset (300 rows, 14 columns, zero nulls/duplicates):

Data

• Tracks 2025 orders totaling $9.79M in sales and $1.08M in profit (~11% margin).
• Laptops and Mobiles (led by Dell and Samsung) generate the highest revenue, while the USA and India are the top markets.

Tasks Performed

• Setup & Cleaning: Installed dependencies (pandas, matplotlib, seaborn, openpyxl), loaded the Excel file, inspected data types/summary stats, and checked for missing or duplicate values.
• KPI & Grouping Calculations: Computed total sales/profit, counted unique products (12), ranked top products/brands, aggregated monthly sales trends, and reshaped country-level data (melt()).
• Data Visualization (8 Charts): Created bar charts (top products, top brands, sales vs. profit by country), a brand share pie chart, a brand order countplot, a monthly sales line plot, a category profit boxplot, and a discount vs. profit scatter plot.

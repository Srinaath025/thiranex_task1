Sales & Revenue Analysis Dashboard
1. Dataset Fields

customer_region, discount_percent, discounted_price, order_date, order_id,
payment_method, price, product_category, product_id, quantity_sold,
rating, review_count, total_revenue

2. Recommended Visualizations
Business Question	Visualization	Fields
Total Revenue	Card	Total Revenue
Total Orders	Card	Total Orders
Total Quantity	Card	Total Quantity
Average Discount	Card	Avg Discount
Revenue Trend	Line Chart	order_date, total_revenue
Revenue by Region	Clustered Column Chart	customer_region, total_revenue
Revenue by Category	Bar Chart	product_category, total_revenue
Revenue by Payment Method	Donut Chart	payment_method, total_revenue
Quantity by Category	Column Chart	product_category, quantity_sold
Ratings vs Reviews	Scatter Plot	rating, review_count
3. DAX Measures
Total Revenue = SUM('amazon_sales_data'[total_revenue])
Total Quantity = SUM('amazon_sales_data'[quantity_sold])
Total Orders = DISTINCTCOUNT('amazon_sales_data'[order_id])
AOV = DIVIDE([Total Revenue],[Total Orders])
Avg Discount = AVERAGE('amazon_sales_data'[discount_percent])
Avg Rating = AVERAGE('amazon_sales_data'[rating])
Estimated Cost = SUM('amazon_sales_data'[price]) - SUM('amazon_sales_data'[discounted_price])
YearMonth = FORMAT('amazon_sales_data'[order_date],"YYYY-MM")


5. Dashboard Pages

Page 1: Executive Dashboard
- KPI Cards
- Revenue Trend
- Revenue by Region
- Revenue by Payment Method

Page 2: Product Performance
- Top Products
- Revenue by Category
- Quantity by Category
- Rating Analysis


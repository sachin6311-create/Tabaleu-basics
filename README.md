# Tabaleu-basics

Tableau Assignment – Questions & Detailed Answers
(Q1–Q10)

Q1. Explain what Tableau is and why it is preferred over traditional
spreadsheet tools. Also mention any two industries and one use case.

Answer:
What is Tableau?

Tableau is a data visualization and business intelligence (BI) tool used to analyze data and
create interactive dashboards.

Why Tableau is preferred:

• Handles large datasets efficiently

• Drag-and-drop interface (no heavy coding required)

• Interactive dashboards and visual storytelling

• Real-time data connectivity

• Advanced visualizations like maps and trend lines

Industries:

• Healthcare
• Retail / E-commerce
Use Case (Retail): A retail company uses Tableau to track sales performance, analyze customer behavior, and
identify top-selling products to improve profitability.

Q2. After connecting to Sample Superstore dataset:

a) List the main types of fields available.

Answer:
• Time-based fields: Order Date, Ship Date
• Geographical fields: Country, State, City, Region
• Numerical fields (Measures): Sales, Profit, Quantity, Discount
• Categorical fields (Dimensions): Category, Sub-Category, Segment
b) Identify any four Dimensions and any four Measures.
Dimensions (Blue):
• Category
• Sub-Category
• Region
• Customer Name
Measures (Green):
• Sales
• Profit
• Quantity
• Discount

Q3. Create a Bar Chart showing Total Sales by Category.
Answer:
Steps:
• Drag Category to Rows
• Drag Sales to Columns
• Tableau creates a bar chart automatically
Rows: Category
Columns: Sales
Aggregation: SUM(Sales) (default)

Q4. What insight can be gained by comparing Sales and Profit? Create chart
for Profit by Sub-Category.
Answer:
Comparing Sales and Profit shows that high sales do not always mean high profit. Some products may generate
losses due to high discounts or costs.
Steps to create Profit by Sub-Category chart:
• Drag Sub-Category to Rows
• Drag Profit to Columns
• Sort descending
• Add color based on profit/loss

Q5. Create a Line Chart to show Sales Trend over Order Date.

Answer:

Date Level: Month (best balance of detail and readability)
Steps:
• Drag Order Date to Columns
• Change to Month (Continuous)
• Drag Sales to Rows
• Select Line Chart

Q6. Apply a Basic Filter for Region = West and Category = Technology.

Answer:

Shelf Used: Filters Shelf
Steps:
• Drag Region to Filters and select West
• Drag Category to Filters and select Technology
• Click OK

Q7. Explain the business importance of geographical analysis and create a
map.

Answer:

Geographical analysis helps identify high and low performing regions, optimize logistics, and support location-based
decisions.
Steps to create map:
• Drag State to the view
• Tableau creates a map automatically
• Drag Sales to Color
Q8. Difference between Worksheet and Dashboard.

Answer:

Worksheet: Single visualization used for detailed analysis.
Dashboard: Combination of multiple worksheets with interactivity.
Dashboards are more useful because they provide a complete view and help in quick decision-making.

Q9. What is Tableau Prep and how to clean data?

Answer:

Tableau Prep is a data preparation tool used to clean, transform, and combine data before analysis.
Steps:
• Remove null values using filters
• Remove duplicates using deduplication
• Change incorrect data types (e.g., string to date or number)

Q10. Retail Manager Analysis

Answer:

Charts Used:
• Bar Chart for Profit by Category
• Bar Chart for Profit by Region
• Line Chart for Sales Trend
Insights:
• Technology generates highest profit
• Central region performs poorly
• Sales show trend over time
Business Impact:
• Focus on profitable categories
• Improve low-performing regions
• Use trends for planning and decision-making

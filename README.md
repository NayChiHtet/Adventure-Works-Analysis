# Adventure Works Product Performance Dashboard

Actionable Insights Over Aesthetics — Power BI Dashboard built with Maven Analytics Adventure Works dataset.


## 🎯 The Mission

Too many analysts focus on making dashboards look beautiful while forgetting the real purpose:

> Delivering clear, actionable insights that help businesses make better decisions.

This project was built with that principle in mind. Every visual is designed to answer real business questions instead of just looking good.

## 📊 Key Insights

- Overall Performance: $24.9M Total Revenue | $10.5M Profit | 25.2K Orders | 2.17% Return Rate
- Accessories dominate with 17K orders, making it the strongest category
- Sport-100 Helmets (Blue, Red, Black) are top performers but some are missing monthly profit targets
- "Shorts" is the most returned product type — clear red flag for quality, sizing, or pricing review
- Strong revenue growth trend since mid-2021 with visible monthly fluctuations
- Interactive product drill-through reveals orders, revenue, and profit vs. targets + return patterns (example: Sport-100 Helmet, Blue)
- Geographic view showing performance concentration in North America, Europe, and Pacific regions
This dashboard turns data into a clear pathway for action — what to push harder, what to fix, and where to investigate further.

## 🖼 Project Screenshots

1. Business Overview Report 
2. Retail Sales Data Analysis Report  
3. Order Quantity Report
4. Product Performance Analysis Report
5. Pareto (80/20) Principle Cumulative Sales %
6. Customer Segmentation Analysis Report
7. Key Influencers
8. Product Decomposition Tree
9. Geology & Return Report
10. Table Summary, Month to Date, Year to Date
11. Recommendations


## 🛠 Built With

- Microsoft Power BI
- Maven Analytics – Adventure Works Dataset
- Focus on clean DAX measures, smart interactivity, and business-driven layout



## 💡 Tools & Skills 

- Power BI Data Modeling
- Data Cleaning and Relationships
- DAX Measures 
- Dashboard Design and Theming
- Business Storytelling

## 🧹 Data Cleaning & Modeling

###  Calendar Table
Created a custom calendar table to support time intelligence features with:
- Month Name
- Day Name
- Quarter
- Start of Quarter
- Start of Month
- Start of Week

###  Customer Lookup Table
Added the following enriched columns:
- Full Name (First + Last)
- Is_Parent (Flag for customers with children)
- Age Group
- Income Level: categorized as:
  - Lower Middle Class  
  - Middle Class  
  - Upper Middle Class

###  Product Lookup Table
- Added **Gender Type** to define if the product is for Men, Women, or Unisex.

###  Sales Final Table
Merged yearly sales data (2020, 2021, 2022) into one unified **Sales Final Table** for consolidated analysis.

###  Measures Table
Created a centralized **Measure Table** with the following DAX measures:

- Total_Revenue
- Total_Cost
- Total_Orders
- Total_Quantity_Sold
- Total_Returned_Quantity
- Profit_Margin
- Profit_Margin_%
- Return_Rate_%

## 🚀 Key Features

- 📦 **Unified Sales Data**: Combined data from three years (2020–2022) into a single, clean dataset.
- 📊 **Interactive Dashboard**: Dynamic slicers, filters, and visualizations for exploring trends by product, region, and category.
- 🧠 **Smart Measures**: Custom DAX calculations for profit margin, return rate, total cost, quantity, and revenue.
- 🌍 **Geographical Insights**: Country- and continent-level breakdown of orders and revenue.
- 📆 **Time Intelligence**: Custom calendar table enables monthly, quarterly, and yearly trend analysis.
- 👥 **Customer Segmentation**: Demographic attributes such as income level, age group, and parental status used for enhanced analysis.
- 🧺 **Product Category Analysis**: Insights by Bikes, Accessories, and Clothing — including return behaviors and order patterns.
- 🎨 **Consistent Branding**: Custom color palette and branded visuals using Adventure Works' logo and theme.

---



## 📊 Key Visuals
-  Sales and orders by **continent** and **country**
-  Top 10 best-selling **products**
-  Orders by **category** (Accessories, Bikes, Clothing)
-  Monthly **trendline** of total revenue (2020–2022)

🔍 Key Insights
- Track which product categories drive the most revenue.
- Analyze seasonal trends using calendar-based sales data.
- Identify top-performing regions or customer types.
- Understand return patterns and how they affect net sales.



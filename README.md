# Meridian Retail Sales Performance Analysis (Jan – Oct 2026)

An end-to-end Excel data analysis and interactive dashboard evaluating Meridian Retail's sales performance, profitability, regional trends, and discount impact across Nigeria between January and October 2026.

## The problem

Management needed a clear picture of revenue drivers, profitability, customer behaviour, and whether discounting was improving financial returns. Specifically, this analysis set out to answer seven core business questions:

- How did sales perform over the different months, and which months recorded the highest and lowest revenue?
- Which product or product category generated the highest and lowest revenue?
- Which customer segment contributed the most to the business's revenue?
- Which sales channel generated the highest revenue?
- Which states generated the highest revenue and Estimated Gross Profit, and are they the same?
- Do products or product categories with higher discounts necessarily generate higher revenue or profit?
- What actionable recommendations can management take to improve overall sales performance?

## The data

- **Source:** Meridian Retail synthetic sales dataset (provided for the Excel Data Analysis Practical Project).
- **Number of rows:** 400 raw records (397 valid orders analysed after removing 3 incomplete/invalid records).
- **Columns used:** 13 original fields (`Order_ID`, `Order_Date`, `Customer_ID`, `Customer_Segment`, `State`, `Product_Category`, `Product_Name`, `Quantity`, `Unit_Price_NGN`, `Unit_Cost_NGN`, `Discount_Rate`, `Payment_Method`, `Sales_Channel`) plus 7 calculated columns (`Gross Sales`, `Month`, `Discount Amount`, `Net Revenue`, `Total Cost`, `Estimated Gross Profit`, `Profit Margin (%)`).
- **Time period:** January 1, 2026 to October 31, 2026.

## What I did

1. **Cleaned the data:** Kept the raw dataset untouched on a separate sheet and documented all cleaning actions in a Cleaning Log. Excluded 3 unusable rows (`RT0306` missing quantity, `RT0327` missing unit price, `RT0381` unrecorded date), corrected negative quantity (`RT0348`: `-2` to `2`) and out-of-range discount rate (`RT0365`: `1.2` to `10%`), converted text-formatted currency (`"₦2,800"` to `2800`) and text dates into standard formats, fixed inconsistent capitalisation, and corrected product-category mismatches (`RT0072`, `RT0093`, `RT0116`, `RT0220`, `RT0243`).
2. **Built KPI cards:**
   - **Total Net Revenue:** ₦9,430,550
   - **Estimated Gross Profit:** ₦3,240,550
   - **Total Number of Orders:** 397
3. **Made PivotTables and charts:**
   - **PivotTables:** Net Revenue by Month; Net Revenue & Estimated Gross Profit by State; Net Revenue by Product & Product Category; Net Revenue by Customer Segment; Net Revenue by Sales Channel; Net Revenue by Payment Method; and Discount Amount, Net Revenue & Estimated Gross Profit by Product & Product Category.
   - **Charts:** Net Revenue by Month (Line Chart), Net Revenue by Product Category (Column/Bar Chart), Net Revenue by Customer Segment (Column/Bar Chart),and Net Revenue by Payment Method (Pie chart) 
4. **Added slicers:** Interactive slicers connected to the dashboard visuals  Sales Channel ans State

## Dashboard

![Dashboard](<Meridian-Retail-Dashboard.png.png>)

## Key findings

- **Monthly & Regional Leaders:** October recorded the highest net revenue at **₦1,097,230** while March recorded the lowest at **₦564,240**. Across locations, **Lagos State** led in both net revenue (**₦2,879,060**) and estimated gross profit (**₦973,860**), followed by **Oyo State** (**₦2,029,965** revenue; **₦702,265** profit), while **Abuja (FCT)** recorded the lowest (**₦697,895** revenue; **₦239,795** profit).
- **Category, Product, Channel & Segment Performance:** **Electronics** generated the highest category revenue at **₦3,979,000** (42.2% of total net revenue) led by **Power Bank** (**₦2,469,375**), whereas **Personal Care** generated the lowest at **₦927,650** (9.8%) with **Soap Pack** lowest at **₦208,600**. **Corporate** customers contributed the most (**₦3,262,820** or 34.6%), and **Physical Stores** outperformed **Online** (**₦5,048,115** vs. **₦4,382,435**).
- **Discount Impact on Revenue & Profit:** Higher total discounts did not necessarily generate higher revenue or profit. While Electronics had the highest total discount (**₦196,000**) due to high unit prices and volume, **Home & Living** received more in total discounts (**₦120,450**) than **Fashion** (**₦111,150**) yet generated lower net revenue (**₦1,959,050** vs. **₦2,564,850**) and lower profit (**₦711,850** vs. **₦877,650**). Similarly, **Body Lotion** received higher discounts (**₦25,600**) than **Cap** (**₦21,200**) or **USB Cable** (**₦21,000**) but earned less net revenue (**₦337,900**) and profit (**₦132,700**).

## Recommendations

1. Because **Electronics (especially Power Banks, Earphones) and Sneakers** drive the largest share of net revenue and gross profit without relying on heavy discounting, I recommend **prioritising inventory availability and stock replenishment for these top-performing items**, so that the business prevents stockouts and protects its core revenue stream.
2. Because **Personal Care products (particularly Soap Pack) and heavy discounting in Home & Living** yielded the lowest revenue and profit returns, I recommend **reviewing pricing and promotional strategies—shifting away from blanket discounts toward product bundling and targeted visibility**, so that profit margins improve without eroding revenue.
3. Because **Physical Stores outperformed Online (53.5% vs. 46.5%) and Abuja (FCT) lagged significantly behind Lagos and Oyo**, I recommend **investing in targeted digital marketing and localized promotions in Abuja (FCT) alongside online checkout/visibility improvements**, so that underperforming regions and online sales capture greater market share.

## Limits

- **Operating expenses are excluded:** Estimated Gross Profit (`Net Revenue − Total Cost`) only accounts for product acquisition costs and does not include rent, logistics, marketing, salaries, or taxes.
- **Incomplete 12-month view & unconfirmed corrections:** The dataset only covers 10 months (January–October 2026), missing November and December holiday sales. Additionally, two corrected records (`RT0348` negative quantity and `RT0365` 120% discount rate) were adjusted based on logical assumptions and still require operational confirmation, while customer demographic details beyond segment and state are unavailable.

## Files

- [Excel workbook](Cowrywise_Final_Project_Retail_Sales.xlsx)
- [Dashboard PDF](<Meridian-Retail-Dashboard.png.pdf>)

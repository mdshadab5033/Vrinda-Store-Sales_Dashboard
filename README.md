# Vrinda-Store-Sales_Dashboard
🛍️ Vrinda Store – Annual Sales Report 2022 | Excel Interactive Dashboard

Dashboard Preview

<!-- Add your dashboard screenshot as images/dashboard.png -->
1️⃣ Business Problem

Vrinda Store is an online fashion retailer selling through Amazon, Flipkart, Myntra and other channels. It has a year of raw order data but no clear picture of who its customers are, where they buy from, and when sales peak. Without this, marketing spend for 2023 is guesswork.

2️⃣ Goal of the Dashboard

Build an interactive annual sales report for 2022 that lets the business:

Compare sales and orders in a single view
Identify its best months, states, channels and customer segments
Filter everything instantly by Month, Channel and Category (slicers)
Turn the findings into a clear 2023 growth strategy
3️⃣ Walkthrough of Key Visuals
Visual	What it shows
Sales vs Orders (combo chart)	Monthly sales (columns) and order count (line) on a secondary axis
Men vs Women (pie)	Share of sales by gender
Order Status (pie)	Delivered / Cancelled / Returned / Refunded split
Top 5 States (bar)	States contributing the most revenue
Age Group vs Gender (column)	Which customer segment orders the most
Orders by Channel (pie)	Contribution of Amazon, Myntra, Flipkart, etc.
Slicers	Month, Channel, Category – connected to all charts
4️⃣ Business Impact & Insights
Area	Finding
Scale	~31,000 orders and ~₹21.2M in sales
Peak month	March – highest sales (~₹1.93M) and orders (2,819)
Gender	Women ≈ 64% of sales vs men ≈ 36%
Order status	~92% delivered; cancelled + returned + refunded ≈ 8%
Top states	Maharashtra, Karnataka, Uttar Pradesh ≈ 36% of sales
Age group	"Adult" (31–49) ≈ 50% of orders; Adult women are the largest segment
Channels	Amazon (~35% of orders), Myntra, Flipkart ≈ 80% combined
Trend	Sales decline gradually from September to November
✅ Recommendation

Target women aged 30–49 in Maharashtra, Karnataka and Uttar Pradesh with ads, offers and coupons on Amazon, Myntra and Flipkart.

Also: run promotions for the Sept–Nov slowdown and investigate the ~8% cancellations/returns.

🔧 Project Workflow
Data Cleaning – standardized Gender (M/Man → Men, W/Women → Women), cleaned sizes, removed null/invalid rows → 31,047 rows × 21 columns
Feature Engineering
Age Group: =IF(E2>=50,"Senior",IF(E2<=30,"Teenager","Adult"))
Month: =TEXT(G2,"mmm")
Analysis – 6 pivot tables answering the business questions
Dashboard – pivot charts, hidden gridlines, consistent theme, slicers linked via Report Connections
🛠️ Tools & Skills

Microsoft Excel · Pivot Tables & Charts · Slicers · Data Cleaning · Formulas (IF, TEXT) · Dashboard Design · Business Insight Writing

📁 Repository Structure
vrinda-store-excel-dashboard/
├── dashboard/Vrinda_Store_Data_Analysis.xlsx   # data + pivots + interactive dashboard
├── data/vrinda_store_cleaned.csv               # cleaned dataset
├── images/dashboard.png                        # dashboard screenshot
├── README.md
├── LICENSE
└── .gitignore
▶️ How to Use
Download dashboard/Vrinda_Store_Data_Analysis.xlsx
Open in desktop Microsoft Excel (slicers don't work in Excel web/mobile)
Go to the Vrinda Store Report Dashboard sheet and use the slicers
🙏 Acknowledgement

Guided learning project based on the tutorial "Full Project in Excel with Interactive Dashboard" by Rishabh Mishra (YouTube). Dataset and problem statement are from the tutorial; the analysis was reproduced and documented by me.

👤 Author

Mohammad Shadab Alam – MSc AI & ML, Jamia Millia Islamia LinkedIn · GitHub

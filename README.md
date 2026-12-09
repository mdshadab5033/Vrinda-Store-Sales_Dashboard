# Vrinda-Store-Sales_Dashboard
# 🛍️ Vrinda Store – Annual Sales Report 2022 | Excel Interactive Dashboard

![Dashboard Preview](Dashboard.png)

📥 **[Download the Excel Dashboard](https://github.com/mdshadab5033/Vrinda-Store-Sales_Dashboard/raw/main/Vrinda%20Store%20Data%20Analysis%20Excel%20Dashboard.xlsx)** 
*(Open in desktop Microsoft Excel to use the interactive slicers.)*

---

## 1️⃣ Business Problem
Vrinda Store is an online fashion retailer selling through Amazon, Flipkart, Myntra and other channels. It has a year of raw order data but no clear picture of **who its customers are, where they buy from, and when sales peak**. Without this, marketing spend for 2023 is guesswork.

## 2️⃣ Goal of the Dashboard
Build an interactive **annual sales report for 2022** that lets the business:
- Compare sales and orders in a single view
- Identify its best months, states, channels and customer segments
- Filter everything instantly by **Month, Channel and Category** (slicers)
- Turn the findings into a clear **2023 growth strategy**

## 3️⃣ Walkthrough of Key Visuals
| Visual | What it shows |
|---|---|
| **Sales vs Orders** (combo chart) | Monthly sales (columns) and order count (line) on a secondary axis |
| **Men vs Women** (pie) | Share of sales by gender |
| **Order Status** (pie) | Delivered / Cancelled / Returned / Refunded split |
| **Top 5 States** (bar) | States contributing the most revenue |
| **Age Group vs Gender** (column) | Which customer segment orders the most |
| **Orders by Channel** (pie) | Contribution of Amazon, Myntra, Flipkart, etc. |
| **Slicers** | Month, Channel, Category – connected to all charts |

## 4️⃣ Business Impact & Insights

| Area | Finding |
|---|---|
| **Scale** | ~31,000 orders and ~₹21.2M in sales |
| **Peak month** | **March** – highest sales (~₹1.93M) and orders (2,819) |
| **Gender** | **Women ≈ 64%** of sales vs men ≈ 36% |
| **Order status** | ~92% delivered; cancelled + returned + refunded ≈ 8% |
| **Top states** | Maharashtra, Karnataka, Uttar Pradesh ≈ 36% of sales |
| **Age group** | "Adult" (31–49) ≈ 50% of orders; Adult women are the largest segment |
| **Channels** | Amazon (~35% of orders), Myntra, Flipkart ≈ 80% combined |
| **Trend** | Sales decline gradually from September to November |

### ✅ Recommendation
> **Target women aged 30–49 in Maharashtra, Karnataka and Uttar Pradesh with ads, offers and coupons on Amazon, Myntra and Flipkart.**

Also: run promotions for the Sept–Nov slowdown and investigate the ~8% cancellations/returns.

---

## 🔧 Project Workflow
1. **Data Cleaning** – standardized `Gender` (`M`/`Man` → Men, `W`/`Women` → Women), cleaned sizes, removed null/invalid rows → **31,047 rows × 21 columns**
2. **Feature Engineering**
   - Age Group: `=IF(E2>=50,"Senior",IF(E2<=30,"Teenager","Adult"))`
   - Month: `=TEXT(G2,"mmm")`
3. **Analysis** – 6 pivot tables answering the business questions
4. **Dashboard** – pivot charts, hidden gridlines, consistent theme, slicers linked via *Report Connections*

## 🛠️ Tools & Skills
Microsoft Excel · Pivot Tables & Charts · Slicers · Data Cleaning · Formulas (`IF`, `TEXT`) · Dashboard Design · Business Insight Writing

## 📁 Repository Files
```
Vrinda-Store-Sales_Dashboard/
├── Dashboard.png                                      # dashboard screenshot
├── Vrinda Store Data Analysis Excel Dashboard.xlsx    # data + pivots + interactive dashboard
└── README.md
```

## ▶️ How to Use
1. Download the Excel file using the link at the top.
2. Open it in **desktop Microsoft Excel** (slicers don't work in Excel web/mobile).
3. Go to the **Vrinda Store Report Dashboard** sheet and use the Month / Channel / Category slicers.

📚 Data Source

Dataset and problem statement: Vrinda Store sample project by Rishabh Mishra (YouTube). Dashboard build, analysis and insights documented by me in Excel.

## 👤 Author
**Mohammad Shadab Alam** – MSc AI & ML, Jamia Millia Islamia
🔗 https://www.linkedin.com/in/mohammad-shadab-alam-816378263/ · 💻https://github.com/mdshadab5033
Guided learning project based on the tutorial "Full Project in Excel with Interactive Dashboard" by Rishabh Mishra (YouTube). Dataset and problem statement are from the tutorial; the analysis was reproduced and documented by me.

👤 Author

Mohammad Shadab Alam – MSc AI & ML, Jamia Millia Islamia LinkedIn · GitHub

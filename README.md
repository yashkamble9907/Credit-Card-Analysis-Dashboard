# 💳 Credit Card Transaction & Customer Analysis (Power BI)

An interactive **Power BI** report that tracks a credit card portfolio's revenue, transactions and customer mix week by week, so the business can see which segments, cards and spending categories drive income.

**Business question:** where does card revenue come from, and which customer and card segments should the bank focus on?

## 📌 Key insights (FY 2023, 10,108 weekly card records)
- **Total revenue ≈ $55.3M** (transaction amount $44.5M + interest $7.8M + annual fees).
- **Blue cards generate 83 % of revenue**; Silver 10 %, Gold 4 %, Platinum 2%, so the premium tiers are under-penetrated.
- **Bills is the top spending category** ($13.8M), followed by Entertainment and Fuel (~$9.5M and ~$9.3M each).
- **Swipe dominates** (63 % of revenue), then chip (31 %); online is only 6 %.
- **Businessmen** ($17.4M) and **white-collar** customers ($10.1M) are the highest-value segments.
- **TX, NY and CA** lead revenue (about $12.6–12.8M each).
- 57.5 % of cards were activated within 30 days; 6.1 % of accounts are delinquent.

![Revenue summary](revenue_summary.png)

## 📊 Report pages
**1. Transaction Report**
- KPI cards: revenue, interest earned, transaction amount, transaction volume
- Quarterly revenue vs transaction volume (combo chart)
- Revenue by card category, expense type, use type (swipe/chip/online), customer job and education level
- Card-category summary table
- Slicers: quarter, week, card category, gender, income group

**2. Customer Report**
- KPI cards: revenue, interest earned, income, customer satisfaction score
- Weekly revenue trend by gender
- Revenue by age group, income group, marital status, dependents, education and state (split by gender)
- Customer-job table (income, interest, revenue)
- Slicers: quarter, week, card category, use type

## 🛠 Tools
Power BI Desktop · Power Query (data cleaning, type fixes) · DAX calculated columns (Revenue, Age Group, Income Group) · data model joining cards and customers on `Client_Num`

## 📁 Files
```text
Credit Card Analysis.pbix   # Power BI report
Credit Card.csv             # weekly card transactions (10,108 rows)
customer.csv                # customer demographics (10,108 rows)
revenue_summary.png         # summary chart computed from the CSVs
```

## ▶️ Open it
Download `Credit Card Analysis.pbix` and open it in Power BI Desktop (free).

## 👤 Author
**Yash Kamble**, Chemical Engineering, IIT (ISM) Dhanbad · [LinkedIn](https://www.linkedin.com/in/yash-kamble-b92661287/)

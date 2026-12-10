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

## 📊 Report contents
- **Transaction report:** revenue, interest, transaction amount and count; week-over-week trend; breakdown by card category, expense type, use type (swipe/chip/online) and quarter.
- **Customer report:** revenue by age group, gender, income band, job, education, marital status and state; customer satisfaction.
- Slicers for quarter, gender, card category and week.

## 🛠 Tools
Power BI Desktop · Power Query (cleaning and type fixes) · DAX (revenue, week-over-week change, age and income groups) · data modelling (Card ↔ Customer on `Client_Num`)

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

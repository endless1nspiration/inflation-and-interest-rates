<p align="center"><img src="dashboard/banner.svg" alt="Inflation Cooled, Rates Stayed High banner" width="100%"></p>

<p align="center"><img src="dashboard/poster.gif" alt="Fed funds rate and core inflation, 2022 to 2026" width="100%"></p>


# Inflation and Interest Rates Dashboard

![FRED](https://img.shields.io/badge/FRED-Data-162398?style=for-the-badge&labelColor=0B124C) ![Excel](https://img.shields.io/badge/Excel-Cleanup-C65054?style=for-the-badge&labelColor=0B124C) ![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-162398?style=for-the-badge&labelColor=0B124C)

**Project 1 of 2** · Excel to Power BI · Next: [Unpaid Invoice Tracker →](https://github.com/endless1nspiration/late-customer-payments)

I wanted to see what happened to prices after the Federal Reserve started raising interest rates in 2022.

### 🎬 Watch the demo

It walks through the dashboard one year at a time, from 2022 to 2026.

VIDEO_HERE



## What I did

I pulled 10 sets of public data from FRED, like inflation, the Fed's interest rate, Treasury yields, mortgage rates and unemployment. Some of it came in daily or weekly, so I averaged everything by month in Excel. Then I worked out how much prices rose compared to a year earlier, along with a few other numbers like the real interest rate. Finally I brought it all into Power BI and built a one-page dashboard with a button for each year.

All of this covers 59 months, from December 2021 to October 2026.

![Dashboard](dashboard/dashboard.png)

## What I found

- Prices rose quickly. Core inflation hit its highest point, 5.6%, in September 2022.
- The Fed fought back by raising its rate from almost 0% to 5.33% by August 2023.
- By May 2023 the Fed's rate had passed inflation.
- For 26 months, from July 2022 to August 2024, short-term borrowing cost more than long-term borrowing. This usually happens before the economy slows down.
- Home loans got more expensive. The 30-year mortgage rate peaked at 7.6% in October 2023 and is still around 7.3%.
- Inflation is now 3.3%, which is still above the Fed's 2% goal.

## Year by year

Click a year to see what happened.

<details>
<summary><b>2022</b> · Prices took off</summary>
<br>

The Fed started raising its rate in March and went from almost 0% to 4.1% by December. Core inflation still hit 5.6% in September. In July, short-term borrowing started costing more than long-term borrowing.

</details>

<details>
<summary><b>2023</b> · The Fed caught up</summary>
<br>

By May the Fed's rate had passed inflation, and it topped out at 5.33% in August. Home loans peaked at 7.6% in October. Inflation fell from about 5% to 3.2% by the end of the year.

</details>

<details>
<summary><b>2024</b> · The first cuts</summary>
<br>

The Fed held at 5.33% until August, then started cutting and ended the year around 4.5%. Inflation slipped under 3% for most of the year. In September, short-term borrowing stopped costing more than long-term.

</details>

<details>
<summary><b>2025</b> · Slow and steady</summary>
<br>

The Fed kept cutting, ending the year around 3.7%. Inflation stayed under 3% all year. Some October data was never published because of a government shutdown, so I left those months blank instead of guessing.

</details>

<details>
<summary><b>2026</b> · Not done yet</summary>
<br>

Inflation crept back up to 3.3% by October, and the Fed's rate edged up to 3.88%. Home loans climbed back to about 7.3%.

</details>

📄 Want the full story? [Read the write-up](https://docs.google.com/document/d/1qpp4V3i2bFuDk2z8uzHJxTtlD5sTh4wlhj-bVpp9EDw/view).

## Files

- `data/FRED_Inflation_Rates_PowerBI.xlsx` has the monthly data, the formulas and notes on each FRED series.
- `dashboard/` has a screenshot and a PDF export of the Power BI report.

## How it's set up

I downloaded the data from FRED, which comes from the Federal Reserve Bank of St. Louis. I cleaned it up in Excel and built the dashboard in the Power BI web app.

<p align="center"><img src="dashboard/banner.svg" alt="Inflation Cooled, Rates Stayed High banner" width="100%"></p>

<p align="center"><img src="dashboard/poster.gif" alt="Fed funds rate and core inflation, 2022 to 2026" width="100%"></p>


# Inflation and Interest Rates Dashboard

![FRED](https://img.shields.io/badge/FRED-Data-162398?style=for-the-badge&labelColor=0B124C) ![Excel](https://img.shields.io/badge/Excel-Cleanup-C65054?style=for-the-badge&labelColor=0B124C) ![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-162398?style=for-the-badge&labelColor=0B124C)

**Project 1 of 2** · Excel to Power BI · Next: [Unpaid Invoice Tracker →](https://github.com/endless1nspiration/late-customer-payments)

I wanted to see what happened to prices after the Federal Reserve started raising interest rates in 2022.

### 🎬 Watch the demo

It walks through the dashboard one year at a time, from 2022 to 2026.

https://github.com/user-attachments/assets/b53792fc-b8f6-482b-8d4c-c318eeca835e



## What I did

I pulled 10 sets of free public data from FRED, the Federal Reserve's data website. It covers things like prices, the Fed's interest rate, mortgage rates and unemployment. Some of it came in every day or every week, so I turned it all into monthly numbers in Excel. Then I worked out how much prices went up compared to the year before. For inflation I used the number the Fed watches most, which leaves out food and gas since those jump around a lot. Finally I brought it into Power BI and built a one-page dashboard with a button for each year.

All of this covers 59 months, from December 2021 to October 2026.

![Dashboard](dashboard/dashboard.png)

## What the charts show

### Interest rate vs. inflation

![Interest rate vs. inflation](dashboard/main-chart.png)

The blue line is the Fed's interest rate and the red line is inflation. The dotted line is the Fed's 2% goal. In 2022 prices were going up much faster than the Fed's rate. Once the blue line passed the red line in 2023, inflation started coming down. It still hasn't made it all the way back to 2%.

### Is the rate ahead of prices?

![Real interest rate](dashboard/real-rate.png)

This takes the Fed's rate and subtracts inflation. Red bars mean prices were going up faster than the rate, so money sitting in savings was losing value. Since May 2023 the bars have mostly been blue, which means the rate has finally been ahead.

### A warning sign

![Short-term vs. long-term borrowing](dashboard/yield-curve.png)

This compares borrowing money for 10 years against borrowing it for 2 years. When it drops below zero, short-term loans cost more than long-term ones, and that usually comes before the economy slows down. It stayed below zero for 26 months before coming back up in late 2024.

### Home loans

![Mortgage rate vs. 10-year rate](dashboard/mortgage.png)

The black line is the 30-year mortgage rate and the blue line is the 10-year rate. Mortgage rates follow the 10-year rate and usually sit about 2 to 3 points higher. Both are climbing again in 2026, which is why home loans are back around 7.3%.

## What I found

- Prices went up fast. Inflation hit its highest point, 5.6%, in September 2022.
- The Fed fought back by raising its rate from almost 0% to 5.33% by August 2023.
- By May 2023 the Fed's rate was higher than inflation.
- For 26 months, from July 2022 to August 2024, borrowing money for 2 years cost more than borrowing it for 10 years. That usually happens before the economy slows down.
- Home loans got more expensive. The 30-year mortgage rate peaked at 7.6% in October 2023 and is still around 7.3%.
- Inflation is now 3.3%, which is still above the Fed's 2% goal.

## Year by year

Click a year to see what happened.

<details>
<summary><b>2022</b> · Prices took off</summary>
<br>

The Fed started raising its rate in March and went from almost 0% to 4.1% by December. Prices still kept climbing, and inflation hit 5.6% in September.

</details>

<details>
<summary><b>2023</b> · The Fed caught up</summary>
<br>

By May the Fed's rate was higher than inflation, and it topped out at 5.33% in August. Home loans peaked at 7.6% in October. Inflation dropped from about 5% to 3.2% by the end of the year.

</details>

<details>
<summary><b>2024</b> · The first cuts</summary>
<br>

The Fed held its rate at 5.33% until August, then started lowering it and ended the year around 4.5%. Inflation stayed under 3% for most of the year.

</details>

<details>
<summary><b>2025</b> · Slow and steady</summary>
<br>

The Fed kept lowering its rate and ended the year around 3.7%. Inflation stayed under 3% all year. Some October data was never released because of a government shutdown, so I left those months blank instead of guessing.

</details>

<details>
<summary><b>2026</b> · Not done yet</summary>
<br>

Inflation crept back up to 3.3% by October, and the Fed's rate went up a little to 3.88%. Home loans climbed back to about 7.3%.

</details>

📄 Want the full story? [Read the write-up](https://docs.google.com/document/d/1qpp4V3i2bFuDk2z8uzHJxTtlD5sTh4wlhj-bVpp9EDw/view).

## Files

- `data/FRED_Inflation_Rates_PowerBI.xlsx` has the monthly numbers, the formulas and notes on where each one came from.
- `dashboard/` has a screenshot and a PDF of the Power BI dashboard.

## How it's set up

I downloaded the data from FRED, which is run by the Federal Reserve Bank of St. Louis. I cleaned it up in Excel and built the dashboard in the Power BI web app.

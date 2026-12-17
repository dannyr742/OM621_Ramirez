# OM 621 | Transportation Cost Estimation and Forecasting

## Executive Summary

Carrier invoices can arrive weeks after freight moves, leaving managers with an incomplete view of transportation costs at month-end. For OM 621, I approached that problem in three steps. I proposed a 90-day freight reporting pilot for San Diego Seal, used Python to analyze 208,799 course records for shipments dated 2022–2024, and built a Power BI report to explore invoice delays and future transportation costs by mode.

The analysis found a **60-day median invoice delay** for less-than-container-load shipments, **31 days** for full-container-load shipments, and **one day** for both parcel modes. Recorded annual spending rose from **$716.15 million in 2022** to **$1.06 billion in 2024**, with a December decline in each year. Those findings support testing different invoice reporting windows by mode and considering seasonality when forecasting.

[Three-minute story and storyboard](#assignment-1) · [Python notebook demo](#assignment-2) · [Power BI demo](#assignment-3)

## Assignment 1

### Three-minute story

Imagine it is month-end at San Diego Seal. The freight report shows that stocked parts and custom gasket orders are tracking within budget. Several shipments have already moved, and their carrier invoices will arrive weeks later. If we approve another expedited shipment or set the freight allowance for a rush order today, we will make that decision with only a partial view of costs already incurred.

I propose estimating freight costs when shipment details become available. We would link each shipment to its purchase or sales order, reporting group, service date, and cost drivers. Each estimate would start with a carrier quote or contracted rate. Where pricing information is incomplete, we would use comparable completed shipments and record the estimate's source and uncertainty.

At month-end, the director would see posted invoices and estimated outstanding charges by service month. When an invoice arrives, it would replace the corresponding estimate. If it covers part of the shipment, we would keep an estimate for the remaining charges. Finance would help agree on how to allocate shared freight. Comparing company-paid freight with what we billed customers would also show where freight recovery needs review.

I would give budget owners a separate three-month view of expected freight costs using open orders, planned shipping volumes, expected modes, and rates. They could compare the outlook with budget and see how a change in expedited shipping or volume might affect the next quarter.

I am asking the supply chain director to sponsor a 90-day pilot, name a logistics owner, and give logistics and finance access to the relevant records. In the first month, we would link shipments to invoices and document the current reporting process. In the second, we would test the estimates and forecasts against completed shipment history. In the third, we would run the pilot alongside the current month-end process and reconcile estimates as invoices arrive. We would use the results to decide whether the process is accurate and timely enough to expand.

### Storyboard

| Card | Visual | Decision or question |
| --- | --- | --- |
| 1. Open with the decision | Short pilot approval request | Will the director sponsor the pilot? |
| 2. Explain the visibility gap | Shipment-to-invoice timeline and delay distribution | Which carrier or mode has the largest delays? |
| 3. Size the budget exposure | Monthly columns for invoiced and estimated outstanding freight with a budget line | How do outstanding charges change the budget position? |
| 4. Make ownership visible | Budget variance bars by reporting group with order detail | Which owner should review the charges? |
| 5. Show the outlook and test it | Three-month forecast and a historical error scorecard | What is the outlook, and how well did the method work on past data? |
| 6. Close with action | Three-stage pilot plan with owners and evaluation criteria | Who will provide sponsorship, data access, and finance support? |

[Open the original Assignment 1 submission](story/621_assignment1.pdf)

## Assignment 2

I used pandas and plotnine to calculate invoice delay, compare it across modes, sites, and regions, and summarize invoiced costs by shipping month. US77 had the most recorded transactions at **113,989**. Grouping costs into 36 monthly totals made the December declines easier to see than in the individual-invoice plot.

### Python notebook demo

1. Open the notebook and scroll to **Question 4 — Delay by Mode**. The boxplot shows the difference between container and parcel invoice delays.
2. Continue to **Question 5 — Invoice Time Series**. Compare the invoice-level scatterplot, monthly totals, and monthly cost panels by mode.

![Invoice delay distributions by transportation mode](plots/q4_delay_mode.png)

[Open the notebook](notebooks/assignment_2.ipynb) · [View monthly costs](plots/q5_monthly_total.png) · [Browse all plots](plots/)

## Assignment 3

I built an interactive Power BI report combining the transportation invoice records with site and division data. The report groups recorded costs by shipping month and includes a **12-month forecast** based on historical costs. Assignment 1's **three-month forecast against budget** was part of the proposed pilot.

### Power BI demo

| Page | What to review |
| --- | --- |
| Overview | Compare recorded costs by mode and region, along with average invoice delay by site. |
| Delay Analysis | Compare average delay and the distribution of delays across modes. Explore the city, year, and division filters. |
| Forecasting by Mode | Select one mode to see its monthly historical costs and 12-month forecast. |
| Data, Terms, and Definitions | Review the source files, date coverage, and calculation definitions. |

![Power BI Delay Analysis page](powerbi/delay-analysis.png)

![Power BI Forecasting by Mode page](powerbi/forecasting-by-mode.png)

[View and download the Power BI report](powerbi/assignment3.pbix)

## Data and Scope

The invoice records and lookup tables are from the CSUSM course dataset. San Diego Seal is the business setting for the proposed pilot. The pilot would require company shipment and invoice identifiers, agreed allocation rules, and validation against finalized carrier bills.

[Return to my professional portfolio](https://dannyr742.github.io/)
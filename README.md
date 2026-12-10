# Netflix Customer Churn Analysis | Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black) ![DAX](https://img.shields.io/badge/DAX-Measures-CA2127) ![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Transformation-217346)

## Project Overview

This independent data analytics portfolio project explores customer churn using a Netflix-themed dataset containing **5,000 distinct customers**. The goal is to understand customer retention patterns, compare churn rates across customer segments, and quantify the monthly subscription fees associated with churned customers.

The interactive Power BI report contains **3 dashboard pages, 9 KPI cards, 15 charts and map visuals, and 12 slicers**. It uses Power Query for data transformation and DAX for business calculations and rule-based customer segmentation.

![Executive Dashboard](Executive-Dashboard.png)

## Business Objectives

- Measure overall churn, active customers, and monthly subscription fees.
- Identify customer segments with comparatively high observed churn rates.
- Explore the relationship between viewing engagement, login inactivity, and churn.
- Analyze churn patterns by subscription plan, payment method, region, device, age, gender, favorite genre, and number of profiles.
- Identify churned customers who meet a defined high-risk rule and quantify their associated monthly fees.
- Present actionable retention hypotheses through an interactive business dashboard.

## Tools and Skills

| Tool | Application |
| --- | --- |
| Microsoft Power BI Desktop | Interactive dashboards, KPI cards, charts, map and slicers |
| Power Query (M) | CSV import, header promotion, data types, conditional columns and data preparation |
| DAX | Measures, calculated columns, filter context, distinct counts, ratios and segmentation |
| CSV | Source dataset |

## Dataset

- File: `netflix_customer_churn.csv`
- Customer count: 5,000 distinct customer IDs, as reported in the dashboard.
- Source schema: 14 original fields; 20 model columns after adding 6 derived columns in the reviewed model.
- Churn flag: `1` = churned; `0` = active.

| Category | Source fields |
| --- | --- |
| Customer profile | `customer_id`, `age`, `gender`, `region` |
| Subscription and payment | `subscription_type`, `monthly_fee`, `payment_method`, `number_of_profiles` |
| Viewing behavior | `watch_hours`, `avg_watch_time_per_day`, `last_login_days`, `favorite_genre`, `device` |
| Customer status | `churned` |

**Data provenance:** The original dataset publisher and redistribution license have not been confirmed. The results should be interpreted as findings from the project dataset, not as official Netflix statistics.

## Data Preparation and Modeling

1. Imported the CSV file into Power BI using Power Query.
2. Promoted headers and assigned appropriate data types.
3. Created conditional columns for Customer Status, Age Group, Login Recency and Watch Engagement.
4. Added a DAX sorting column for chronological login inactivity buckets.
5. Created a rule-based Customer Risk calculated column and measures for customer counts, churn rates and monthly fees.
6. Built interactive report pages with slicers and full-dataset insight summaries.

### Customer Segmentation

| Segmentation | Groups or rules |
| --- | --- |
| Customer Status | Active, Churned |
| Age Group | 18–24, 25–34, 35–44, 45–54, 55–64, 65+ (report labels) |
| Login Recency | 0–7, 8–14, 15–21, 22–30, 31–45, 46+ days |
| Watch Engagement | Low: < 5 watch hours; Medium: 5 to < 20; High: ≥ 20 |
| Customer Risk | High Risk: more than 30 days since last login AND fewer than 5 watch hours; Others: remaining customers |

## Key Performance Indicators

All values below represent the full dataset with slicers cleared.

| KPI | Result |
| --- | ---: |
| Total Customers | 5,000 |
| Active Customers | 2,485 |
| Churned Customers | 2,515 |
| Overall Churn Rate | 50.30% |
| Active Monthly Revenue | $35.41K |
| Churned Monthly Fee | $33.01K |
| High-Risk Churned Customers | 873 |
| High-Risk Share of Churned | 34.71% |
| High-Risk Churned Monthly Fee | $11.87K |

The monthly fee KPIs sum the subscription fees of the relevant customer groups, as displayed in the report. They are not verified realized revenue losses or future revenue forecasts.

## Dashboard Pages and Key Findings

### 1. Executive Dashboard

Provides a high-level view of customer churn, active subscriptions, monthly fees, subscription plan performance, engagement and login inactivity. Includes a geographic churn map and slicers for subscription type, region, device and gender.

- **Subscription plan:** Basic has the highest observed churn rate (61.83%), compared with Standard (45.44%) and Premium (43.71%). The Basic–Premium gap is 18.12 percentage points.
- **Customer engagement:** Low-engagement customers have a churn rate of 83.99%, compared with 42.13% for medium engagement and 4.74% for high engagement.
- **Login inactivity:** Churn is 13.38% among customers in the 0–7 day bucket, compared with 74.66% for 31–45 days and 75.53% for 46+ days.

### 2. Customer Churn Analysis

![Customer Churn Analysis](Customer-Churn-Analysis.png)

Explores churn by payment method, device, region, age group, gender, favorite genre and number of profiles. Includes slicers for subscription type, region, gender and age group.

- **Payment method:** Crypto users have the highest observed churn rate (59.70%), followed by Gift Card users (57.79%).
- **Region:** Europe has the highest observed regional churn rate (51.67%), while Africa has the lowest (48.32%).
- **Age group:** Customers aged 45–54 have the highest observed age-group churn rate (53.97%).
- **Number of profiles:** Customers with 1–3 profiles show churn rates of 57.44%–58.64%, compared with 37.54%–40.62% for customers with 4–5 profiles.
- **Gender:** Churn rates range from 49.79% to 51.08%, a relatively small difference of 1.29 percentage points.

### 3. High-Risk Churned Customer Analysis

![High-Risk Churned Customer Analysis](High-Risk-Churn-Analysis.png)

Examines customers who have already churned and also meet the defined high-risk criteria. The page breaks down this segment by payment method, subscription plan, region and age group.

- **873 customers** meet the rule, representing **34.71% of the 2,515 churned customers**.
- Their combined monthly subscription fees amount to **$11.87K**.
- **Subscription plan:** Basic accounts for 296 high-risk churned customers, Standard for 292 and Premium for 285.
- **Payment method:** Crypto has the highest count (183), followed by Gift Card (181).
- **Region:** South America has the largest count (165), while Oceania has the smallest (129).
- **Age group:** Customers aged 45–54 form the largest group (175).

These are segment counts, not segment-specific risk rates. A larger count alone does not establish a greater likelihood of churn.

## Selected DAX Calculations

The following formulas show the core calculation logic used in the report.

### Total Customers and Churn Rate

```dax
Total Customers =
DISTINCTCOUNT(netflix_customer_churn[customer_id])

Churned Customers =
CALCULATE(
    [Total Customers],
    netflix_customer_churn[churned] = 1
)

Churn Rate =
DIVIDE([Churned Customers], [Total Customers], 0)
```

### Rule-Based Customer Risk (Calculated Column)

```dax
Customer Risk =
IF(
    netflix_customer_churn[last_login_days] > 30 &&
    netflix_customer_churn[watch_hours] < 5,
    "High Risk",
    "Others"
)
```

### High-Risk Churned Customers and Their Share

```dax
High Risk Churned Customers =
CALCULATE(
    [Total Customers],
    netflix_customer_churn[Customer Risk] = "High Risk",
    netflix_customer_churn[churned] = 1
)

High-Risk Share of Churned =
DIVIDE([High Risk Churned Customers], [Churned Customers], 0)
```

### Monthly Fee Analysis

```dax
Churned Monthly Fee =
CALCULATE(
    SUM(netflix_customer_churn[monthly_fee]),
    netflix_customer_churn[churned] = 1
)

High-Risk Churned Monthly Fee =
CALCULATE(
    [Churned Monthly Fee],
    netflix_customer_churn[Customer Risk] = "High Risk"
)
```

## Interactivity and Validation

- Customer segments can be explored using report slicers.
- As a filter test, selecting the Basic plan on page 3 changed the high-risk churned count from 873 to 296, the share from 34.71% to 28.82%, and the monthly fee from $11.87K to $2.66K.
- Displayed customer totals and segment counts were reconciled against the corresponding KPI cards.
- Key Insights are intentionally static and labeled **Overall Dataset**. Charts and KPI cards respond to slicers, while these summaries continue to describe the full dataset.

## Business Recommendations

Based on observed patterns, the following actions could be investigated and tested:

- Prioritize low-engagement and inactive **active** customers for retention outreach, after validating that these signals precede churn.
- Investigate the Basic plan's higher observed churn rate through customer feedback and subscription value analysis.
- Review payment-related friction for Crypto and Gift Card users before proposing changes to payment options.
- Test personalized recommendations, re-engagement campaigns and multi-profile adoption initiatives using controlled experiments.

## Limitations and Future Improvements

- This is descriptive, historical analysis, not a trained churn prediction model or proof of causation.
- The high-risk rule is a heuristic and has not been validated as a forward-looking predictor. Page 3 specifically analyzes customers who already churned.
- The data does not establish why an individual customer churned. Observed group differences require further investigation.
- Monthly fee totals assume the fee records are at the appropriate customer grain; the raw dataset has not been independently audited.
- Full-dataset Key Insights remain static when slicers change. Dynamic DAX narratives are a possible future enhancement.

## Repository Structure

```text
Netflix-Customer-Churn-Analysis-PowerBI/
├── README.md
├── Shahid Khan Netflix Churn Analysis Project.pbix
├── netflix_customer_churn.csv (if redistribution is permitted)
├── Executive-Dashboard.png
├── Customer-Churn-Analysis.png
└── High-Risk-Churn-Analysis.png
```

The source CSV is included only if redistribution is permitted. A Power BI template (`.pbit`) is optional. Verify permission for the dataset (including data embedded in the PBIX) and dashboard assets before public distribution.

## How to Use the Report

1. Download `Shahid Khan Netflix Churn Analysis Project.pbix` from the repository.
2. Open it using Microsoft Power BI Desktop.
3. Explore the three report pages and use the slicers to filter the visuals.
4. To refresh the data, obtain an authorized copy of `netflix_customer_churn.csv` and update the local CSV source path via **Home → Transform data → Data source settings → Change Source** (or edit the Source step in Power Query). Apply changes and refresh the report.
5. Reset slicers to **All** to return to the full-dataset view.

The screenshots can be viewed directly on GitHub without installing Power BI.

## Author

**Shahid Khan** — Data Analytics Portfolio

- [GitHub](https://github.com/shahidkhan-da)
- [LinkedIn](https://www.linkedin.com/in/shahid-khan-data-analyst/)

---

*Independent educational portfolio project. Not affiliated with or endorsed by Netflix. Netflix branding belongs to its respective rights holders.*

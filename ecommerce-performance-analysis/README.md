# Retail E-commerce Performance Analysis

An SQL analysis of 18,000 retail sessions and 108,584
events, examining conversion rates, channel performance,
category revenue and daily session traffic.

## Tools
- PostgreSQL
- Supabase

## Dataset
- Source: [Kaggle - eCommerce behavior data from multi-category store](https://www.kaggle.com/datasets/mkechinov/ecommerce-behavior-data-from-multi-category-store)
- Original data source: REES46 Marketing Platform
- Dataset used: A 100,000-row subset of the original event data.
- Records: 108,584 events
- Sessions: 18,000
- Period: January 1 – May 1, 2026

## Business Questions
1. What percentage of sessions result in a purchase?
2. Which channel has the highest conversion rate?
3. Which product categories generate the most revenue?
4. How does daily session traffic vary?

## Key Findings

| Metric | Result |
|---|---|
| Overall conversion rate | 23.35% |
| App conversion rate | 26.74% |
| Mobile conversion rate | 22.37% |
| Web conversion rate | 20.98% |
| Highest revenue category | Sports |
| Lowest revenue category | Beauty |
| Busiest day | January 30, 2026 |

### Channel Performance
App recorded the highest conversion rate, exceeding
web by 5.76 percentage points.

### Category Performance
Sports generated the most revenue at 141,378.93,
while Beauty generated the least at 119,683.21.

Purchase counts were relatively similar across
categories. Differences in revenue were largely
associated with average purchase prices.

### Daily Traffic
Daily sessions averaged approximately 149, with
January 30 recording the highest count of 183.

## SQL Skills Demonstrated
- Data profiling
- Conditional aggregation
- COUNT(DISTINCT)
- GROUP BY and HAVING
- Subqueries
- Data validation

## Methodology
- Sessions were counted using distinct session IDs.
- Conversion rates were calculated at session level.
- Revenue was calculated using purchase events only.
- Daily traffic was grouped by session start date in UTC.

## Data Validation
- Verified channel totals against overall session
  and purchase counts.
- Cross-checked total category revenue.
- Manually verified the overall conversion rate.
- Checked for missing values and duplicate
  session-event pairs.

## Limitations
- Revenue excludes unverified discounts and quantities.
- The dataset does not contain cost or profit data.
- Currency could not be verified.
- Channel performance differences do not establish
  causation.

## Project Files
- ecommerce_analysis.sql: SQL queries, business
  questions and findings.

## Future Analysis
- Investigate conversion differences across channels.
- Analyse conversion by category, device and region.
- Examine session drop-off across funnel stages.

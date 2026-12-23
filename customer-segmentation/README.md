# Customer Segmentation by Spend and Activity

## Overview

A SQL-based customer segmentation project using
retail user-behaviour data.

The analysis builds individual customer profiles
and segments customers by total purchase spend
and session frequency.

## Tools
- PostgreSQL
- Supabase

## Dataset
- Events: 108,584
- Source: [Kaggle - eCommerce behavior data from multi-category store](https://www.kaggle.com/datasets/mkechinov/ecommerce-behavior-data-from-multi-category-store)
- Original data source: REES46 Marketing Platform
- Dataset used: A 100,000-row subset of the original event data.
- Sessions: 18,000
- Customers: 6,806
- Period: January 1 – May 1, 2026

## Business Questions

1. How are customers distributed across spend levels?
2. How frequently do customers return?
3. Do frequent customers spend more?
4. Do frequent customers convert better per session?
5. Who are the highest spenders in each segment?

## Key Findings

- 52.42% of customers made no purchases.
- 47.58% made at least one purchase.
- Frequent customers represented 46.96% of
  high spenders but only 24.27% of all customers.
- Session conversion rates remained similar across
  frequency segments, at approximately 23%.
- Average spend per converted session was also
  similar across frequency segments.

Frequent customers generated more opportunities
to purchase through repeat visits, rather than
demonstrating substantially higher conversion
rates per session.

## Spend Segmentation

| Segment | Spend | Customers | Share |
|---|---|---:|---:|
| No purchase | 0 | 3,568 | 52.42% |
| Low | Under 200 | 1,058 | 15.55% |
| Medium | 200–399.99 | 1,096 | 16.10% |
| High | 400+ | 1,084 | 15.93% |

## Frequency Segmentation

| Segment | Sessions | Customers | Conversion |
|---|---|---:|---:|
| One-time | 1 | 1,609 | 23.93% |
| Occasional | 2–3 | 3,545 | 23.27% |
| Frequent | 4+ | 1,652 | 23.32% |

## Methodology

- Aggregated event-level data into customer profiles.
- Calculated total spend using purchase events only.
- Counted distinct sessions per customer.
- Defined spend thresholds using buyer-spend
  percentiles.
- Compared conversion rates and spend across
  frequency segments.
- Ranked customers within spend segments.

## SQL Skills Demonstrated

- Common table expressions (CTEs)
- Conditional aggregation
- Customer-level aggregation
- Window functions
- Customer segmentation
- Data validation

## Validation

- Reconciled customer and session totals against
  the original dataset.
- Verified total purchase spend of 1,044,466.59.
- Confirmed segment counts matched the total
  customer population.
- Cross-checked spend and frequency segment totals.

## Limitations

- Currency is unverified.
- Listed prices may not reflect actual amounts paid.
- Segments represent the observation period,
  not lifetime customer behaviour.
- Segmentation thresholds are analytical choices.
- Observed relationships do not establish causation.

## Project Files

[Customer Segmentation SQL](customer_segmentation.sql)

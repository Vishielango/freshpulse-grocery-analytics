# FreshPulse: Grocery Customer Growth & Retention Analysis

Analysis of 206,209 grocery customers and 3.2M orders to find where
repeat purchases are lost, and three campaign designs to win them back.

**Live dashboard:** https://datastudio.google.com/u/0/reporting/6726e8d1-85d3-4874-8412-d7f8ca1e9fc5/page/IumFG/edit

## Business question
Which customers are slowing down, and what should a fresh-grocery
marketing team do about each group?

## Data
Public Instacart Market Basket dataset (Kaggle). US customers.
It has no prices and no calendar dates, so "days since prior order"
is used as the recency measure.

## Method
1. Cleaned and joined orders, products, aisles and departments in
   Python (pandas), loading only the needed columns to fit memory.
2. Segmented customers into 5 groups using order count and gaps
   between orders.
3. Ran a market-basket (lift) analysis on a 200,000-order sample.
4. Designed three campaigns, each with a control group.

## Key findings
- Basket size is almost the same in every segment (9.6 to 10.2 items),
  but reorder rate ranges from 24.5% (Light buyers) to 68% (Champions).
- Light buyers return slowly: median first-to-second order gap is
  19.0 days, against 10.3 for regular customers.
- Produce is 29.2% of items and dairy and eggs 16.7%.
- Strong product pairs include Blueberries + Raspberries (lift 6.14).

## Campaign designs (hypothetical)
| Campaign | Target | Test groups |
|---|---|---|
| Come Back Fresh | Slowing down (21,362) | control, generic, personalised |
| Build the Habit | Light buyers (59,741) | control, day-5 reminder, day-8 reminder |
| Basket Booster | Loyal and Champions | control, bundle suggestion, suggestion + offer |

## Limitations
- "Slowing down" is a behavioural label, not confirmed churn.
- The campaigns were not run. Any lift numbers are illustrative
  assumptions, not results.
- Segment definitions partly use order gaps, so the Light-buyer
  finding is a hypothesis to test, not proof.
- Basket Booster must be compared within each segment.

## Tools
Python, pandas, Kaggle, Google Sheets, Looker Studio

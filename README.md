# saas-churn-dashboard
# SaaS Customer Churn Dashboard (Power BI)

## Goal
Find out which customers churn, why they leave, and how support and product usage look for a SaaS company (RavenStack).

## Data
Five CSV files, 2023-2024. Source: https://www.kaggle.com/datasets/rivalytics/saas-subscription-and-churn-analytics-dataset/data .

| Table | Rows | Content |
|---|---|---|
| accounts | 500 | Customer companies |
| subscriptions | 5,000 | Plans and revenue |
| churn_events | 600 | Churn dates and reasons |
| support_tickets | 2,000 | Support requests |
| feature_usage | 25,000 | Product feature usage |

## Tools
Power BI Desktop, Power Query (data types), data modeling with a calendar table, DAX.

## Dashboard
### Overview
![Overview](exports/overview.png)

### Churn Analysis
![Churn Analysis](exports/churn.png)

### Support & Usage
![Support and Usage](exports/support.png)

## Key findings
- **Churn rate is 22%** (110 of 500 accounts).
- **DevTools** has the highest churn by industry (31%). Cybersecurity has the lowest (16%).
- Accounts from **events** churn about twice as much as accounts from **partners** (30% vs 15%).
- **Germany** has the highest churn by country (32%), but it has only 25 accounts.
- The most common churn reasons are **features** (114), **budget** (104) and **support** (104).
- **Enterprise** subscriptions bring about 74% of active MRR.
- Average resolution time is similar for all ticket priorities (about 35-37 hours), so urgent tickets are not solved much faster.

## Data notes and limitations
- The data appears to be synthetic.
- Churn rate uses `accounts[churn_flag]`. The `churn_events` table has events for 352 accounts, so the two sources do not match.
- Many usage records are dated before their subscription started, so usage is not analyzed over time.
- 825 of 2,000 tickets have no satisfaction score. They are left blank, not counted as zero.
- Accounts have about 9 active subscriptions on average, which is unusual for a real business, so treat MRR totals with caution.

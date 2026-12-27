# Automated AI SQL Executive Report

Generated automatically by `src/ai_analyst.py` against `data/company_analytics.db` (3,000 European B2B SaaS accounts).

## Question: "What is the lost ARR and churn rate by country?"
**Generated Title:** Lost Annual Recurring Revenue (EUR) & Churn by European Market
```sql
SELECT
    country AS segment,
    COUNT(*) AS accounts,
    ROUND(SUM(CASE WHEN churned = 0 THEN monthly_fee_eur ELSE 0 END), 2) AS active_mrr_eur,
    ROUND(100.0 * SUM(churned) / COUNT(*), 2) AS churn_rate_pct,
    ROUND(SUM(CASE WHEN churned = 1 THEN monthly_fee_eur * 12 ELSE 0 END), 2) AS lost_arr_eur
FROM accounts
GROUP BY country
ORDER BY lost_arr_eur DESC;
```
| segment | accounts | active_mrr_eur | churn_rate_pct | lost_arr_eur |
|---|---|---|---|---|
| United Kingdom | 832 | 117830.5 | 21.15 | 216200.4 |
| Ireland | 685 | 93656.65 | 21.75 | 193423.2 |
| Germany | 579 | 76170.1 | 23.32 | 187951.8 |
| Netherlands | 585 | 78939.1 | 20.68 | 176173.8 |
| Luxembourg | 319 | 44488.35 | 23.2 | 96392.4 |

![Lost Annual Recurring Revenue (EUR) & Churn by European Market](01_market_lost_arr.svg)

## Question: "Which contract types and plan tiers have the highest churn?"
**Generated Title:** Churn Rate (%) & Lost ARR by Plan and Contract Type
```sql
SELECT
    plan_tier || ' (' || contract_type || ')' AS segment,
    COUNT(*) AS accounts,
    ROUND(100.0 * SUM(churned) / COUNT(*), 2) AS churn_rate_pct,
    ROUND(SUM(CASE WHEN churned = 1 THEN monthly_fee_eur * 12 ELSE 0 END), 2) AS lost_arr_eur
FROM accounts
GROUP BY plan_tier, contract_type
ORDER BY churn_rate_pct DESC;
```
| segment | accounts | churn_rate_pct | lost_arr_eur |
|---|---|---|---|
| Starter (Monthly) | 1043 | 39.6 | 354084.0 |
| Growth (Monthly) | 610 | 24.92 | 307296.0 |
| Enterprise (Monthly) | 97 | 18.56 | 111984.0 |
| Starter (Annual) | 371 | 10.51 | 29284.2 |
| Growth (Annual) | 520 | 5.58 | 46420.2 |
| Enterprise (Annual) | 359 | 1.11 | 21073.2 |

![Churn Rate (%) & Lost ARR by Plan and Contract Type](02_contract_churn.svg)

## Question: "How do support tickets affect customer churn?"
**Generated Title:** Customer Churn Rate by Support Ticket Volume
```sql
SELECT
    CASE
        WHEN support_tickets_90d = 0 THEN '0 Tickets'
        WHEN support_tickets_90d <= 2 THEN '1-2 Tickets'
        WHEN support_tickets_90d <= 4 THEN '3-4 Tickets'
        ELSE '5+ Tickets'
    END AS segment,
    COUNT(*) AS accounts,
    ROUND(100.0 * SUM(churned) / COUNT(*), 2) AS churn_rate_pct,
    ROUND(AVG(nps_score), 2) AS avg_nps
FROM accounts
GROUP BY segment
ORDER BY churn_rate_pct DESC;
```
| segment | accounts | churn_rate_pct | avg_nps |
|---|---|---|---|
| 5+ Tickets | 59 | 44.07 | 3.83 |
| 3-4 Tickets | 579 | 32.64 | 4.79 |
| 1-2 Tickets | 1767 | 20.66 | 5.75 |
| 0 Tickets | 595 | 12.61 | 6.43 |

![Customer Churn Rate by Support Ticket Volume](03_support_tickets.svg)

## Question: "Show the top 10 highest value at-risk active accounts in Ireland"
**Generated Title:** Top 10 High-Value At-Risk Active Accounts (Ireland)
```sql
SELECT
    customer_id,
    country,
    plan_tier,
    contract_type,
    ROUND(monthly_fee_eur * 12, 2) AS annual_value_eur,
    support_tickets_90d,
    payment_failures_12m,
    login_change_30d_pct
FROM accounts
WHERE churned = 0 AND (support_tickets_90d >= 3 OR payment_failures_12m >= 1 OR login_change_30d_pct <= -25) AND country = 'Ireland'
ORDER BY annual_value_eur DESC, support_tickets_90d DESC
LIMIT 10;
```
| customer_id | country | plan_tier | contract_type | annual_value_eur | support_tickets_90d | payment_failures_12m | login_change_30d_pct |
|---|---|---|---|---|---|---|---|
| EU-02315 | Ireland | Enterprise | Monthly | 7428.0 | 3 | 0 | 3.0 |
| EU-00294 | Ireland | Enterprise | Monthly | 7428.0 | 2 | 0 | -32.1 |
| EU-01440 | Ireland | Enterprise | Monthly | 7428.0 | 1 | 1 | 19.0 |
| EU-01690 | Ireland | Enterprise | Monthly | 6588.0 | 3 | 0 | -12.7 |
| EU-02211 | Ireland | Enterprise | Annual | 6313.8 | 2 | 0 | -30.4 |
| EU-02212 | Ireland | Enterprise | Annual | 6313.8 | 2 | 1 | -15.8 |

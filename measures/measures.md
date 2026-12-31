# DAX Measures

## Calendar table

```DAX
Calendar =
ADDCOLUMNS (
    CALENDAR ( DATE ( 2023, 1, 1 ), DATE ( 2024, 12, 31 ) ),
    "Year", YEAR ( [Date] ),
    "Month No", MONTH ( [Date] ),
    "Year-Month", FORMAT ( [Date], "YYYY-MM" )
)
```

## Revenue

```DAX
Active MRR =
CALCULATE (
    SUM ( subscriptions[mrr_amount] ),
    ISBLANK ( subscriptions[end_date] )
)
```

```DAX
Active ARR =
    [Active MRR] * 12
```

```DAX
Avg MRR per Account =
    DIVIDE ( [Active MRR], [Total Accounts] )
```

```DAX
Churned MRR =
    SUM ( subscriptions[mrr_amount] ) - [Active MRR]
```

## Accounts and churn

```DAX
Total Accounts =
    COUNTROWS ( accounts )
```

```DAX
New Accounts =
CALCULATE (
    [Total Accounts],
    USERELATIONSHIP ( 'Calendar'[Date], accounts[signup_date] )
)
```

```DAX
Churned Accounts =
    COUNTROWS ( FILTER ( accounts, accounts[churn_flag] = TRUE () ) )
```

```DAX
Churn Rate =
    DIVIDE ( [Churned Accounts], [Total Accounts] )
```

```DAX
Churn Events =
    COUNTROWS ( churn_events )
```

```DAX
Refund Amount =
    SUM ( churn_events[refund_amount_usd] )
```

```DAX
Reactivations =
    COUNTROWS ( FILTER ( churn_events, churn_events[is_reactivation] = TRUE () ) )
```

## Subscriptions

```DAX
Total Subscriptions =
    COUNTROWS ( subscriptions )
```

```DAX
Active Subscriptions =
    CALCULATE ( [Total Subscriptions], ISBLANK ( subscriptions[end_date] ) )
```

```DAX
Upgrade Rate =
DIVIDE (
    COUNTROWS ( FILTER ( subscriptions, subscriptions[upgrade_flag] = TRUE () ) ),
    [Total Subscriptions]
)
```

```DAX
Downgrade Rate =
DIVIDE (
    COUNTROWS ( FILTER ( subscriptions, subscriptions[downgrade_flag] = TRUE () ) ),
    [Total Subscriptions]
)
```

```DAX
Trial Rate =
DIVIDE (
    COUNTROWS ( FILTER ( subscriptions, subscriptions[is_trial] = TRUE () ) ),
    [Total Subscriptions]
)
```

## Support

```DAX
Total Tickets =
    COUNTROWS ( support_tickets )
```

```DAX
Avg First Response (min) =
    AVERAGE ( support_tickets[first_response_time_minutes] )
```

```DAX
Avg Resolution (hours) =
    AVERAGE ( support_tickets[resolution_time_hours] )
```

```DAX
Avg Satisfaction =
    AVERAGE ( support_tickets[satisfaction_score] )
```

```DAX
Escalation Rate =
DIVIDE (
    COUNTROWS ( FILTER ( support_tickets, support_tickets[escalation_flag] = TRUE () ) ),
    [Total Tickets]
)
```

## Product usage

```DAX
Total Usage =
    SUM ( feature_usage[usage_count] )
```

```DAX
Usage Hours =
    DIVIDE ( SUM ( feature_usage[usage_duration_secs] ), 3600 )
```

```DAX
Error Rate =
    DIVIDE ( SUM ( feature_usage[error_count] ), [Total Usage] )
```

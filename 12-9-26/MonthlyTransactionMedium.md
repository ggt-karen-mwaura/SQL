# Monthly Transactions I

- **Difficulty:** Medium
- **Problem:** [LeetCode - Monthly Transactions I](https://leetcode.com/problems/monthly-transactions-i/)

## Intuition

For each **month and country**, we need four numbers: the total number of transactions and their total amount, and the number of approved transactions and their total amount.

1. **Build the month key.** `TO_CHAR(trans_date, 'YYYY-MM')` turns a date such as `2018-12-18` into `2018-12`, so every transaction in the same month shares one value.
2. **Group by month and country.** Each `(month, country)` pair becomes one output row. The `TO_CHAR` expression is repeated in `GROUP BY` because PostgreSQL groups on expressions, not on output aliases.
3. **Compute the totals.** `COUNT(*)` and `SUM(amount)` cover every transaction in the group.
4. **Compute the approved totals.** `FILTER (WHERE state = 'approved')` limits an aggregate to approved rows only. Writing it this way avoids a second query or a `CASE` expression.
5. **Handle groups with no approvals.** If a group has no approved transactions, `SUM ... FILTER` returns `NULL`, but the expected answer is `0`. `COALESCE(..., 0)` fixes that. `COUNT` already returns `0` on its own, so it needs no `COALESCE`.

## Solution

```sql
SELECT
    TO_CHAR(trans_date, 'YYYY-MM') AS month,
    country,
    COUNT(*) AS trans_count,
    COUNT(*) FILTER (WHERE state = 'approved') AS approved_count,
    SUM(amount) AS trans_total_amount,
    COALESCE(SUM(amount) FILTER (WHERE state = 'approved'), 0) AS approved_total_amount
FROM Transactions
GROUP BY TO_CHAR(trans_date, 'YYYY-MM'), country;
```

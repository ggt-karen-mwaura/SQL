# Customer Who Visited but Did Not Make Any Transactions

- **Difficulty:** Easy
- **Problem:** [LeetCode - Customer Who Visited but Did Not Make Any Transactions](https://leetcode.com/problems/customer-who-visited-but-did-not-make-any-transactions/)

## Intuition

For each customer, we need the number of visits where they made **no** transaction. Visits are in `Visits`, transactions are in `Transactions`, and the two are linked by `visit_id`.

1. **Keep every visit.** `LEFT JOIN Transactions` keeps every visit. When a visit has no transaction, the columns from `Transactions` are `NULL`.
2. **Keep only visits without a transaction.** `WHERE t.transaction_id IS NULL` keeps exactly those unmatched visits. This is the standard anti-join pattern.
3. **Count per customer.** `GROUP BY v.customer_id` with `COUNT(*)` counts how many transaction-free visits each customer had.

## Solution

```sql
SELECT v.customer_id, COUNT(*) AS count_no_trans
FROM Visits v
LEFT JOIN Transactions t ON v.visit_id = t.visit_id
WHERE t.transaction_id IS NULL
GROUP BY v.customer_id;
```

# Find Customer Referee

- **Difficulty:** Easy
- **Problem:** [LeetCode - Find Customer Referee](https://leetcode.com/problems/find-customer-referee/)

## Intuition

We need the names of customers who were **not** referred by the customer with `id = 2`. All the data is in the `Customer` table.

The obvious filter is `referee_id != 2`, but that alone misses customers who were not referred by anyone. Their `referee_id` is `NULL`, and in SQL any comparison with `NULL` (including `NULL != 2`) evaluates to `UNKNOWN`, not `TRUE`, so those rows are dropped by the `WHERE` clause.

1. **Keep customers referred by someone other than 2.** `referee_id != 2`.
2. **Keep customers with no referee at all.** `referee_id IS NULL`.

Combining both with `OR` returns every customer whose referee is not `2`, including those with no referee.

## Solution

```sql
SELECT name
FROM Customer
WHERE referee_id != 2
   OR referee_id IS NULL;
```

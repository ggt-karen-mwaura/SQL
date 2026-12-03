# Recyclable and Low Fat Products

- **Difficulty:** Easy
- **Problem:** [LeetCode - Recyclable and Low Fat Products](https://leetcode.com/problems/recyclable-and-low-fat-products/)

## Intuition

We need the IDs of products that are **both** low fat **and** recyclable. Everything we need is in one table, `Products`, so no joins are required.

1. **Check the low-fat flag.** `low_fats` is an enum of `'Y'` or `'N'`; we want `'Y'`.
2. **Check the recyclable flag.** `recyclable` is also `'Y'` or `'N'`; we want `'Y'`.

Because a product must satisfy both conditions at the same time, the two checks are combined with `AND` in the `WHERE` clause. The result can be returned in any order, so no `ORDER BY` is needed.

## Solution

```sql
SELECT product_id
FROM Products
WHERE low_fats = 'Y'
  AND recyclable = 'Y';
```

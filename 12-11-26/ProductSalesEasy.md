# Product Sales Analysis I

- **Difficulty:** Easy
- **Problem:** [LeetCode - Product Sales Analysis I](https://leetcode.com/problems/product-sales-analysis-i/)

## Intuition

For every sale, we need the `product_name`, `year` and `price`. The year and price are in `Sales`, but the product name is in `Product`, so the two tables are joined on `product_id`.

`product_id` in `Sales` is a foreign key to `Product`, so every sale has a matching product. That means an `INNER JOIN` keeps every sale and drops nothing, and no `LEFT JOIN` is needed.

## Solution

```sql
SELECT p.product_name, s.year, s.price
FROM Sales s
JOIN Product p ON s.product_id = p.product_id;
```

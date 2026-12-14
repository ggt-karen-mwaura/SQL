# Product Sales Analysis III

- **Difficulty:** Medium
- **Problem:** [LeetCode - Product Sales Analysis III](https://leetcode.com/problems/product-sales-analysis-iii/)

## Intuition

For each product, we need **every** sale from the first year that product was sold, returned as `product_id`, `first_year`, `quantity` and `price`.

1. **Find each product's first year.** The subquery groups `Sales` by `product_id` and takes `MIN(year)`, which gives one `(product_id, first_year)` pair per product.
2. **Keep all sales from that year.** `WHERE (product_id, year) IN (...)` compares both columns at once and keeps every row that matches a product's first year. A product can have several sales in its first year, and filtering this way keeps all of them. `SELECT product_id, MIN(year), quantity, price ... GROUP BY product_id` would not work, because there is no single `quantity` or `price` per group to return.
3. **Rename the output column.** The output column must be called `first_year`, so `year` is aliased to it.

## Solution

```sql
SELECT product_id, year AS first_year, quantity, price
FROM Sales
WHERE (product_id, year) IN (
    SELECT product_id, MIN(year)
    FROM Sales
    GROUP BY product_id
);
```

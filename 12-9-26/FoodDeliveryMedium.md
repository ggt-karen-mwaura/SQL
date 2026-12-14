# Immediate Food Delivery II

- **Difficulty:** Medium
- **Problem:** [LeetCode - Immediate Food Delivery II](https://leetcode.com/problems/immediate-food-delivery-ii/)

## Intuition

An order is **immediate** when `order_date = customer_pref_delivery_date`, and **scheduled** otherwise. We need the percentage of immediate orders, counting only each customer's **first** order, rounded to 2 decimal places.

1. **Find each customer's first order.** The subquery groups `Delivery` by `customer_id` and takes `MIN(order_date)`, which gives one `(customer_id, first_order_date)` pair per customer.
2. **Keep only first orders.** `WHERE (customer_id, order_date) IN (...)` compares both columns at once (a row-value comparison) and keeps only rows that match one of those pairs.
3. **Score each first order.** `(order_date = customer_pref_delivery_date)` is a boolean. Casting it with `::int` turns `true` into `1` and `false` into `0`.
4. **Turn the scores into a percentage.** The average of a column of 1s and 0s is the share of 1s, so `AVG(...)` gives the fraction of immediate first orders. Multiplying by `100` and applying `ROUND(..., 2)` gives the required format.

## Solution

```sql
SELECT
    ROUND(AVG((order_date = customer_pref_delivery_date)::int) * 100, 2) AS immediate_percentage
FROM Delivery
WHERE (customer_id, order_date) IN (
    SELECT customer_id, MIN(order_date)
    FROM Delivery
    GROUP BY customer_id
);
```

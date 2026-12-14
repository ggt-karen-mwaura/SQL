# Big Countries

- **Difficulty:** Easy
- **Problem:** [LeetCode - Big Countries](https://leetcode.com/problems/big-countries/)

## Intuition

We need the `name`, `population` and `area` of every **big** country. All the data is in the `World` table, so no joins are required.

A country counts as big if it meets **either** of two conditions:

1. **Large area.** `area >= 3000000` (at least three million km²).
2. **Large population.** `population >= 25000000` (at least twenty-five million people).

A country only needs to satisfy one of them, so the two checks are combined with `OR`. A country that meets both still appears once, because each row is evaluated once.

## Solution

```sql
SELECT name, population, area
FROM World
WHERE area >= 3000000
   OR population >= 25000000;
```

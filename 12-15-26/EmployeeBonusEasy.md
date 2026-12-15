# Employee Bonus

- **Difficulty:** Easy
- **Problem:** [LeetCode - Employee Bonus](https://leetcode.com/problems/employee-bonus/)

## Intuition

We need the name and bonus of every employee whose bonus is **less than 1000**, including employees who have **no bonus at all**.

1. **Keep every employee.** Not every employee has a row in `Bonus`. `LEFT JOIN Bonus b ON e.empId = b.empId` keeps all rows from `Employee` and fills `b.bonus` with `NULL` when there is no match. An `INNER JOIN` would drop those employees.
2. **Filter small bonuses.** `b.bonus < 1000` keeps employees whose bonus is under the limit.
3. **Handle missing bonuses explicitly.** A comparison with `NULL` is never true in SQL, so `NULL < 1000` does not match. `OR b.bonus IS NULL` adds the employees who have no bonus row back into the result.

## Solution

```sql
SELECT e.name, b.bonus
FROM Employee e
LEFT JOIN Bonus b
  ON e.empId = b.empId
WHERE b.bonus < 1000
   OR b.bonus IS NULL;
```

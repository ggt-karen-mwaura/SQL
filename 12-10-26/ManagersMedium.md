# Managers with at Least 5 Direct Reports

- **Difficulty:** Medium
- **Problem:** [LeetCode - Managers with at Least 5 Direct Reports](https://leetcode.com/problems/managers-with-at-least-5-direct-reports/)

## Intuition

We need the names of managers who have **five or more** direct reports. Managers and their reports are stored in the same `Employee` table: each row's `managerId` points to the `id` of that employee's manager.

1. **Self-join the table.** Use one copy, `e`, for the manager and a second copy, `r`, for the reports. The condition `r.managerId = e.id` pairs each manager with each of their direct reports, so a manager with five reports produces five rows.
2. **Group by manager.** `GROUP BY e.id, e.name` puts all of a manager's rows together. Grouping by `id` as well as `name` keeps two different managers who share a name apart.
3. **Keep managers with enough reports.** `HAVING COUNT(*) >= 5` filters the groups after counting. `WHERE` can't be used here because it runs before the counting happens.

Employees with no reports never match the join, so they're excluded automatically.

## Solution

```sql
SELECT e.name
FROM Employee e
JOIN Employee r ON r.managerId = e.id
GROUP BY e.id, e.name
HAVING COUNT(*) >= 5;
```

# Replace Employee ID With The Unique Identifier

- **Difficulty:** Easy
- **Problem:** [LeetCode - Replace Employee ID With The Unique Identifier](https://leetcode.com/problems/replace-employee-id-with-the-unique-identifier/)

## Intuition

We need every employee's `name` together with their `unique_id`. Names live in `Employees` and unique IDs live in `EmployeeUNI`, so the two tables are joined on `id`.

1. **Start from every employee.** `Employees` is the left table because every employee must appear in the output.
2. **Attach the unique ID where one exists.** Not every employee has a row in `EmployeeUNI`. An `INNER JOIN` would drop those employees, but a `LEFT JOIN` keeps them and fills `unique_id` with `NULL`, which is what the problem expects.

## Solution

```sql
SELECT u.unique_id, e.name
FROM Employees e
LEFT JOIN EmployeeUNI u ON e.id = u.id;
```

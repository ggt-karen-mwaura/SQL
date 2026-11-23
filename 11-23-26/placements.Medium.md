# Placements

- **Difficulty:** Medium
- **Problem:** [HackerRank - Placements](https://www.hackerrank.com/challenges/placements/problem)

## Intuition

We need the names of students whose best friend was offered a higher salary than they were. Each student's information is spread across three tables, so the query joins them together.

1. **Find each student's best friend.** Joining `Students` to `Friends` on `ID` gives every student alongside their `Friend_ID`.
2. **Look up the student's salary.** The first join to `Packages` (`p1`) matches on the student's `ID`.
3. **Look up the friend's salary.** `Packages` is joined a second time (`p2`), this time on `Friend_ID`. Using two aliases for the same table puts both salaries on one row so they can be compared.

`WHERE p2.Salary > p1.Salary` keeps only the students whose friend earns more. The problem asks for the names sorted by the friend's salary, so the query orders by `p2.Salary`, not by the student's own salary.

## Solution

```sql
SELECT s.Name
FROM Students s
JOIN Friends f   ON s.ID = f.ID
JOIN Packages p1 ON s.ID = p1.ID          -- student's salary
JOIN Packages p2 ON f.Friend_ID = p2.ID   -- best friend's salary
WHERE p2.Salary > p1.Salary
ORDER BY p2.Salary;
```

# SQL Project Planning

- **Difficulty:** Medium
- **Problem:** [HackerRank - SQL Project Planning](https://www.hackerrank.com/challenges/sql-projects/problem)

## Intuition

Each row in `Projects` is a one-day task, so `End_Date = Start_Date + 1`. Tasks whose dates follow on from each other belong to the same project. We need each project's start and end date, sorted by how many days it took, then by start date.

1. **Find where projects start.** A task starts a project if no other task ends on its `Start_Date`. In other words, its `Start_Date` is **not** among the `End_Date` values.
2. **Find where projects end.** A task ends a project if no other task starts on its `End_Date`. Its `End_Date` is **not** among the `Start_Date` values.
3. **Pair each start with its end.** Projects do not overlap, so a project's end date is the **earliest** end date that comes after its start. Combine every start with every end, keep the pairs where `Start_Date < End_Date`, and take `MIN(End_Date)` for each start.
4. **Sort the result.** Order by the project length, `DATEDIFF(MIN(End_Date), Start_Date)`, and break ties with `Start_Date`.

**Example:**

| Task_ID | Start_Date | End_Date |
| --- | --- | --- |
| 1 | 2015-10-01 | 2015-10-02 |
| 2 | 2015-10-02 | 2015-10-03 |
| 3 | 2015-10-03 | 2015-10-04 |
| 4 | 2015-10-13 | 2015-10-14 |

- Project starts: `2015-10-01`, `2015-10-13`
- Project ends: `2015-10-04`, `2015-10-14`
- For `2015-10-01`, the earliest end after it is `2015-10-04` (3 days).
- For `2015-10-13`, the earliest end after it is `2015-10-14` (1 day).

Output, shortest project first:

```text
2015-10-13 2015-10-14
2015-10-01 2015-10-04
```

## Solution

```sql
SELECT
    s.Start_Date,
    MIN(e.End_Date) AS End_Date
FROM
    (SELECT Start_Date
     FROM Projects
     WHERE Start_Date NOT IN (SELECT End_Date FROM Projects)) s,
    (SELECT End_Date
     FROM Projects
     WHERE End_Date NOT IN (SELECT Start_Date FROM Projects)) e
WHERE s.Start_Date < e.End_Date
GROUP BY s.Start_Date
ORDER BY
    DATEDIFF(MIN(e.End_Date), s.Start_Date),
    s.Start_Date;
```

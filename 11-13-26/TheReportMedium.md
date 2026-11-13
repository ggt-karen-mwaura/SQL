# The Report

- **Difficulty:** Medium
- **Problem:** [HackerRank - The Report](https://www.hackerrank.com/challenges/the-report/problem)

## Intuition

`Students` and `Grades` share no common key. Instead, each student falls into a mark range, so we use a **non-equi join**: `s.Marks BETWEEN g.Min_Mark AND g.Max_Mark` matches every student to their grade.

Students with grade 8 or higher keep their names. A `CASE` expression replaces every other name with the literal string `'NULL'`.

The ordering takes care of the remaining rules:

- `g.Grade DESC` sorts from the highest grade to the lowest.
- `Name ASC` sorts students alphabetically within grades 8-10.
- `s.Marks ASC` applies to grades below 8. All of those names are `'NULL'`, so they tie on name and are sorted by marks ascending.

## Solution

```sql
SELECT
    CASE WHEN g.Grade >= 8 THEN s.Name ELSE 'NULL' END AS Name,
    g.Grade,
    s.Marks
FROM Students s
JOIN Grades g
    ON s.Marks BETWEEN g.Min_Mark AND g.Max_Mark
ORDER BY
    g.Grade DESC,
    Name ASC,
    s.Marks ASC;
```

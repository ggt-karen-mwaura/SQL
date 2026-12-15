# Students and Examinations

- **Difficulty:** Easy
- **Problem:** [LeetCode - Students and Examinations](https://leetcode.com/problems/students-and-examinations/)

## Intuition

For each student and **each** subject, we need the number of times the student attended that subject's exam, including subjects with zero attempts. The result is ordered by `student_id` and `subject_name`.

1. **Build every student-subject pair.** `Students CROSS JOIN Subjects` pairs each student with every subject. This guarantees a row even when a student never sat a subject's exam.
2. **Attach the exam attempts.** `LEFT JOIN Examinations` matches on both `student_id` and `subject_name`. Pairs with no attempts are kept, with `NULL` in the `Examinations` columns.
3. **Count attempts per pair.** Grouping by student and subject, `COUNT(e.student_id)` counts only non-`NULL` values, so pairs with no exam rows get `0`. `COUNT(*)` would return `1` for those pairs, because it counts the row itself.
4. **Sort the result.** `ORDER BY s.student_id, sub.subject_name` returns the rows in the required order.

## Solution

```sql
SELECT s.student_id,
       s.student_name,
       sub.subject_name,
       COUNT(e.student_id) AS attended_exams
FROM Students s
CROSS JOIN Subjects sub
LEFT JOIN Examinations e
  ON s.student_id = e.student_id
 AND sub.subject_name = e.subject_name
GROUP BY s.student_id, s.student_name, sub.subject_name
ORDER BY s.student_id, sub.subject_name;
```

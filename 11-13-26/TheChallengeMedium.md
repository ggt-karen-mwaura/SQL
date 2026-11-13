# Challenges

- **Difficulty:** Medium
- **Problem:** [HackerRank - Challenges](https://www.hackerrank.com/challenges/challenges/problem)

## Intuition

Start by counting how many challenges each student created: join `Hackers` to `Challenges` and group by `hacker_id` and `name`. The tricky part is the filtering rule. If several students created the same number of challenges, keep them only when that number is the maximum. Otherwise drop them.

The `HAVING` clause expresses this as two conditions joined by `OR`:

1. **The count equals the maximum count.** A subquery counts challenges per hacker and takes the `MAX`, so everyone tied at the top is kept.
2. **The count is unique.** The same per-hacker counts are grouped by count value, and `HAVING COUNT(*) = 1` keeps only the counts that exactly one student has.

A student who passes either condition is kept. The result is ordered by total challenges descending, then by `hacker_id`.

## Solution

```sql
SELECT h.hacker_id,
       h.name,
       COUNT(c.challenge_id) AS total
FROM Hackers h
JOIN Challenges c
  ON h.hacker_id = c.hacker_id
GROUP BY h.hacker_id, h.name
HAVING
    -- Keep everyone tied at the maximum count
    COUNT(c.challenge_id) = (
        SELECT MAX(t.cnt)
        FROM (SELECT COUNT(*) AS cnt
              FROM Challenges
              GROUP BY hacker_id) t
    )
    -- Otherwise keep only counts that no other student shares
    OR COUNT(c.challenge_id) IN (
        SELECT t.cnt
        FROM (SELECT COUNT(*) AS cnt
              FROM Challenges
              GROUP BY hacker_id) t
        GROUP BY t.cnt
        HAVING COUNT(*) = 1
    )
ORDER BY total DESC, h.hacker_id;
```

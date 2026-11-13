# Contest Leaderboard

- **Difficulty:** Medium
- **Problem:** [HackerRank - Contest Leaderboard](https://www.hackerrank.com/challenges/contest-leaderboard/problem)

## Intuition

A hacker's total score is the sum of their **best** score on each challenge, so multiple submissions to the same challenge must not be double-counted. First, a subquery groups `Submissions` by `hacker_id` and `challenge_id` and keeps the `MAX(score)` for each pair. Then join that result to `Hackers` and sum the per-challenge maximums for each hacker. `HAVING SUM(...) > 0` drops hackers whose total is 0. Finally, order by total score descending and break ties by `hacker_id` ascending.

## Solution

```sql
SELECT h.hacker_id, h.name, SUM(m.max_score) AS total_score
FROM Hackers h
JOIN (
    SELECT hacker_id, challenge_id, MAX(score) AS max_score
    FROM Submissions
    GROUP BY hacker_id, challenge_id
) m ON h.hacker_id = m.hacker_id
GROUP BY h.hacker_id, h.name
HAVING SUM(m.max_score) > 0
ORDER BY total_score DESC, h.hacker_id ASC;
```

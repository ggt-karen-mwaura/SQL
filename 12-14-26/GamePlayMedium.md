# Game Play Analysis IV

- **Difficulty:** Medium
- **Problem:** [LeetCode - Game Play Analysis IV](https://leetcode.com/problems/game-play-analysis-iv/)

## Intuition

We need the fraction of players who logged in again on the day **right after** their first login, rounded to 2 decimal places. That is the number of players who returned the next day divided by the total number of players.

1. **Attach each player's first login to every row.** In the subquery, `MIN(event_date) OVER (PARTITION BY player_id)` is a window function. It adds the player's earliest login date as a new column, `first_login`, on every row without collapsing rows the way `GROUP BY` would.
2. **Count the next-day returns.** `COUNT(*) FILTER (WHERE event_date = first_login + 1)` counts rows where the player logged in the day after their first login. `(player_id, event_date)` is the primary key, so each player has at most one such row, and this count equals the number of returning players.
3. **Count all players.** `COUNT(DISTINCT player_id)` is the denominator.
4. **Avoid integer division.** Dividing two integers in PostgreSQL discards the decimal part (for example, `1 / 3 = 0`). Casting the numerator to `::numeric` forces a decimal result, and `ROUND(..., 2)` then formats it.

## Solution

```sql
SELECT ROUND(
    COUNT(*) FILTER (WHERE event_date = first_login + 1)::numeric
    / COUNT(DISTINCT player_id),
    2
) AS fraction
FROM (
    SELECT player_id, event_date,
           MIN(event_date) OVER (PARTITION BY player_id) AS first_login
    FROM Activity
) t;
```

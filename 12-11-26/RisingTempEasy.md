# Rising Temperature

- **Difficulty:** Easy
- **Problem:** [LeetCode - Rising Temperature](https://leetcode.com/problems/rising-temperature/)

## Intuition

We need the IDs of days whose temperature was higher than the **previous calendar day's**. Each day has to be compared with another row in the same `Weather` table, so we use a self-join.

1. **Pair each day with yesterday.** `w1` is the current day and `w2` is the day before. The condition `w1.recordDate = w2.recordDate + 1` matches each date with the date exactly one day earlier. In PostgreSQL, adding an integer to a `DATE` adds that many days.
2. **Compare the temperatures.** `WHERE w1.temperature > w2.temperature` keeps only the days that were warmer than the day before.

Matching on the actual date, rather than on `id` order or row position, matters because the dates may have gaps. A day with no record for the day before has no match, so it's correctly excluded.

## Solution

```sql
SELECT w1.id
FROM Weather w1
JOIN Weather w2 ON w1.recordDate = w2.recordDate + 1
WHERE w1.temperature > w2.temperature;
```

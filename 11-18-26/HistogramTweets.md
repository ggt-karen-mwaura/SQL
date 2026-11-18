# Histogram of Tweets

- **Difficulty:** Easy
- **Problem:** [DataLemur - Histogram of Tweets](https://datalemur.com/questions/sql-histogram-tweets)

## Intuition

The histogram needs two levels of counting, so the query aggregates twice.

1. **Count tweets per user.** The CTE `user_tweets` keeps only tweets posted in 2022 (`EXTRACT(YEAR FROM tweet_date) = 2022`), groups them by `user_id`, and counts each user's tweets. Each row is now one user with their tweet total.
2. **Count users per tweet total.** The outer query groups those rows by `tweet_count`. Each group is one histogram bucket, and `COUNT(user_id)` gives how many users fall into it.

Filtering by year must happen in the first step, before the per-user counts are calculated. The buckets are ordered by `tweet_bucket` ascending.

## Solution

```sql
WITH user_tweets AS (
  SELECT user_id, COUNT(tweet_id) AS tweet_count
  FROM tweets
  WHERE EXTRACT(YEAR FROM tweet_date) = 2022
  GROUP BY user_id
)
SELECT tweet_count AS tweet_bucket, COUNT(user_id) AS users_num
FROM user_tweets
GROUP BY tweet_count
ORDER BY tweet_bucket;
```

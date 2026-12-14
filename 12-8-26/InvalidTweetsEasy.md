# Invalid Tweets

- **Difficulty:** Easy
- **Problem:** [LeetCode - Invalid Tweets](https://leetcode.com/problems/invalid-tweets/)

## Intuition

We need the IDs of tweets that are **invalid**. A tweet is invalid when its `content` is longer than 15 characters. Everything we need is in the `Tweets` table.

1. **Measure the tweet.** `LENGTH(content)` returns the number of characters in the text.
2. **Keep the long ones.** Strictly more than 15 characters is invalid, so the filter is `> 15`, not `>= 15`.

The result can be returned in any order, so no `ORDER BY` is needed.

## Solution

```sql
SELECT tweet_id
FROM Tweets
WHERE LENGTH(content) > 15;
```

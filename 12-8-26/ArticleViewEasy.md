# Article Views I

- **Difficulty:** Easy
- **Problem:** [LeetCode - Article Views I](https://leetcode.com/problems/article-views-i/)

## Intuition

We need the IDs of all authors who viewed **at least one of their own** articles. Each row in `Views` records one viewer looking at one article, along with that article's author.

1. **Find self-views.** An author viewed their own article when `author_id = viewer_id` on the same row.
2. **Remove duplicates.** An author can view their own articles many times, or view several of them, which produces repeated rows. `DISTINCT` keeps each author once.
3. **Match the expected output.** The column must be named `id` and sorted in ascending order, so we alias `author_id AS id` and add `ORDER BY id`.

## Solution

```sql
SELECT DISTINCT author_id AS id
FROM Views
WHERE author_id = viewer_id
ORDER BY id;
```

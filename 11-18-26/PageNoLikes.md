# Page With No Likes

- **Difficulty:** Easy
- **Problem:** [DataLemur - Page With No Likes](https://datalemur.com/questions/sql-page-with-no-likes)

## Intuition

We want the pages in `pages` that have no matching row in `page_likes`. This is an **anti-join**.

A `LEFT JOIN` keeps every page, whether or not it has likes. When a page has no likes, the columns from `page_likes` come back as `NULL`. Filtering with `WHERE pl.page_id IS NULL` therefore keeps only the pages with zero likes. The result is sorted by `page_id` ascending.

`NOT EXISTS` or `NOT IN` would also work. `LEFT JOIN ... IS NULL` is a common and readable way to write it.

## Solution

```sql
SELECT p.page_id
FROM pages AS p
LEFT JOIN page_likes AS pl
  ON p.page_id = pl.page_id
WHERE pl.page_id IS NULL
ORDER BY p.page_id ASC;
```

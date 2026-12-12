# Holiday book list: yearly update and redirects

The holiday book list ("An ongoing list of great books") is a single post that gets updated every December. Each year the post file is renamed to the new date, so its URL changes. Old URLs redirect to the current one using the `jekyll-redirect-from` plugin.

## How the redirect works

- `jekyll-redirect-from` is enabled in the `plugins` list in `_config.yml`. It ships with the `github-pages` gem and is supported by GitHub Pages, so there is nothing extra to install.
- The post lists every previous URL under `redirect_from` in its frontmatter.
- For each listed URL, the plugin generates a small HTML page that forwards to the post's current URL (meta refresh, JavaScript, and a canonical link). GitHub Pages cannot serve real 301 redirects, so this is the standard approach.
- The redirect pages do not appear in the archive, blog index, or sitemap. Only the current post does.

## URL history

| Date | URL | Status |
|---|---|---|
| 2023-12-15 | `/blog/2023/12/15/holiday-book-list/` | redirects |
| 2025-12-14 | `/blog/2025/12/14/holiday-book-list/` | redirects |
| 2026-12-13 | `/blog/2026/12/13/holiday-book-list/` | current |

There was no rename in 2024. The separate post `/blog/2023/01/16/holiday-books/` is a different post and is not part of this chain.

## Yearly update steps

1. Rename the post with `git mv` so history is kept:

   ```bash
   git mv _posts/2026-12-13-holiday-book-list.md _posts/<YYYY-MM-DD>-holiday-book-list.md
   ```

2. Add the URL the post just left to `redirect_from`, keeping all earlier entries:

   ```yaml
   redirect_from:
     - /blog/2026/12/13/holiday-book-list/
     - /blog/2025/12/14/holiday-book-list/
     - /blog/2023/12/15/holiday-book-list/
   ```

3. Update the post content with the new year's picks.
4. Add a row to the URL history table above.
5. Optionally point internal links at the new URL. They work through the redirect either way. As of December 2026 the old URL is linked from `llms.txt`, `_posts/2023-01-16-holiday-books.md`, and `_posts/2026-01-12-reading-habit.md`.

## Testing

With the server running, each old URL should load and forward to the current one:

```bash
curl -s http://localhost:4000/blog/2025/12/14/holiday-book-list/ | grep refresh
```

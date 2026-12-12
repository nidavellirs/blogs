# Nidavellirs Blog Mirror

A public, GitHub-hosted mirror of articles originally published at
[nidavellirs.com](https://nidavellirs.com). Each syndicated post is a Markdown file
with front matter; GitHub Pages renders them as a small site, and every page sets a
`<link rel="canonical">` back to the original so SEO credit stays on the main blog.

## One-time setup

1. **Create a public repo** on GitHub (e.g. `blog-mirror`) — no README/license needed.
   Public is required for free GitHub Pages and for the SEO/discovery benefit.
2. **Push this scaffold:**
   ```bash
   cd blog-mirror
   git init
   git add .
   git commit -m "Initial blog mirror scaffold"
   git branch -M main
   git remote add origin https://github.com/<you>/blog-mirror.git
   git push -u origin main
   ```
3. **Enable Pages:** repo **Settings → Pages → Source: Deploy from a branch →
   `main` / `/ (root)`**. Your site goes live at
   `https://<you>.github.io/blog-mirror/`.

## Point the console at it

In **console-app → Syndication → Connect account → GitHub**, set:

| Field | Value |
|-------|-------|
| Token | a PAT with **Contents: Read and write** on this repo |
| Repository | `<you>/blog-mirror` |
| Branch | `main` |
| **Folder** | **`_articles`**  ← important: this is the Jekyll collection folder |

> The provider defaults Folder to `posts`; **change it to `_articles`** so files land in
> the collection this site renders. Each post becomes a page at `/<slug>/`.

## How it renders

- Files in `_articles/` use the `article` layout (set by default in `_config.yml`), which
  shows the cover, title, date and body, and sets the canonical link from front matter.
- `index.html` lists every article, newest first.
- No build config to maintain — it uses GitHub Pages' built-in Jekyll.

## Local preview (optional)

```bash
bundle install
bundle exec jekyll serve
# http://127.0.0.1:4000
```

Delete `_articles/example.md` once your real posts start syndicating.

# Mino v1 – Hugo site
Hugo site with the **Mino** theme (`themes/mino`) and 6 sample posts (`content/posts`).

## Deploy
- **Cloudflare Pages:** framework preset "Hugo", build command `hugo`, output `public`.
- **GitHub Pages:** Settings > Pages > Source = GitHub Actions (`.github/workflows/hugo.yml`).

## Edit
- Site name, footer text, social links, Latest count: `hugo.toml`.
- Post front matter: `title`, `description`, `pubDate`, `author`, `category`, `tags`, optional `toc: true` (shows the "On this page" box).
- Images: put files in `static/images/` and use `/images/x.jpg` in posts.
- Dark mode follows the visitor's system and the moon button remembers their choice.

## Search
The magnifier in the header (or the `/` key, or Ctrl/Cmd+K) opens search. It runs in the browser on `/index.json`, which Hugo builds from your posts (needs `[outputs] home = ["HTML", "RSS", "JSON"]` in `hugo.toml`, already set). It searches title, tags, category, description and the first ~4,000 characters of each post.

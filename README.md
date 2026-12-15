# Mino v1 – Hugo site
Hugo site with the **Mino** theme (`themes/mino`) and 6 sample posts (`content/posts`).

## Deploy
- **Cloudflare Pages:** framework preset "Hugo", build command `hugo`, output `public`.
- **GitHub Pages:** Settings > Pages > Source = GitHub Actions (`.github/workflows/hugo.yml`).

## Edit
- Site name, footer text, social links, Latest count: `hugo.toml`.
- Post front matter: `title`, `description`, `pubDate`, `author`, `category`, `tags`, optional `toc: true` (shows the "On this page" box).
- Images: put files in `static/images/` and use `/images/x.jpg` in posts.
- The site always opens in light mode. The moon button switches to dark and remembers the visitor's choice (light or dark) on that browser.

## Search
The magnifier in the header (or the `/` key, or Ctrl/Cmd+K) opens search. It runs in the browser on `/index.json`, which Hugo builds from your posts (needs `[outputs] home = ["HTML", "RSS", "JSON"]` in `hugo.toml`, already set). It searches title, tags, category, description and the first ~4,000 characters of each post.

## SEO and analytics (hugo.toml)
- Set `baseURL` to your real address (with `https://`). Without it, canonical links, share URLs, structured data and the sitemap line in robots.txt are skipped. On GitHub Pages the included workflow passes the address for you.
- Always on: page title, description, author, Open Graph and Twitter card tags, article date and tags, `sitemap.xml`, `robots.txt`.
- Optional under `[params]`: `author`, `twitterHandle`, `ogImage`, `googleSiteVerification` (Search Console code), `googleAnalytics` (GA4 ID like `G-XXXXXXXXXX`). Empty means off. Analytics loads only in the live build, not in `hugo server`.
- Per post: `description` is used for the meta description and share text, `cover` becomes the share image (JPG or PNG; SVG covers are skipped), `noindex: true` asks search engines to skip that page.

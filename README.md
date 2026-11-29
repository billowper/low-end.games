# low-end.games

Website for Low End Games: a studio landing page plus a presskit page per game.
Built with [Jekyll](https://jekyllrb.com/) and Liquid templates.

```
_config.yml            site title, URL, collection settings
_data/studio.yml       studio text: tagline, about, contact emails, social links
_games/                one file per game: presskit fields in front matter, description in the body
  sailytown.md         -> /sailytown/
  sailyboat.md         -> /sailyboat/
  here-ye.md           -> /here-ye/
_layouts/default.html  page shell (head, nav, footer)
_layouts/game.html     presskit page template
_includes/             head, nav, footer, and text.html (placeholder helper)
index.html             landing page
assets/                CSS and images
```

## Editing content

Almost everything you'll edit is in `_data/studio.yml` and `_games/*.md`, not the HTML.

- Any text value that starts with `[` is treated as a placeholder and gets a dashed coral
  outline on the page. Replace it with real text and the outline goes away on its own.
- Text values accept Markdown (`**bold**`, `[links](https://...)`).
- In a game file, delete a list (or set it to `[]`) to hide that section: features, links,
  credits, quotes.
- Images: put them in `assets/img/<game>/` and set `key_art:` or add paths under `screenshots:`.
- Trailer: set `trailer_youtube_id:` to the ID from the YouTube URL (the part after `watch?v=`).
- Adding a game: copy `_games/sailytown.md` to a new file and set `title` and `order`.
  It appears on the landing page, in the nav, and at `/<filename>/`.

## Run locally

Needs Ruby. Then:

```
bundle install
bundle exec jekyll serve
```

and open http://localhost:4000. It rebuilds as you save (restart it after changing `_config.yml`).

## Deploying

GitHub Actions builds the site on every push and pull request
(`.github/workflows/pages.yml`). Pushes to `main` are deployed to GitHub Pages, and the
low-end.games domain (registered at Porkbun) points at GitHub Pages.

One-time setup:

1. **GitHub repo:** Settings → Pages → Build and deployment → Source: **GitHub Actions**.
2. **GitHub repo:** Settings → Pages → Custom domain: `low-end.games`, then tick
   **Enforce HTTPS** once the certificate is ready (can take up to an hour after DNS works).
3. **Porkbun DNS** for low-end.games: remove any existing parking/ALIAS/A/CNAME records
   for the root and `www`, then add:

   | Type  | Host  | Answer                  |
   |-------|-------|-------------------------|
   | A     | (blank) | 185.199.108.153       |
   | A     | (blank) | 185.199.109.153       |
   | A     | (blank) | 185.199.110.153       |
   | A     | (blank) | 185.199.111.153       |
   | AAAA  | (blank) | 2606:50c0:8000::153   |
   | AAAA  | (blank) | 2606:50c0:8001::153   |
   | AAAA  | (blank) | 2606:50c0:8002::153   |
   | AAAA  | (blank) | 2606:50c0:8003::153   |
   | CNAME | www   | billowper.github.io     |

4. Optional but recommended: verify the domain under your GitHub account's
   Settings → Pages, so nobody else can claim it for their Pages site.

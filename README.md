# low-end.games

Static website for Low End Games: a studio landing page plus a presskit page per game.
Plain HTML and CSS, no build step.

```
index.html              studio landing page
sailytown/index.html    Sailytown presskit
sailyboat/index.html    Sailyboat presskit
assets/css/style.css    all styles (design tokens at the top, from the logo)
assets/img/             logo, favicon, social preview image
```

## Editing

All the text is placeholder for now. Every spot to fill in is wrapped in `class="guess"`, which
shows a dashed coral outline on the page, and the text itself is in `[square brackets]`.
Search the HTML for `guess` to find them all. Once a piece of text is real, delete the
`guess` class from it (or delete the `.guess` rule in `style.css` when you're done).

Each game page has these sections, in order: factsheet, one-liner, description, features,
history, trailer, screenshots, press assets, links, credits, quotes & awards, contact.
Delete any section you don't need.

- Key art and screenshots: put images in `assets/img/sailytown/` or `assets/img/sailyboat/`
  and replace the placeholder `<div class="art">` contents with an `<img>`. A comment next to
  each placeholder shows the markup.
- Trailer: paste a YouTube embed into the `.video` box on each game page.
- Links in the socials list and the store button currently point to `#`.

## Preview locally

```
python3 -m http.server 8000
```

then open http://localhost:8000. Pages use root-relative paths (`/assets/...`), so open them
through a server rather than double-clicking the files.

## Deploying to Porkbun

The site has to be served from the domain root. Either:

1. Use Porkbun's static hosting with its GitHub connection, pointed at this repo's `main` branch
   and the repo root, or
2. Upload the whole folder (everything except `.git`) to the web root via Porkbun's file manager or FTP.

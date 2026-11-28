# low-end.games

Static website for Low-End Games: a studio landing page plus a presskit page per game.
Plain HTML and CSS, no build step.

```
index.html              studio landing page
sailytown/index.html    Sailytown presskit
sailyboat/index.html    Sailyboat presskit
assets/css/style.css    all styles (design tokens at the top, from the logo)
assets/img/             logo, favicon, social preview image
```

## Editing

- Copy marked `class="guess"` is placeholder text. It shows with a dashed coral outline.
  Replace the text and remove the class once it's real.
- Key art and screenshots: drop images into `assets/img/sailytown/` or `assets/img/sailyboat/`
  and swap the placeholder `<div class="art">` contents for an `<img>` (there's a comment
  showing the markup next to each placeholder).
- Trailer: paste a YouTube embed into the `.video` box on each game page.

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

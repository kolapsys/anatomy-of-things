# Anatomy of Things

A public collection of interactive isometric figures explaining how things work.

## Figures

- [How 125 kHz RFID works](figures/125khz-rfid.html) — EM4100 A6 passive tag example. The animation slows the data cursor; the stated carrier and bit timings are real.
- [How a key works](figures/key-works.html) — a cutaway pin tumbler lock.

Each figure is a standalone HTML page. Its SVG companion is a static, non-interactive illustration. The light theme is provided alongside each dark version.

## Add a figure

1. Put the self-contained HTML and SVG exports in `figures/`.
2. Add a preview card with a short description to `index.html`.
3. Commit and push to `main`. GitHub Pages republishes the site after each push.

## Publish with GitHub Pages

In the repository, open **Settings → Pages**, choose **Deploy from a branch**, then select `main` and `/(root)`. Save. The site is served from `index.html`.

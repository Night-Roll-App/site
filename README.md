# night-roll-site

Marketing and support site for the Night Roll apps. Plain static HTML + one
stylesheet (`css/site.css`); no JavaScript, no build step, no third-party
requests (fonts are self-hosted in `fonts/`).

Preview: `python3 -m http.server 8000` in this folder, open http://localhost:8000/

- `index.html` home; `night-roll/`, `fretworks/`, `tuner/`, `retro-player/` app pages
- `support/` (contact, FAQ, importing files), `privacy/`, `press/` (+ `press/night-roll-press-kit.zip`)
- `guides/` step-by-step guides (`guides/import-game-music/` is the import guide with worked examples)
- `help/` short FAQ pages, one per app (`help/night-roll/`, `help/retro-player/`, `help/fretworks/`, `help/tuner/`)
- `img/icons` pixel icons (nearest-neighbour), `img/shots` web screenshots (WebP)
- `press/icons`, `press/screenshots` full-size originals

All links are relative, so the site works at a domain root or under a
sub-path. Exception: `404.html` uses root-absolute links (GitHub Pages serves
it at any depth), so it assumes the site is deployed at a domain root.

## Placeholders

App Store buttons are placeholders: every one is an
`<a class="store" data-appstore="<app>" aria-disabled="true">` with no href.
When an app is approved, replace each with Apple's official badge artwork and
the app's link (`grep -rn 'data-appstore="fretworks"'` finds them).

## Content rules

No commercial game names, logos or game screenshots; chip-music support is
described by file format only, with no links to file archives. Screenshots
show public-domain starters or the apps' own exercises. Import examples use
made-up file names ("My RPG (16-bit).zip"), never a real game's.

The Retro Player screenshots predate the Up next tab and the removal of the
Fall view; the Fall screenshot is no longer shown on the site but is still in
`img/shots`, `press/screenshots` and the press-kit zip until new ones are made.

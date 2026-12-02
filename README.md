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

Retro Player screenshots (2026-11-29) come from the store set in
night-roll-daw `docs/store/retro/screenshots/` (iPhone 1320×2868, iPad
2064×2752): `img/shots/rp-iphone-*-480.webp`, `rp-ipad-*-720.webp`, full PNGs
in `press/screenshots/retro-player-{iphone,ipad}-*`. The songs on screen are
made-up chip tunes written for the screenshots ("Crystal Caverns" and friends).
The Library shot is left off the site: the app labels imported games with
their console's name.

## Search basics

Every page has a `<title>`, meta description, Open Graph/Twitter tags and a
`<link rel="canonical">` (same URL as `og:url`). The four app pages and the
home page carry schema.org JSON-LD (data only, not script); when an app goes
live, add its `installUrl`/`sameAs` App Store link there too. `sitemap.xml`
lists every public page (not `404.html` or `review/`); add new pages to it.

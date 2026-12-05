# icx-web

The homepage of **Inner Circle Excavations `<ICX>`**, an EVE Online industrial alliance.

A static, dependency-free site: plain HTML and CSS in [`public/`](public/), deployed on Vercel. The design follows the ICX brand system in [team-mirae/icx](https://github.com/team-mirae/icx) (tokens, typefaces, square corners, one yellow highlight per view).

## Structure

| Path | What it is |
| --- | --- |
| `public/index.html` | The homepage: alliance profile, member corporations, how to join |
| `public/styles.css` | Styles, built on the ICX design tokens |
| `public/404.html` | Not-found page |
| `public/brand/` | Logo files copied unchanged from team-mirae/icx |
| `vercel.json` | Vercel config: static output from `public/`, clean URLs, headers |

## Local preview

```sh
npx serve public
```

## Deploy

Import the repository in Vercel (no framework, no build step; `vercel.json` sets the output directory), or from the CLI:

```sh
vercel link   # once
vercel        # preview
vercel --prod # production
```

## Updating content

Alliance and corporation details are written by hand in `public/index.html` and dated in the "Details as of" note. Check ESI (`GET /alliances/99014689/corporations/`) and each corporation's in-game bio before changing them, and update the date.

Logo files must stay byte-identical to the ones in team-mirae/icx. Copy new versions from there; never edit them here.

## Copyright

**© 2026 Mirae Research (미래 리서치). All rights reserved.** See [`LICENSE`](LICENSE).

This repository is public for reference only. It is not open source. The Inner Circle Excavations name, logos and brand assets are governed by the [ICX brand usage policy](https://github.com/team-mirae/icx#usage-policy).

EVE Online and all related names and marks are the property of Fenris Creations (formerly CCP Games). Inner Circle Excavations is a player organisation and is not affiliated with or endorsed by Fenris Creations.

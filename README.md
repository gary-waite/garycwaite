# Gary C Waite — Terminus

**You followed the address to the end of the line.**

The source for [garycwaite.com](https://garycwaite.com), the personal site of Gary C Waite in Dallas, Texas.

A deliberately small, static website: one page, no framework, no runtime dependencies. The design pairs the language and quiet symbolism of a railway terminus with the restraint of a private office.

## Preview locally

Serve the repository root over HTTP so the local styles, fonts, and assets resolve correctly:

```bash
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

## Site files

- `index.html` — page content, metadata, and structured data
- `site.css` — layout, typography, and visual system
- `favicon.svg` — site mark
- `og.svg` — social sharing graphic
- `404.html` — not-found page
- `fonts/` — locally served typefaces and license notices

## Deployment

The site is deployed on Vercel. The production branch is the deployment source.

## Type and licensing

The locally served Latin WOFF2 font files are sourced from [Fontsource](https://github.com/fontsource/font-files/tree/8b3b3f9f98f0e27f98658920433e9659913efe8f/fonts): Fraunces and IBM Plex Mono. Fraunces uses its variable weight and optical-sizing axes.

Retain the accompanying font license notices whenever the font files are redistributed.

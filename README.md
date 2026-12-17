# disbot-blog

A lightweight blog front-end themed around Discord bot development — tutorials, slash-command recipes, and notes on building bots that stay online 24/7.

The whole site is a **single self-contained HTML file** (`index.html`) with no build step and no backend. Open it directly in a browser, or host it anywhere that serves static files.

## Features

- Discord-inspired dark theme (`#5865F2` blurple, `#57F287` green)
- Hero / featured posts / code showcase / article grid sections
- Responsive layout with a collapsible mobile navbar
- Pure CSS + a little vanilla JS — Font Awesome is the only external asset

## Run locally

```bash
# any static server works
python -m http.server 8080
# then open http://localhost:8080
```

## Deploy

The repo ships with a GitHub Pages workflow (`.github/workflows/pages.yml`). Push to `main` and the site is published at:

<https://ldsceoceo.github.io/disbot-blog/>

Any other static host (Cloudflare Pages, Vercel, Netlify, an Nginx container) works too — just serve `index.html`.

## Customize

| What | Where |
| --- | --- |
| Colors, spacing, typography | CSS variables in `:root` at the top of `index.html` |
| Site title / description | `<title>` and `<meta name="description">` |
| Nav links, hero copy, post cards | the corresponding `<section>` blocks |
| Code sample | the `#code-showcase` section |

## License

MIT

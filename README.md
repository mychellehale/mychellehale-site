# mychellehale.com

Personal site for Mychelle Hale, Senior Data Scientist.

Static HTML pages with a shared stylesheet. Deployed via Cloudflare Workers (static assets), not Pages. Config in `wrangler.jsonc`, worker name `mychellehale-site`, serving `./public`.

## Pages

- `public/index.html` — home
- `public/about.html` — about
- `public/projects.html` — projects
- `public/speaking.html` — speaking
- `public/writing.html` — writing
- `public/contact.html` — contact
- `public/travel.html` — travel photos
- `public/legal.html` — privacy, terms and accessibility
- `public/photos/` — cropped, with location data removed
- `public/fonts/` — Tenor Sans and Instrument Sans (open licenses included)
- `public/og-image.jpg` — picture shown when the site is shared
- `public/style.css` — shared styles

The photos in public/photos are not licensed for reuse. All rights reserved.

## Deploying

Any push to `main` triggers an automatic redeploy (~1-2 min).


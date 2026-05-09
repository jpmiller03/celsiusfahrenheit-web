# celsiusfahrenheit.app

Marketing site for the [CelsiusFahrenheit](https://apps.apple.com/us/app/celsiusfahrenheit/id6760893492) iOS widget.

Static HTML — no build step. Served via Cloudflare Pages.

## Files

- `index.html` — landing page (functional inline converter, narrative copy, widget demos, App Store CTA)
- `privacy.html` — privacy policy (ported from realpazzo.com/celsiusfahrenheit/privacy)
- `404.html` — not-found page
- `robots.txt`, `sitemap.xml` — SEO basics
- `_redirects` — Cloudflare Pages routing (e.g. `/privacy` → `/privacy.html`)

## Assets to add

The HTML references these but they're not yet committed — drop them at the repo root:

- `icon.png` — square app icon, ~512×512 (used in nav + favicon)
- `apple-touch-icon.png` — 180×180 for iOS home screen
- `og.png` — 1200×630 social preview card

You can lift `AppIcon1024x1024.jpg` from the iOS app's asset catalog and resize.

## Local preview

Just open `index.html` in a browser, or:

```
python3 -m http.server 8080
```

## Deploy (Cloudflare Pages)

1. Push this repo to GitHub.
2. Cloudflare dashboard → Workers & Pages → Create → Pages → Connect to Git.
3. Select the repo. Build settings:
   - **Framework preset:** None
   - **Build command:** *(leave blank)*
   - **Build output directory:** `/` *(or leave default)*
4. After first deploy, add custom domain `celsiusfahrenheit.app` (DNS already in Cloudflare).

## SEO targeting

The copy targets "I can't intuit the other temperature scale" queries, not just converter searches:

- "how to learn celsius as an american"
- "getting used to celsius after moving"
- "temperature conversion expat"
- plus high-volume `celsius fahrenheit converter` traffic via the inline converter

If you change the positioning, update the `<title>`, meta description, OG tags, and the H1/lede in `index.html` together.

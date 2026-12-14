# Social sharing meta tags
- **Agent:** claude (Opus 5.5)
- **Finished at:** 2026-12-08 18:24

## Asked
Add Open Graph and Twitter Card tags to `index.html`, `elements.html` and `generic.html`.

## Plan
- [x] add the tags to the three pages
- [x] changelog line
- [x] check the tags (commit and delivery are done by Autobots)

## Decisions
- The three pages are redirect stubs to alderoberge.com, so `og:url` matches their canonical URL.
- The stubs have no description: the text comes from the intro of the old `index.html` (before cf7d319). Also added as `meta name="description"`.
- Image is `apple-touch-icon.png` on alderoberge.github.io, where this repo serves it. It is 180x180, so `twitter:card` is `summary`.

## Files touched
- `index.html`, `elements.html`, `generic.html`, `CHANGELOG.md`

## Changelog line
Links to the site now carry a title, description and picture for social media previews.

## Retro
- **Verified how:** tag count in each page; image URL returns 200. No social preview validator run.
- **Wasted time on:** nothing
- **Faster next time:** nothing
- **Perfect?** yes. Crawlers that follow the redirect or `og:url` read alderoberge.com's own tags instead (that site already has `og:title`).
- **Follow-up:** none

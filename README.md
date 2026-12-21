# Vision Electric — Sensors Catalog 2026

Static, single-page product catalog for Vision Electric (sensors for Cummins / Perkins / Caterpillar / Volvo / Deutz and 70+ other engine series).

**2,244 part numbers · 76 engine series · 2,127 product photos · 39 source catalog pages.**

## What it is

| Item | Detail |
| --- | --- |
| Entry | `index.html` (single page, no build step, no framework) |
| Photos | `.webp` stored as base64 inside 155 category chunks under `data/` |
| Loading | each chunk is injected only when its category comes within 1400px of the viewport |
| Search | by part number, engine series name or sensor type |
| Interaction | click any card to copy its part number to the clipboard |
| Layout | desktop shows a permanent 76-series sidebar; toolbar is sticky; mobile collapses to one column |

## Structure

```
index.html            the whole page: markup + inline CSS + inline JS
 data/c{N}_{M}.js      one file per category, ~23 kB each, sets window.VHC[key] = {hash: base64}
```

The chunk key equals the id of its `.cat` block in `index.html` (e.g. `c9_3`). The page loads `data/<id>.js` on demand, so keep the two in sync when regenerating.

## Deploy

`.github/workflows/deploy.yml` publishes the site to GitHub Pages.

- On the first run it downloads `index.html` plus all 155 chunks from the source build, commits them here, then deploys.
- Later runs skip the download (the files are already in the repo) and just deploy.
- To publish an edited copy, edit the files here and push to `main`.

## Notes

- All images are inline base64, so the page works offline once loaded; nothing is fetched from a third-party host.
- No build tooling, no dependencies, no analytics.

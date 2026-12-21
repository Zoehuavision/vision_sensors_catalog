# Vision Electric — Sensors Catalog 2026

Static, single-page product catalog for Vision Electric (engine sensors for Cummins / Perkins / Caterpillar / Volvo / Deutz and 70+ other engine series).

**2,244 part numbers · 76 engine series · 2,127 product photos · 39 source catalog pages.**

## What it is

| Item | Detail |
| --- | --- |
| Entry | `index.html` — single page, no build step, no framework, no dependencies |
| Photos | `.webp` stored as base64 inside 155 category chunks under `data/` |
| Loading | a chunk is injected only when its category comes within 1400px of the viewport |
| Search | by part number, engine series name or sensor type |
| Interaction | click any card to copy its part number to the clipboard |
| Layout | desktop shows a permanent 76-series sidebar, sticky toolbar; mobile collapses to one column |

## Structure

```
index.html            whole page: markup + inline CSS + inline JS
data/c{N}_{M}.js      one file per category (~5-70 kB), sets window.VHC[key] = {hash: base64}
.github/workflows/    sync.yml — fills in any missing chunk and commits it back
```

The chunk key equals the `id` of its `.cat` block in `index.html` (e.g. `c9_3`). The page requests `data/<id>.js` on demand, so the two must stay in sync when regenerating.

## Publishing

Everything is plain static files at the repository root, so GitHub Pages can serve it straight from the branch:

**Settings → Pages → Build and deployment → Source: _Deploy from a branch_ → Branch: `main` / `(root)` → Save.**

The site then appears at `https://<owner>.github.io/vision_sensors_catalog/`.

`Actions → sync-catalog` only checks that every category has its chunk file and re-downloads any that are missing; it does not deploy anything.

## Notes

- All images are inline base64, so the page works offline once a category is loaded; nothing is fetched from a third-party host.
- No build tooling, no dependencies, no analytics, no cookies.

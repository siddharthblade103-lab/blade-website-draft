# BLADE — Website Draft

An original, single-file website draft for **Blade**, with a co-founder announcement poster section. The visual language is *defence-inspired* — dark surfaces, precise grids, stencil-like labels, and high-contrast accents — used as inspiration only. No layout, text, logo, imagery, or brand asset has been copied from any existing website.

## What's inside

| File | Purpose |
| --- | --- |
| `index.html` | The complete draft: markup and styles in one file, no build step and no dependencies. |
| `README.md` | This guide. |

### Page sections

1. **Hero** — "Built sharp. Built to protect." with primary calls to action and a three-point summary strip.
2. **Capabilities** — three editable cards: Protection, Awareness, Response.
3. **Co-founder posters** — three announcement poster directions in a 4:5 ratio, ready for social sharing:
   - *Meet our Co-founder* (dark / olive)
   - *Sharper Together* (light)
   - *The next edge begins* (dark / ember)
4. **Principles** — the originality rule this draft follows.
5. **Footer** — contact placeholder.

## Preview locally

No installation needed. Either:

- open `index.html` directly in a browser, or
- serve the folder for a closer-to-production preview:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Customize before launch

Search `index.html` for square brackets and replace every placeholder:

- `[Co-founder Name]`, `[Role]`, `[One-line introduction]`, `[Focus Area]`
- `[email]` in the footer
- Capability card copy — replace the draft text with Blade's real products, services, and proof points.

To add a co-founder photo to a poster, place an `<img>` inside the relevant `.poster` article and give it descriptive `alt` text. Keep poster text short enough to read at thumbnail size.

## Design notes

- **Palette:** near-black green background (`#0b0e0c`), signal-lime accent (`#d7ff3f`), ember accent (`#ff6b2c`).
- **Type:** system sans for body text, monospace kickers for section labels — no web-font downloads, so the page loads instantly.
- **Responsive:** the three-column grids collapse to a single column below 820px, and the nav links hide on small screens.
- **Accessibility basics:** semantic landmarks (`header`, `main`, `section`, `footer`), a viewport meta tag, and visible focus-friendly links. When adding real content, check color contrast and add `alt` text to every image.

## Originality rule

Study defence websites only for general UI patterns — contrast, hierarchy, grids, typography. Do not copy their text, images, logos, product names, layouts, or distinctive brand assets. Anything added to this project should be original Blade material or properly licensed.

## Status

Draft 01 — structure and poster directions are in place; real copy, photography, and contact details are still to be added.

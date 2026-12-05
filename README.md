# Zm's Manna Bakeshop

> Small-batch biscuit, bread & pasalubong bakehouse — P-2 Lumbo, Valencia City, Bukidnon.

[![Status](https://img.shields.io/badge/status-live-brightgreen)](#) [![Stack](https://img.shields.io/badge/stack-HTML%20%7C%20CSS-lightgrey)](#) [![License](https://img.shields.io/badge/license-MIT-blue)](#license)

![Zm's Manna Bakeshop homepage](assets/screenshot.webp)

## About

Zm's Manna Bakeshop is a small-batch bakehouse in P-2 Lumbo, Valencia City, Bukidnon, serving biscuits, bread and pasalubong. This repository is the source for its public website — a single, fast, dependency-free static page built with plain HTML and CSS.

## Highlights

- **No build step** — open `index.html` in any browser and it works.
- **No dependencies** — no framework, no bundler, no npm install.
- **Responsive** — hand-tuned layouts for 360 / 768 / 1024 / 1440 px.
- **Accessible** — keyboard-navigable carousel, focus-trapped modal, reduced-motion support.
- **LCP-optimized** — banner image preloaded with high priority; two self-hosted WOFF2 subsets totalling 98 KB, both preloaded, no third-party font request.
- **Zero JavaScript** — carousel, modals and scroll reveals are pure CSS.

## Page sections

| Section | Description |
| --- | --- |
| `#home` | Full-bleed banner: the brand line and the two entry points |
| `#craft` | The double bake as a three-step radio timeline — pure CSS, keyboard-reachable |
| `#products` | Eighteen-product scroll-snap rail, each card a `:target` detail modal |
| `#dispatch` | Sayre Highway itinerary (`<details name>`) beside the 100 g pouch spec stamp |
| `#packaging` | Packaging and resale facts for wholesale buyers |
| `#about` | The bakery, the address, and the map |
| `#contact` | Contact details, hours, address and the dispatch desk |
| Footer | Address, hours, credits |

## Getting started

```bash
# Serve the folder locally
python3 -m http.server 8899
# then open http://localhost:8899
```

Or just open `index.html` directly in your browser.

## Project structure

```
ZMs-Manna-Bakeshop/
├── index.html              # The whole page
├── styles/
│   ├── fonts.css           # @font-face for the two self-hosted typefaces
│   ├── tokens.css          # Design tokens, reset, base elements, snap plan
│   ├── components.css      # Buttons, cards, header, footer, modal, skip link
│   ├── sections.css        # Chapters, banner, carousel, packaging, contact
│   ├── editorial.css       # Editorial grammar + the two interactive artifacts
│   └── animation.css       # Keyframes, scroll-driven motion, reduced motion
└── assets/
    ├── fonts/              # Playfair Display + Plus Jakarta Sans, latin subset, WOFF2
    └── products/           # One 1100 px product shot per item
```

## Tech stack

- **HTML5** — semantic markup, accessibility attributes
- **CSS3** — custom properties, grid, flexbox, scroll-snap, `:has()`, scroll-driven animation
- **Type** — Playfair Display (display) + Plus Jakarta Sans (interface), self-hosted WOFF2, latin subset, preloaded

## Stylesheet architecture

Six external stylesheets, linked directly from `<head>` in cascade order:

1. `fonts.css` — `@font-face` for the two self-hosted typefaces
2. `tokens.css` — colors, spacing, typography, shadows, radii, transitions, z-index, breakpoints
3. `components.css` — buttons, cards, layout, header, footer, modal, skip link
4. `sections.css` — chapter snapping, banner, carousel, packaging, about, contact
5. `editorial.css` — editorial grammar, the bake timeline, the dispatch strip
6. `animation.css` — every `@keyframes`, scroll-driven declaration and the reduced-motion policy

No `@import` and no `<style>` blocks: an import chain makes the browser
discover each file serially and blocks first paint. No inline `style=""`
attributes either — every declaration lives in one of the six files.

Three rules hold it together:

1. **CSS owns appearance.** There is no JavaScript on the page at all: the carousel is scroll-snap, the modals are `:target`, the scroll reveals are `animation-timeline`.
2. **One stylesheet per concern.** Tokens for decisions, components for reusable UI, sections for page-specific layout.
3. **Tokens carry the layout.** Spacing lives in `:root`; change the rhythm in one place.

## Editing cheat sheet

| Task | Where to edit |
| --- | --- |
| Change which font is used | `styles/tokens.css` → `--font-display` / `--font-ui` |
| Replace a font file | drop the WOFF2 in `assets/fonts/`, update `styles/fonts.css` |
| Change a colour | `styles/tokens.css` → `:root` |
| Change site-wide spacing | `styles/tokens.css` → `--gutter`, `--section-space`, `--grid-gap`, `--box-pad` |
| Add a button style | `styles/components.css` → `.btn` variants |
| Edit a product's name, photo or spec table | `index.html` — the card and its `#product-modal-*` block |
| Edit the story or marketing copy | `index.html`; see `docs/COPY.md` for the deck and open questions |
| Change hours / address / phone | `index.html` (contact section and footer) — keep in sync |
| Add a new section | Markup in `index.html`, styles in `styles/sections.css`, tokens in `tokens.css` |
| Change breakpoints | `styles/components.css` and `styles/sections.css` |
| Add or change motion | `styles/animation.css` — keyframes, scroll timelines, reduced-motion policy |

## Conventions

- **Class naming:** flat, one or two tokens — `.card`, `.product-name`, `.btn btn-primary`. No `__` prefixes. Element parts inherit the component name (`product-card` → `product-name`, `product-media`) or drop the prefix entirely inside the component's own block.
- **Cards** separated by hairline borders, not heavy shadows
- **Copy** stays in the bakehouse's own register: location, hours, phone, DTI note, product notes
- **Semantic color aliases** in components (e.g. `var(--color-primary)`, never `#F4C10F`)

## Accessibility

- Every interactive element reachable by keyboard
- Visible focus (3 px ring) on all focusable elements
- Carousel: swipe, drag, and arrow keys inside the scroll box; `aria-roledescription="carousel"`
- Product modals: `:target` panels with a labelled close control and a full-screen backdrop link; the page scroll locks while one is open
- Bake timeline: real radio inputs behind the step labels, so arrow keys move between steps
- Itinerary: native `<details>` summaries, which are keyboard- and screen-reader-operable without ARIA
- Meaningful `alt` text; decorative images `aria-hidden="true"`
- `prefers-reduced-motion` respected, including the scroll-driven reveals
- Heading hierarchy `h1` → `h2` → `h3` (no skipped levels)

## Verification

There is no build or test suite. Verify by hand:

1. Open `index.html` or serve with `python3 -m http.server 8899`.
2. Check at 360 / 768 / 1024 / 1440 px widths.
3. Tab through the page: header links, hero buttons, the three bake steps, the carousel, each product modal's close and inquire links.
4. Toggle `prefers-reduced-motion` in DevTools and confirm the artifact plates are still visible and still switch steps.
5. Confirm no console errors and no broken images.

## License

MIT — see [LICENSE](LICENSE) if present. Otherwise, all rights reserved by Zm's Manna Bakeshop.

## Contact

- **Address:** P-2 Lumbo, Valencia City, Bukidnon
- **Phone:** see contact section of the site
- **Website:** single-page site (this repo)

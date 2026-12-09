# Petals &amp; Purpose — Brand Guide

The living brand guide for **Petals &amp; Purpose**, a nonprofit floral studio in Waukesha, Wisconsin.
Handcrafted, one-of-a-kind arrangements. Every bit of our profit goes to purpose.

**Live site:** https://a-devine.github.io/Petals_Brand_Guide/

This is a clean, self-contained static site. There is no build step and no framework — just
HTML, CSS, and a few lines of vanilla JavaScript. Fonts load from Google Fonts; every logo and
specimen lives as a real file in `brand/`.

## Structure

```
.
├── index.html          # the brand guide (single page, ~46 KB)
├── .nojekyll           # tells GitHub Pages to serve files as-is
└── brand/              # downloadable assets
    ├── logo-primary.svg / .png            # full stacked lockup, Petal Pink, transparent
    ├── logo-primary-transparent.svg       # same file, named for the download link
    ├── logo-reverse.svg / .png            # stacked lockup in Linen Cream, for dark grounds
    ├── logo-icon.svg / .png               # flower mark only
    ├── logo-horizontal.svg / .png         # flower, rule, wordmark and descriptor line
    ├── favicon.png                        # 180px square icon, pink on cream
    ├── petals-and-purpose-logo-kit.zip    # the complete kit as one download
    ├── kit/                               # the complete kit, unzipped (see kit/README.md)
    │   ├── svg/                           # 19 vector files
    │   ├── png/                           # 22 raster exports at fixed sizes
    │   └── favicon.ico
    ├── palette.svg / .png                 # six-tone color reference
    ├── typography.svg / .png              # Cinzel · Cormorant · Inter specimen
    └── brand-guide.pdf                    # printable two-page summary
```

## Brand at a glance

**Fonts** (all free via Google Fonts): Cinzel (display), Cormorant Garamond Italic (kicker /
pull quotes), Inter (body / UI).

**Palette**

| Role | Name | Hex |
|------|------|-----|
| Primary | Petal Pink | `#DBA5A8` |
| Canvas | Linen Cream | `#FCF8EC` |
| Depth | Mauve Rose | `#C68A8E` |
| Ink | Warm Charcoal | `#3A2A2A` |
| Natural accent | Stem Sage | `#B5C2A5` |
| Rare accent | Antique Gold | `#C9A96E` |

## Deploying

This repo is served by GitHub Pages from the `main` branch root.

1. Commit `index.html`, `.nojekyll`, and the `brand/` folder to the repo root.
2. In **Settings → Pages**, confirm the source is `main` / root.
3. Wait a minute or two for the build, then load the live URL.

To preview locally, run any static server from the repo root, e.g. `python3 -m http.server`,
then open `http://localhost:8000`.

## Notes

- The logo files were redrawn in December 2026 from the original stacked logo, keeping its
  design and line weight. In the original, the flower and the cartouche were one fused outline
  and the lettering was live text, so the flower could not be used alone and the name changed
  typeface wherever Cinzel was not installed. Now the flower, the cartouche and the lettering
  are separate shapes and all lettering is outlined: no fonts, embedded images or external
  references, so the files render the same everywhere.
- The top-level `brand/logo-*` files keep their old names so existing links still work. They
  are copies of files in `brand/kit/`, which is the master set.
- The stacked, mark and icon files include one cap-height of clear space. Do not crop them.
- `brand-guide.pdf` was made before the redraw and still shows the earlier drawing. The design
  is the same; regenerate it when the guide is next revised.
- The logo mark is Petal Pink. Do not recolor outside the palette. Minimum sizes and clear-space
  rules are in the guide (§ 01) and the PDF.

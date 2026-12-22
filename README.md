# Jawhar Mstafa — Personal Links Page

**جەوهەر مستەفا** · A bilingual (Kurdish Sorani / English) personal links page: every platform and contact channel in one place.

The site ships **five fully independent designs** in a single file, switchable at runtime:

| # | Design | Style |
|---|--------|-------|
| 1 | Kurdish Heritage | Editorial, warm, cultural motifs |
| 2 | Motion Showreel | Animated, outline type, motion-first |
| 3 | Swiss Brutalist | Grid-driven, stark type contrast |
| 4 | J Keyboard Product | App-style showcase for J Keyboard |
| 5 | Refined Glass | Glassmorphism, soft gradients (default) |

## Highlights

- **Single file** — everything lives in `index.html`: markup, styles, and behavior. No build step, no framework, no dependencies.
- **Design picker** — shown on every load; reopen it anytime with the floating button.
- **RTL-first** — built for Kurdish Sorani (`lang="ckb"`, `dir="rtl"`), with English mixed in.
- **Responsive & accessible** — mobile-first layout, semantic landmarks, `aria` labels, and keyboard-friendly controls.
- **Zero external assets** except Google Fonts (Noto Sans/Naskh Arabic, Inter, Space Grotesk, Space Mono) and inline SVG/data-URI images.

## Run locally

Just open the file:

```bash
start index.html        # Windows
```

Or serve it over HTTP (recommended for consistent font loading):

```bash
npx serve .
# or
python -m http.server
```

## Deploy

The repo is a plain static site, so **GitHub Pages** works out of the box:

1. Push to `main`.
2. In the repository settings → *Pages*, choose **Deploy from a branch** → `main` → `/ (root)`.
3. The page is served from `index.html` at the repo's Pages URL.

## Project structure

```
index.html   # the entire site (5 designs + picker)
README.md
```

## Notes

- The J Keyboard store buttons are placeholders until real app URLs are added (marked with a `TODO` in `index.html`).

---

Made with care for Jawhar Mstafa. · بۆ جەوهەر مستەفا دروستکراوە.

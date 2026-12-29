# 8auth brand assets

## The idea

The big 8 is the lock and the small solid 8 inside it is the key. **8auth. The lock and
the key.** The small 8 is the big one at 32% with its holes filled, centred in the lower
ring.

## Marks

| File | Use |
|---|---|
| `marks/8auth-logo.svg` | The default. One file for every size, light and dark. |
| `marks/8auth-glyph-phosphor.svg` | Fixed phosphor green, for dark grounds only. |
| `marks/8auth-glyph-ink.svg` | Fixed ink, for phosphor or paper grounds. |
| `marks/8auth-glyph-paper.svg` | Knockout on photography or dense colour. |
| `marks/8auth-appicon-dark.svg` | App icon, primary. |
| `marks/8auth-appicon-phosphor.svg` | App icon, inverse. |
| `marks/8auth-cell-glyph.svg` | Squared variant for mono-type contexts and stickers. |
| `marks/8auth-favicon.svg` | The favicon: the round mark with the small 8 in ink on a phosphor tile, larger than in the app icon so it reads at 16 px. The same in light and dark. |

### One mark, any size, any theme

Each glyph file has a square canvas with the artwork centred and touching the top and
bottom, so it drops into any square slot and keeps its proportions.

```html
<img src="brand/marks/8auth-logo.svg" height="48" alt="8auth">

<link rel="stylesheet" href="brand/8auth-logo.css">
<span class="logo-8auth-box" style="--8-logo-size: 48px" role="img" aria-label="8auth"></span>
```

- **As an image** it is `#0F5C42` in light mode and `#6EE7A0` in dark mode. It follows
  the page's `color-scheme`, which `8auth-tokens.css` sets from `data-theme`, and
  otherwise the reader's system setting.
- **As a mask** (`.logo-8auth-box`) or **inline**, it follows `--8-phosphor`.
- `--8-logo` overrides the colour for those two, for example `--8-logo: currentColor`.
- As an image or a mask under 24 px high, the small 8 turns into a short line on its own, so the
  lower ring is never empty.
- The app icons take `--8-icon-ground` and `--8-icon-mark` when inline.
- A mask needs the page to come from a web server. Browsers block it on `file://`.

Measured contrast: 7.07:1 for the light-mode green on paper and 12.91:1 for phosphor
on void.

### PNG, for places that don't take SVG

A PNG can't adapt, so pick by background. All are square and transparent, at 512 and
1024 px, in `png/`.

| File | Use | Contrast |
|---|---|---|
| `8auth-logo-light-*.png` | Light backgrounds | 7.07:1 on paper |
| `8auth-logo-dark-*.png` | Dark backgrounds | 12.91:1 on void |
| `8auth-logo-any-*.png` | Unknown background, such as email or chat | 4.05:1 on void, 4.35:1 on paper |

Minimum size: 24 px for the aperture glyph, 16 px for the cell glyph. The logo goes
down to 16 px with its line, and the favicon with its tile.
Clear space: the app-icon container is the clear space; standalone, keep one
ring-weight (40/512 of the mark height) clear on all sides.

Never: gradients, glow, bevel, scanlines, added shields or keys, per-product
recolouring, redrawn counters, a moved, resized or hollowed-out small 8.

## Wordmark

The 8 is always typeset. The mark never stands in for the character, because it is
narrower and lighter than a Mono 600 figure.

- **Mark present:** wordmark is all paper. Two greens across a small gap fight.
- **Mark absent:** green 8, paper "auth". This is the type-only lockup, for email
  signatures, slide and docs footers, and other places that are mostly text.
- **Never** a green 8 inside a sentence, or in nav beside the mark.

## Colour and type

Import `8auth-tokens.css` and use the variables. `8auth-tokens.json` is the same
set for non-CSS consumers. Fonts are IBM Plex Mono and IBM Plex Sans (SIL OFL), and
the files are in `assets/fonts/`. Mono leads: display, headings, labels, and code. Sans is for
running text only.

Text is never darker than `#9BA1A7` on a dark ground. `--8-dim` is for lines and borders.

## CLI output

Four glyphs only: `✓` verified, `✗` refused, `!` attention, `‣` narration.
Mask secret values by default; revealing requires an explicit flag. A refusal
says what was refused, and never gives away a path the reader may not see. Honour `NO_COLOR` and non-TTY output. No ASCII
banners, no emoji, no spinner past 2 s without a message.

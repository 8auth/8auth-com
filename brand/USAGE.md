# 8auth brand assets

## Marks

| File | Use |
|---|---|
| `marks/8auth-glyph-current.svg` | Preferred for code — inherits `currentColor`. |
| `marks/8auth-glyph-phosphor.svg` | Amber on dark grounds. |
| `marks/8auth-glyph-ink.svg` | On amber or paper grounds. |
| `marks/8auth-glyph-paper.svg` | Knockout on photography or dense colour. |
| `marks/8auth-appicon-dark.svg` | App icon, primary. |
| `marks/8auth-appicon-phosphor.svg` | App icon, inverse. |
| `marks/8auth-cell-glyph.svg` | Squared variant for mono-type contexts and stickers. |
| `marks/8auth-favicon-16.svg` | 16 px favicon — keyhole removed on purpose. |

Minimum size: 24 px for the aperture glyph, 16 px for the cell glyph.
Clear space: the app-icon container is the clear space; standalone, keep one
ring-weight (40/512 of the mark height) clear on all sides.

Never: gradients, glow, bevel, scanlines, added shields or keys, per-product
recolouring, redrawn counters, a nudged keyhole.

## Wordmark

The 8 is always typeset — the mark is never substituted for the character (it is
narrower and lighter than a Mono 600 figure because it also has to work at 24 px).

- **Mark present:** wordmark is all paper. Two greens across a small gap fight.
- **Mark absent:** green 8, paper "auth" — the type-only lockup, for email
  signatures, slide and docs footers, and plain-text-adjacent contexts.
- **Never** a green 8 inside a sentence, or in nav beside the mark.

## Colour and type

Import `8auth-tokens.css` and use the variables. `8auth-tokens.json` is the same
set for non-CSS consumers. Fonts are IBM Plex Mono and IBM Plex Sans (SIL OFL,
self-hostable). Mono leads: display, headings, labels, and code. Sans is for
running text only.

## CLI output

Four glyphs only — `✓` verified, `✗` refused, `!` attention, `‣` narration.
Mask secret values by default; revealing requires an explicit flag. Every refusal
names the policy that refused it. Honour `NO_COLOR` and non-TTY output. No ASCII
banners, no emoji, no spinner past 2 s without a message.

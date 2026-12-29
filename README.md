# 8auth.com

This is the source of the 8auth site and the home of the 8auth brand system v1.0, the terminal-native identity for 8auth and its foundation product, 8auth / secrets. It's plain static files with no build step, laid out so GitHub Pages can serve it from the repository root.

## Pages

| Path | What it is |
|---|---|
| `index.html` | Landing page for 8auth / secrets: command-first hero, the boundary, CI-gated budgets, the OpenBao comparison and its falsification clause, adapters, rotation. |
| `brand/index.html` | The brand system: rationale, mark options and construction, colour, two type pairings, CLI visual language, icon set, architecture, voice and claims guardrails, tokens, applications. |
| `docs/index.html` | Documentation page template: quickstart, callouts, terminal blocks, exit-code table, sidebar and footer nav. |

The three pages share `assets/support.js`, which renders them in the browser. Every link between them is relative, so the site works the same from a custom domain, from a project path, or opened straight from disk.

## Brand assets

| Path | What it is |
|---|---|
| `brand/8auth-tokens.css` | Design tokens as CSS custom properties, dark-first with a documented light inversion. |
| `brand/8auth-tokens.json` | The same tokens for non-CSS consumers, plus mark construction figures and the CLI glyph set. |
| `brand/marks/` | Mark suite: one scalable light and dark mark (`8auth-logo.svg`), fixed glyphs in phosphor, ink and paper, app icon (primary and inverse), squared cell glyph, 16 px favicon. |
| `brand/png/` | The logo as PNG for light, dark and unknown backgrounds, 512 and 1024 px. |
| `brand/USAGE.md` | Short asset-usage rules for contributors. |
| `templates/product-README.md` | README for the 8auth / secrets product repository, ready to drop in. |

## The system in one page

- **Ground** near-black `#08090A`, panels `#0C0E11`, hairlines at 9% paper.
- **One accent**, phosphor green `#6EE7A0`, 12.5:1 on the ground. No second brand hue, no gradients anywhere, ever.
- **Type** IBM Plex Mono leads (display, headings, labels, code); IBM Plex Sans for running text only. Both SIL OFL, self-hostable.
- **Mark** four circles, one 40/512 ring weight, two exact tangencies (R₁+r₂ = r₁+R₂ = 160) so both counters stay perfect circles. Minimum 24 px; below that use the cell glyph without the small 8. A small solid 8 at 32% scale sits in the lower ring as the key.
- **Wordmark** the 8 is always typeset. All paper when the mark is beside it; green 8 with paper "auth" when the mark is absent. Never a green 8 mid-sentence.
- **Dim tone** `#6A7076` is for terminal narration at 13 px+ only. Anything actionable or navigational is `#9BA1A7` or brighter at any size.

## Decisions still open

1. Mark: Option A (aperture) as primary with B (cell) for small and mono contexts, or B promoted.
2. Type: Pairing A (Plex duo, recommended) or Pairing B (Space Grotesk + JetBrains Mono).
3. Whether phosphor green clears internal review, and whether the green-8 type-only lockup is used at all. Every page carries an accent tweak so alternatives can be viewed live before deciding.

## Status

Pre-1.0. Capability language throughout is drawn from the published specification and its CI gates; performance figures are engineering budgets with published measurement conditions, not category claims. Binary names `8sm`, `8smd`, `8sm-agent` and all product names still need repository, package, domain, and trademark clearance.

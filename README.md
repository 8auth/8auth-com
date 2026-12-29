# 8auth.com

This is the source of https://8auth.com and the home of the 8auth brand. It's plain HTML and CSS with no build step and no script, and no page loads anything from another site.

8auth Secrets is in development. There's no release yet, so don't use it for real secrets. The pages say what we plan to build, and they call a goal a goal.

## Pages

| Path | What it is |
|---|---|
| `index.html` | The landing page: planned commands, what it won't do, goals, planned compatibility. |
| `docs/index.html` | The planned quickstart. |
| `brand/index.html` | The brand: mark, colour, type, command-line style, icons, naming, voice, tokens. |
| `404.html` | The page for an address that doesn't exist. It carries its own styles, because it can show up at any depth. |

Links between pages are relative and name the file, so the site also works when you open it straight from disk.

## Files

| Path | What it is |
|---|---|
| `assets/site.css` | The styles the pages share. |
| `assets/fonts/` | IBM Plex Mono and IBM Plex Sans, unchanged, with their licences (SIL OFL 1.1). |
| `brand/8auth-tokens.css`, `brand/8auth-tokens.json` | The design tokens. |
| `brand/marks/` | The mark as SVG: logo, glyphs, app icons, cell glyph, favicon. |
| `brand/png/` | The logo as PNG, the small icons and the social preview. |
| `brand/USAGE.md` | Short rules for using the files. |
| `CNAME` | The address the site is served from. |

## The brand on one page

- **Ground** is near-black `#08090A`, with panels in `#0C0E11`.
- **One accent**, phosphor green `#6EE7A0`. No second brand colour and no gradients.
- **Type** is IBM Plex Mono for headings, labels and code, and IBM Plex Sans for running text.
- **Mark**: four circles with one ring weight, and a small solid 8 in the lower ring as the key. Under 24 px a short line stands in for the small 8, so the lower ring is never empty. The favicon is the mark in ink on a phosphor tile. The cell glyph is for next to monospace type.
- **Wordmark**: the 8 is always typeset. It's all paper beside the mark, and it has a green 8 when the mark isn't there.
- **Quiet text** is `#9BA1A7` or brighter. `#6A7076` is for lines and borders only.

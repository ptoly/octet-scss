# Recipe: web font flicker (FOUT) without the layout shift

A web font arrives after the page's first paint. Until then the browser shows the native font in the stack. When the web font lands, it swaps in. That's the flicker, or FOUT (flash of unstyled text). The swap itself is quick. The real damage is that every line changes width and height, and the page jumps. This recipe stops the jump in two moves: load the font CSS as early as possible, and give the browser a local fallback sized to match the web font, so the swap barely moves anything.

Octet's part is small. Since 0.5.1, `$font-family-sans` and `$font-family-serif` can be set at import, so the fallback goes into the same stacks every Octet module reads.

This recipe comes from the author's portfolio (Gatsby 5, Adobe Fonts, Octet 0.5.1).

## Should you do this?

**Do it if** your site uses a web font for body text. That's where the jump shows most: paragraphs reflow, and anything below them moves.

**Skip it if** you use system fonts only, or self-host fonts with `font-display: optional` and accept that a first visit may never show them.

**Costs to know about**

- **Measuring takes a few minutes per font.** The numbers belong to one web font paired with one local font. A new font, a new weight for body text, or a changed font kit means measuring again.
- **The font CSS blocks rendering.** Loading it in the `<head>` as a normal stylesheet is what makes it early. It's one small file, but the page waits for it.
- **The fallback is only as good as its local font.** Arial and Georgia are on Macs and Windows PCs, not on most Android phones or Linux. List a second local font for those, or accept a small jump there.
- **Safari only goes halfway.** Safari, on Mac and iPhone, applies `size-adjust` but not the three overrides. Lines keep their width there, but their height can still change, so the page may jump up or down a little. See Gotchas.

## Rules

1. **Load the font CSS in the HTML `<head>`, not from JavaScript.** A font loader that injects the CSS after the page has hydrated guarantees a paint in the fallback first. Add `preconnect` for each font host.
2. **Measure, don't guess.** `size-adjust` and the three overrides come from the font files. A guessed value can make the jump worse than none.
3. **Measure the weight your body text uses.** Headings jump too, but body text is where reflow moves the page.
4. **Put the fallback between the web font and the generic family.** `omnes-pro, omnes-fallback, sans-serif`, never after the generic.
5. **Set the stacks at import, once.** `@use "octet-scss/abstracts" with ($font-family-sans: …)`. Everything that reads the variables, including `base/document`'s `body` font, follows.
6. **Keep the `@font-face` rules in your theme's typography partial,** with a comment saying where the numbers came from and when to measure again.

## What you end up with

- **Text that stays put.** The first paint uses the local font at the web font's size and line height, so when the web font arrives, lines keep their breaks and the page doesn't jump. In Safari, widths match but line heights may not.
- **Fonts that arrive sooner.** The browser finds the font CSS in the first HTML response, instead of after the JavaScript has run.
- **One place to change.** The stacks live in your Octet import; the fallback faces live in your typography partial.

## Setup

These steps assume a project already on Octet 0.5.1 or later, with a theme copied from `starter-theme/`.

### Step 1. Load the font CSS in the `<head>`

Plain HTML or Vite: in `index.html`, before your own stylesheet.

```html
<link rel="preconnect" href="https://use.typekit.net" crossorigin>
<link rel="preconnect" href="https://p.typekit.net" crossorigin>
<link rel="stylesheet" href="https://use.typekit.net/YOUR-KIT.css">
```

Adobe Fonts kits `@import` from `p.typekit.net`, hence the second preconnect. For Google Fonts, preconnect to `fonts.googleapis.com` and `fonts.gstatic.com`.

Gatsby: the same tags from `gatsby-ssr.js`, so they're in the static HTML.

```js
export const onRenderBody = ({ setHeadComponents }) => {
  setHeadComponents([
    <link key="fonts-preconnect" rel="preconnect" href="https://use.typekit.net" crossOrigin="anonymous" />,
    <link key="fonts-p-preconnect" rel="preconnect" href="https://p.typekit.net" crossOrigin="anonymous" />,
    <link key="fonts-css" rel="stylesheet" href="https://use.typekit.net/YOUR-KIT.css" />,
  ]);
};
```

If you use a font-loader plugin, remove it.

### Step 2. Measure the fallback

You need two font files: the web font in your body weight, and the local font you'll fall back to. For a hosted kit, download the font file the kit's CSS points to; for the local font, macOS keeps Arial and Georgia in `/System/Library/Fonts/Supplemental/`.

Install fontTools (and brotli, which reads `.woff2`):

```sh
python3 -m venv .venv
.venv/bin/pip install fonttools brotli
```

Save this as `measure_fallback.py`:

```python
"""Measure @font-face overrides that make a local fallback font take up the
same space as a web font, so text doesn't jump when the web font arrives.

Usage: python3 measure_fallback.py WEB_FONT_FILE FALLBACK_FONT_FILE
Font files: .woff2, .woff, .ttf or .otf (woff2 needs the brotli package).
"""
import sys
from fontTools.ttLib import TTFont

# A sentence with a typical letter mix. Change it to text from your own site.
SAMPLE = "The quick brown fox jumps over the lazy dog, then reads the whole page twice."


def average_width(font):
    """Average advance width of the sample's characters, in em."""
    cmap = font.getBestCmap()
    hmtx = font["hmtx"]
    upm = font["head"].unitsPerEm
    widths = [hmtx[cmap[ord(c)]][0] for c in SAMPLE if ord(c) in cmap]
    return sum(widths) / len(widths) / upm


def main(web_path, fallback_path):
    web, fallback = TTFont(web_path), TTFont(fallback_path)
    size_adjust = average_width(web) / average_width(fallback)
    upm = web["head"].unitsPerEm
    hhea = web["hhea"]
    # The web font's own vertical metrics, given to the fallback. Divided by
    # size-adjust because the browser applies size-adjust to them too.
    ascent = hhea.ascent / upm / size_adjust
    descent = abs(hhea.descent) / upm / size_adjust
    line_gap = hhea.lineGap / upm / size_adjust
    print(f"  size-adjust: {size_adjust:.2%};")
    print(f"  ascent-override: {ascent:.2%};")
    print(f"  descent-override: {descent:.2%};")
    print(f"  line-gap-override: {line_gap:.2%};")


if __name__ == "__main__":
    if len(sys.argv) != 3:
        sys.exit(__doc__)
    main(sys.argv[1], sys.argv[2])
```

Run it:

```sh
.venv/bin/python measure_fallback.py web-font.woff2 /System/Library/Fonts/Supplemental/Arial.ttf
```

It prints the four lines for the `@font-face` rule in the next step. A quick check that it's working: measure a font against itself, and `size-adjust` comes out at 100%.

### Step 3. Add the fallback faces to your typography partial

In your theme's `_typography.scss`, one `@font-face` per web font. The family name is yours to choose; `local()` lists the local fonts to try, in order.

```scss
// Fallback fonts sized to match the web fonts. Text paints in these until the
// web fonts arrive; the overrides make each take up the same space, so lines
// don't reflow on the swap. Measured with measure_fallback.py (octet-scss
// docs/humans/recipes/web-fonts.md): body weight vs Arial / Georgia.
// Re-measure if the fonts change.
@font-face {
  font-family: body-fallback;
  src: local("Arial"), local("ArialMT"), local("Helvetica Neue"), local("Helvetica");
  size-adjust: 93.42%;
  ascent-override: 107.16%;
  descent-override: 24.41%;
  line-gap-override: 0%;
}
```

These rules output nothing visible on their own: they only define a font the stacks can use.

### Step 4. Put the fallbacks in the stacks

Where you import Octet:

```scss
@use "octet-scss/abstracts" as * with (
  $font-family-sans: (your-web-font, body-fallback, sans-serif),
  $font-family-serif: (your-serif-font, serif-fallback, serif)
);
```

Use the family names from the web font's CSS and from your `@font-face` rules.

### Step 5. Check it

Open the page with the network throttled (DevTools, "Slow 4G") and a cold cache, and watch a paragraph as the web font arrives. Lines should keep their breaks. Check in Chrome or Firefox first: Safari applies only `size-adjust`, so a small vertical jump there is expected. If lines move anywhere else, see Troubleshooting.

## Worked example

The author's portfolio uses Adobe Fonts' Omnes Pro for body text and Gelica for display type. Measured as above, Omnes Pro 500 against Arial and Gelica 400 against Georgia:

| Fallback | Local font | `size-adjust` | `ascent-override` | `descent-override` | `line-gap-override` |
| --- | --- | --- | --- | --- | --- |
| `omnes-fallback` | Arial, Helvetica Neue | 93.42% | 107.16% | 24.41% | 0% |
| `gelica-fallback` | Georgia | 103.62% | 90.04% | 23.84% | 0% |

Its stacks: `$font-family-sans: (omnes-pro, omnes-fallback, sans-serif)` and `$font-family-serif: (gelica, gelica-fallback, serif)`.

These numbers fit those fonts only. Measure your own.

## Gotchas

### The numbers belong to one pair of fonts

Change the web font, the body weight, or the local font, and the numbers are wrong. Say so in the comment above the `@font-face` rules.

### Not every browser applies the overrides

`size-adjust` and the override descriptors are newer CSS. Chrome, Edge and Firefox apply all four. Safari, on Mac and iPhone, applies `size-adjust` but not `ascent-override`, `descent-override` or `line-gap-override` (as of Safari 27, December 2026). Nearly every iPhone browser runs on Safari's engine, so this covers most of iOS.

In Safari, lines keep their width and their breaks, but each line can change height when the web font arrives, so the page may still jump vertically. It's a smaller jump than with no fallback at all. Where a descriptor isn't applied, the fallback still renders. Check current support on caniuse.com before you promise anyone zero movement.

### The local font may not be there

A `local()` font the device doesn't have is skipped, and the browser moves on to the generic family, unadjusted. List a second local font that fits where you can.

## Troubleshooting

**Text still jumps.** Check that the fallback family sits between the web font and the generic in the stack, and that its name matches the `@font-face` rule exactly. Then check the font CSS loads from the `<head>` and not from JavaScript.

**Lines keep their width but the page jumps vertically.** The overrides are off, or the browser ignores them (Safari does; see Gotchas). Measure the web font's file, not the local font's, for the ascent and descent.

**The script fails on a `.woff2` file.** Install brotli in the same environment as fontTools.

## Status

Used in the author's portfolio (Gatsby 5, Adobe Fonts, Octet 0.5.1). There, a hard reload in Chrome with the cache cleared shows virtually no flicker or jump. The measuring script was checked against macOS system fonts: Arial measured against itself gives a 100% `size-adjust` and Arial's own vertical metrics. Google Fonts and self-hosted fonts follow the same steps but haven't been tried with this recipe.

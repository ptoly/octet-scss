# Recipe: See the grid

Rhythm is easy to break and hard to see. A box 1px too tall looks fine on its own. Everything after it is 1px off, and the page feels a little wrong without saying why.

The baseline overlay makes it visible. Add `?grid` to a page's URL in development, and Octet draws a line every 8px over the whole page. A block that's on the grid has its top edge on a line. A block that isn't sits between two.

This recipe sets it up so `?grid` works in development and never ships to production, then shows what to look for.

## Should you do this?

**Do it if** you're building on Octet and want to check your work by eye. It takes about ten minutes, once per project.

**Skip it if** you only use Octet's tokens and don't care whether blocks land on the grid.

**Costs to know about**

- **It's one more file to keep out of production.** Step 3 checks that it stays out.
- **It's drawn above everything.** It doesn't catch clicks, but it can make small text harder to read. Turn it off by removing `?grid`.

## Step 1. A development-only stylesheet

Create `styles/dev.scss`, separate from your main stylesheet:

```scss
// styles/dev.scss: development only. Never @use this from your main stylesheet.
@use "octet-scss/abstracts" as *;

@include baseline-overlay;
```

That draws a line every 8px. The options:

```scss
@include baseline-overlay;                          // a line every $grid-base (8px)
@include baseline-overlay(24px);                    // every 24px, one line of body copy
@include baseline-overlay($offset: 4px);            // lines moved down 4px
@include baseline-overlay($style: bands);           // alternating 8px bands, easier to read
@include baseline-overlay($color: rgb(0 160 255 / 0.5));  // blue, for a green design
```

The full signature is `baseline-overlay($step: $grid-base, $color: null, $offset: 0px, $class: "show-grid", $style: lines)`.

- **`$step`**: the distance between lines. Lines sit at multiples of `$step` from the top of the page.
- **`$color`**: green by default, lighter for bands.
- **`$offset`**: moves every line down. Use it when your content starts below something that isn't on the grid.
- **`$class`**: the class on `<html>` that turns the overlay on.
- **`$style`**: `lines`, or `bands` for alternating bands `$step` tall. A block that's on the grid starts and ends on a band edge, which is easier to spot than a thin line, and reads better on video.

If your project configures Octet with `@use "octet-scss/abstracts" with (…)`, `@use` your own config file here instead, so `$grid-base` matches.

The mixin emits nothing until you include it, so your main stylesheet never carries it.

## Step 2. Load it in development only

With Vite, add this to your entry script (`main.js` or `main.ts`):

```js
if (import.meta.env.DEV && new URLSearchParams(location.search).has('grid')) {
  import('./styles/dev.scss');
  const html = document.documentElement;
  const on = () => html.classList.contains('show-grid') || html.classList.add('show-grid');
  on();
  new MutationObserver(on).observe(html, { attributeFilter: ['class'] });
}
```

`import.meta.env.DEV` is `false` in a production build, so Vite drops the whole block, and `dev.scss` with it. In development, `?grid` loads the stylesheet and adds the class.

The `MutationObserver` keeps the class on. Anything that rewrites `<html>`'s `className` would otherwise remove it: a menu toggle that sets `html.className = 'is-locked'`, or a framework that renders the `<html>` element's classes. When the class is already there, `on` does nothing, so it doesn't loop.

**Other build tools.** The idea is the same: load `dev.scss` and add the class only behind your tool's development flag. Without a bundler, compile `dev.scss` to its own CSS file and have your dev server or template add it, with a plain `<script>` holding the class code. Production HTML must include neither.

## Step 3. Check it isn't in the build

Build for production, then search the output for the class:

```bash
npm run build
grep -rl "show-grid" dist/
```

No output means the overlay isn't in your build. If a file is listed, something imports `dev.scss` outside the development check, or your main stylesheet includes `baseline-overlay`. Use your build's output folder if it isn't `dist/`, and your class name if you changed `$class`. If your app prerenders pages or builds for SSR, search that output too.

## Step 4. Read it

Open any page in development with `?grid` added: `http://localhost:5173/?grid`, or `/about?grid`.

- **On the grid:** a block's top edge sits on a line. In DevTools, its height is a multiple of `$grid-base`.
- **Off the grid:** the edge sits between lines, and so does everything after it. Scroll up to the first block that's off. The problem is in that block or the one above it.

Text sits inside its line box, not on a line. A 16px word in a 24px line has 4px of space above and below it, so the letters float between lines while the box is on the grid. Check the box's edge, not the letters.

## What usually knocks a page off

Most drift comes from five places. Each has its fix:

| What you see | Usually | Fix |
| --- | --- | --- |
| Everything after a bordered box is 1 or 2px off | A border on a box with no fixed height | [`grid-border`](grid-borders.md) |
| Everything after an image is off by 0 to 7px | The image's height comes from its shape | [`grid-media`](grid-media.md) |
| One line of a paragraph is a pixel taller | Smaller text inside the line | [The conventions](../../ai/conventions.md#vertical-rhythm-the-two-part-rule), trap 1 |
| A stack of links drifts 4px every other row | 44px tap targets | 48px targets, in [the conventions](../../ai/conventions.md#vertical-rhythm-the-two-part-rule) |
| A block is off at one screen width only | A hand-written media query | `scaled-spacing()` and `from()` |

[Vertical rhythm: the two-part rule](../vertical-rhythm.md) explains why each one moves the page.

## Status

The development-only loader in step 2 was tested with Octet 0.6.1 and Vite 8.3.5: `?grid` showed the overlay in development. The step 3 check was run on a real app (a Vite 8.3.5 + React site with Dart Sass 1.106.1, on Octet 0.6.1) that follows steps 1 and 2 exactly: `grep -rl "show-grid"` over the client build and the SSR prerender output found nothing, and the build had no chunk for `dev.scss`. `$style: bands` shipped in 0.7.0 and was checked in Chrome. The author's portfolio (Gatsby 5) uses the same overlay with its own development-only loader.

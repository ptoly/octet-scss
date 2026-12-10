# Recipe: Keeping borders on the grid

Octet sizes things in steps of `$grid-base` (8px), so a block's top and bottom land on the baseline. A border breaks that. A box with 16px of padding and a 1px border is 2px taller than the same box without one, and everything after it moves down 2px. Two bordered cards in a column put the third block 4px off the grid.

This recipe shows how to find the boxes that drift, gives two fixes, and shows how to see the grid so you can check them. The rule itself, including which fix goes on which box, is in [the conventions](../../ai/conventions.md#3-spacing) under "Borders stay on the grid". This recipe explains why, and how.

Built and tested in Chrome on the pre-release code for Octet 0.6.0, the version that added `grid-border` and `baseline-overlay`.

## The problem, measured

Three boxes in a column, each with 16px padding, a 24px line of text, and a 16px margin below. Positions are measured from the top of the first box:

| Boxes | Height of each | Where the third box starts |
| --- | --- | --- |
| `border: 1px solid` | 58px | 148px, 4px off the grid |
| `grid-border(all, …)` | 56px | 144px, on the grid |
| `outline` + `outline-offset: -1px` | 56px | 144px, on the grid |

Each plain border adds 2px to its box, and every block after it carries the extra.

## Find the boxes

Wiring up the overlay doesn't fix anything. You have to find the borders first. Search your stylesheets for the declarations that add height:

```bash
grep -rnE "border(-top|-bottom|-block(-start|-end)?|-width)?\s*:" src --include=*.scss --include=*.css
```

Use your own source folder if it isn't `src/`. Borders set by your own mixins, in inline styles, or by a component library won't show up here, so check those by hand.

For each match, decide:

- **Skip it** if it's `border: 0`, `border: none`, or the box has a fixed `height` or `block-size` (see "A fixed height doesn't need it" below).
- **Skip it** if the element is inline, such as a link or a `span` with an underline border. Borders on inline boxes don't change the line's height.
- **Skip it** if it's a left or right border only. Those don't move the baseline. Convert them anyway if you want the box to keep its width.
- **Convert it** if the box's height comes from its content. Use `grid-border` if the box can take focus (Fix 1), or the inset outline if it can't (Fix 2).

Then check each converted box with the overlay (see "Checking it" below). With `?grid` on, measure the box in DevTools: its height should be a multiple of `$grid-base`.

## Fix 1: `grid-border` (any box)

`grid-border` sets the border and takes its width back out of the padding on the same sides, so the box keeps its on-grid size:

```scss
@use "octet-scss/abstracts" as *;

.card {
  @include grid-border(all, $color: var(--border-default), $padding: gridx(2));
}
```

That emits a 1px border on all four sides and `padding: 15px` on each. The full signature:

```scss
@include grid-border($sides, $width: 1px, $style: solid, $color: currentColor, $padding: null);
```

- **`$sides`**: `top`, `bottom`, `block` (top and bottom), `left`, `right`, `inline` (left and right), or `all`. You can pass more than one: `grid-border(top left, …)`.
- **`$width`**: the border width, and the amount taken back out of the padding. It must be a length, such as `1px` or `2px`; anything else is a compile error.
- **`$style`**: any `border-style`: `solid`, `dashed`, `dotted`, and so on.
- **`$color`**: any color, usually a token such as `var(--border-default)`. The default, `currentColor`, matches the text.
- **`$padding`**: the padding the box would have *without* the border, written like the `padding` shorthand (one to four values). Sass can't read padding set somewhere else, so you pass it here. Pass the unbordered value, not the value minus the border: the mixin does the subtraction.

Only the bordered sides get padding. Include the mixin **after** any `padding` shorthand on the same rule. A shorthand that comes later resets all four sides and puts the border's width back on the box.

```scss
// All four sides: 1px border, padding 15px all round.
.card {
  @include grid-border(all, $color: var(--border-default), $padding: gridx(2));
}

// Top and bottom only: a divided row. padding-top and padding-bottom become
// 15px; left and right keep the 24px from the shorthand above it.
.row {
  padding: gridx(2) gridx(3);
  @include grid-border(block, $color: var(--border-default), $padding: gridx(2) gridx(3));
}

// Left and right only: a 2px dashed column rule. padding-left and
// padding-right become 22px; top and bottom stay 16px.
.aside {
  padding: gridx(2) gridx(3);
  @include grid-border(inline, 2px, dashed, var(--border-default), gridx(2) gridx(3));
}
```

Left and right borders don't move anything off the baseline. They're there so a box keeps its width, and its text keeps its measure, with or without a border.

### The warnings, and what to do about each

`grid-border` never writes negative padding. When it can't keep the box on the grid, it says so at compile time:

- **`no $padding given for the top side`** (or whichever side): you left out `$padding`, so the border adds to the box. Pass the box's unbordered padding as `$padding`. If the box really has no padding on that side and can't take focus, use the inset outline below. If it can take focus, give it padding of at least `$width` on that side.
- **`padding-top is 0px, less than the 1px border`**: the padding is too small to give the border back, so it's left as is and the box is off the grid on that side. Same fixes: more padding, or the inset outline on a box that can't take focus.

There's also a case with no warning. **If Sass can't compare the padding to the width,** such as `var(--pad)`, or a `rem()` value against a px border, it writes `calc(padding - width)` and can't check it. That's fine when you know the padding is at least the border width. If you're not sure, pass a px value instead.

Wrong types are errors, not warnings: a `$width` that isn't a length, an unknown side, or a `$padding` with more than four values stops the build.

Use `grid-border` on anything that can take focus: buttons, links, inputs, cards that are links. It's a real border, so the focus ring still works.

## Fix 2: an inset outline (boxes that can't take focus)

For a full border on a box nobody can focus, an outline drawn inside the edge takes up no space at all:

```scss
.panel {
  outline: 1px solid var(--border-default);
  outline-offset: -1px;
}
```

There's no padding to adjust, and it works with any padding, including padding that steps with `scaled-spacing`.

**Don't use it on anything focusable.** Octet's focus ring is also an outline: `:focus-visible { outline: 2px solid var(--focus-ring); outline-offset: 2px; }` in `base`. An element only has one outline, so the two fight, and whichever rule wins, you lose something:

- If your rule wins (same specificity, loaded later, which is the usual case), the focus ring never shows. In testing, a focused `<button>` with the rule above showed the 1px border color, not the ring. That's an accessibility failure.
- If the ring wins, the border disappears while the element has focus, and the ring sits 2px outside where the border was.

Outlines also only draw a full rectangle. For one side, use `grid-border`.

## Checking it: the baseline overlay

`baseline-overlay` draws a line every `$grid-base` across the whole page while `<html>` has the class `show-grid`. It's a development aid. Keep it out of your production CSS: it emits nothing until you include it, so include it only in a stylesheet that production never loads.

### Step 1. A development-only stylesheet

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

The full signature is `baseline-overlay($step: $grid-base, $color: null, $offset: 0px, $class: "show-grid", $style: lines)`. Lines sit at multiples of `$step` from the top of the page, and `$offset` moves them all down. With `$style: bands`, the page gets alternating bands `$step` tall instead: a block that's on the grid starts and ends on a band edge, which is easier to see than a thin line. The color defaults to green, lighter for bands. Use it when your content starts below something that isn't on the grid. `$class` changes the class that turns it on.

If your project configures Octet with `@use "octet-scss/abstracts" with (…)`, use your own config file here instead, so `$grid-base` matches.

### Step 2. Load it in development only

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

`import.meta.env.DEV` is `false` in a production build, so Vite drops the whole block, and `dev.scss` with it. In development, `?grid` in the URL loads the stylesheet and adds the class.

The `MutationObserver` keeps the class on. Anything that rewrites `<html>`'s `className` would otherwise remove it: a menu toggle that sets `html.className = 'is-locked'`, or a framework that renders the `<html>` element's classes. The observer watches the `class` attribute and adds `show-grid` back when it disappears. When the class is already there, `on` does nothing, so it doesn't loop.

Without Vite, compile `dev.scss` to its own CSS file and have your dev server or template add it to the page, along with a plain `<script>` tag holding the same class-adding code. Production HTML must not include either one.

### Step 3. Check it isn't in the build

Build for production, then search the output for the class:

```bash
npm run build
grep -rl "show-grid" dist/
```

No output means the overlay isn't in your build. If a file is listed, something imports `dev.scss` outside the `import.meta.env.DEV` check, or your main stylesheet includes `baseline-overlay`. Use your build's output folder if it isn't `dist/`, and the class name if you changed `$class`. If your app prerenders pages or builds for SSR, grep that output folder too, not just `dist/`.

### Step 4. Use it

Open any page in development with `?grid` added to the URL: `http://localhost:5173/?grid`, or `/about?grid`. Lines appear every 8px (or every `$step`).

With the overlay on, the top edge of a block that's on the grid sits on a line. After a plain 1px border, the next block's edge sits between lines; with either fix, it sits on one. The overlay is drawn above everything, but it doesn't catch clicks.

## Gotchas

### `--quiet` hides the warnings

`grid-border`'s warnings are Sass `@warn` messages. `sass --quiet` hides them, and so do build tools that silence Sass. Run without `--quiet` after adding borders.

### A fixed height doesn't need it

Octet's reset sets `box-sizing: border-box`, so a box with a fixed `height` already includes its border. An input or button at the shared control height from `_theme-layout.scss` stays that height with any border. Use `grid-border` on boxes whose height comes from their content.

### Padding that steps

`grid-border` takes one padding value. Where padding steps with `scaled-spacing`, use the inset outline if the box can't take focus. If it can, include `grid-border` inside each `from()` block with that breakpoint's padding.

## Status

Tested in Chrome before the 0.6.0 release, on the commit that added these mixins (the package version still read 0.5.1 then; the mixins shipped in 0.6.0 unchanged): plain borders, `grid-border` and the inset outline measured as in the table above, the focus-ring collision on a focused `<button>`, and the overlay toggled by `?grid`. The mixins' compile-time warnings and errors were checked with Dart Sass 1.108.

The development-only loader in step 2 was tested with Octet 0.6.1 and Vite 8.3.5: `?grid` showed the overlay in development. The step 3 check was run on a real app (a Vite 8.3.5 + React site with Dart Sass 1.106.1, on Octet 0.6.1) that follows steps 1 and 2 exactly: `grep -rl "show-grid"` over the client build and the SSR prerender output found nothing, and the build had no chunk for `dev.scss`.

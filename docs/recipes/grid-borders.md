# Recipe: Keeping borders on the grid

Octet sizes things in steps of `$grid-base` (8px), so a block's top and bottom land on the baseline. A border breaks that. A box with 16px of padding and a 1px border is 2px taller than the same box without one, and everything after it moves down 2px. Two bordered cards in a column put the third block 4px off the grid.

This recipe gives two fixes, and shows how to see the grid so you can check them.

Built and tested with Octet 0.5.1 in Chrome.

## The problem, measured

Three boxes in a column, each with 16px padding, a 24px line of text, and a 16px margin below:

| Boxes | Height of each | Where the third box starts |
| --- | --- | --- |
| `border: 1px solid` | 58px | 164px, 4px off the grid |
| `grid-border(all, …)` | 56px | 160px, on the grid |
| `outline` + `outline-offset: -1px` | 56px | 160px, on the grid |

Each plain border adds 2px to its box, and every block after it carries the extra.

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

- **`$sides`**: `top`, `bottom`, `block` (top and bottom), `left`, `right`, `inline` (left and right), or `all`.
- **`$padding`**: the padding the box would have *without* the border, written like the `padding` shorthand (one to four values). Sass can't read padding set somewhere else, so you pass it here. Only the bordered sides are written: `grid-border(block, $padding: gridx(2) gridx(3))` sets `padding-top` and `padding-bottom` to 15px and leaves left and right alone. Include it after any `padding` shorthand on the same rule, or the shorthand wins.

**If a side has no padding,** there's nothing to take the border back from. `grid-border` warns at compile time and leaves that side's padding alone. That happens when you leave out `$padding`, or when it's smaller than `$width`. It doesn't write negative padding.

**If Sass can't compare the padding to the width,** such as `var(--pad)` or a `rem()` value against a px border, it writes `calc(padding - width)` and can't check it.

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

`baseline-overlay` draws a line every `$grid-base` across the whole page while `<html>` has the class `show-grid`. It emits nothing until you include it, so keep it in a development-only stylesheet, or behind a flag in your build:

```scss
@use "octet-scss/abstracts" as *;

@include baseline-overlay;            // a line every 8px
// @include baseline-overlay(24px);   // or every 24px, one line of body copy
```

Options: `baseline-overlay($step: $grid-base, $color: rgb(255 0 128 / 0.4), $offset: 0px, $class: "show-grid")`. Lines sit at multiples of `$step` from the top of the page. `$offset` moves them down.

To turn it on from the URL, add this to the `<head>`, before your stylesheet. With it, `?grid` on any page shows the overlay:

```html
<script>
  if (new URLSearchParams(location.search).has('grid')) {
    document.documentElement.classList.add('show-grid')
  }
</script>
```

Or toggle the class from the browser console: `document.documentElement.classList.toggle('show-grid')`.

With the overlay on, the top edge of a block that's on the grid sits on a line. After a plain 1px border, the next block's edge sits between lines; with either fix, it sits on one. The overlay is drawn above everything, but it doesn't catch clicks.

## Gotchas

### `--quiet` hides the warnings

`grid-border`'s warnings are Sass `@warn` messages. `sass --quiet` hides them, and so do build tools that silence Sass. Run without `--quiet` after adding borders.

### A fixed height doesn't need it

Octet's reset sets `box-sizing: border-box`, so a box with a fixed `height` already includes its border. An input or button at the shared control height from `_theme-layout.scss` stays that height with any border. Use `grid-border` on boxes whose height comes from their content.

### Padding that steps

`grid-border` takes one padding value. Where padding steps with `scaled-spacing`, use the inset outline if the box can't take focus. If it can, include `grid-border` inside each `from()` block with that breakpoint's padding.

## Status

Tested with Octet 0.5.1 in Chrome: plain borders, `grid-border` and the inset outline measured as in the table above, the focus-ring collision on a focused `<button>`, and the overlay toggled by `?grid`. The mixins' compile-time warnings and errors were checked with Dart Sass 1.108.

# octet-scss conventions

Rules for writing styles in a project built on octet-scss, written for AI
coding assistants and meant to be followed literally. People can use it as a
checklist too. The reasoning lives in the [README](../../README.md) and in
[`docs/humans/`](../humans/); this file is the checklist.

**Using an AI assistant?** Add this line to your project's `CLAUDE.md`,
`AGENTS.md`, or equivalent:

```
Follow node_modules/octet-scss/docs/ai/conventions.md for all styles.
```

## 1. Where things live

| Location | Owner | Rule |
| --- | --- | --- |
| `node_modules/octet-scss/` | the framework | Never edit. Update it with npm. |
| Your theme folder (copied from `starter-theme/`) | you | Edit freely. Setup steps: [`starter-theme/README.md`](../../starter-theme/README.md#quick-start). Copy the folder; don't `@use "octet-scss/starter-theme"`. |
| `<theme>/_theme-spacing.scss` | you | The only spacing file. See section 3. |
| `<theme>/_theme-layout.scss` | you | The only layout file. See section 4. |
| `<theme>/_brand.scss` | you | Palette overrides, as custom properties in `:root`. |
| One partial per BEM block | you | Component styles: color, type, borders. Spacing or layout only when it belongs to that component alone. |

**Spacing or layout? The property decides.**

| Property | File |
| --- | --- |
| `margin`, `padding`, `gap` (the distance between and around things) | `_theme-spacing.scss` |
| `width` / `height`, `grid` / `flex`, alignment, position (the size and arrangement of things) | `_theme-layout.scss` |

One component's styling can span both files: an input's height lives in
layout, its padding in spacing. That's intended. Consistency across the site
beats convenience on one component.

## 2. Load order

Your entry file is a list of `@use` lines, in this order:

1. `octet-scss/abstracts` as `*`: tokens, mixins, functions. Emits no CSS,
   so any partial may `@use` it.
2. `octet-scss/base`: reset, a11y, `:root` colors, document defaults.
3. `octet-scss/components` (optional), your brand, your theme, your
   component partials.
4. `octet-scss/utilities` (optional): **last**, so utility classes win.

## 3. Spacing

- Spacing means `margin`, `padding` and `gap`. Spacing that has to be
  consistent goes in `_theme-spacing.scss`, applied by selector:
  - rhythm **between** blocks (sections, cards, list items)
  - gutters and insets **shared** by several components (for example, one
    horizontal inset for a card header, a toolbar and table cells)
- Vertical spacing between **stacked** items (sections, cards, form fields,
  list items) is **`margin-bottom`**, set in `_theme-spacing.scss`. Each item
  pushes the next one down. **Never `gap`** for vertical stacks.
- `gap` is only for items arranged **side by side**: grid columns and inline
  groups (a row of buttons, a field next to its button).
- The one-component exception covers **padding only**: the inside of a
  component's own box. Spacing **between** a component's children is rhythm,
  and goes in `_theme-spacing.scss`.
- **The container owns its padding.** The inside space of a component (card,
  header, toolbar, panel) is padding on its **root element**, on all four
  sides, and it is responsive: `fluid-gutter()` for inline sides,
  `scaled-spacing()` for block sides. Children don't carry padding to create
  the container's insets. That way, adding a menu or an icon to a header later
  changes nothing about its spacing. If the component already has a rule in
  `_theme-spacing.scss` (a shared inline inset, say), put its block padding
  in the same rule so all four sides read together.
- **Tap targets are a separate job.** A link or control shorter than 48px
  gets its own small, fixed padding to reach 48px, with the arithmetic in a
  comment. 48px clears the 44px minimum (Apple's 44pt, WCAG 2.5.5) and lands
  on the grid; 44px doesn't, and a stack of 44px links puts every other one
  4px off. With a 24px line, that's `padding-block: gridx(1.5)`: 12 + 24 + 12
  = 48px. That padding isn't whitespace and doesn't scale. The container's
  responsive padding is whitespace and isn't clickable.
- The space **after** a container is rhythm: `margin-bottom` on the container,
  like any other stacked block. Never `padding-bottom` or a child's
  `padding-block` to push the next block away.
- **One exception: the hero.** The hero, the first block of a page, takes
  `padding-top` with `scaled-spacing()`, in its own partial. It's the one
  place a site consistently needs top padding. A header right above the hero
  drops its `margin-bottom`, so the gap has one owner. Every other space
  between blocks stays `margin-bottom` on the block above.
- Vertical values: `gridx($n)` or `scaled-spacing()` (stepped, stays on the
  8pt baseline). Horizontal values: `fluid-gutter()` (fluid).
- **Borders stay on the grid.** A border adds its width to the box, and every
  block after it lands off the baseline. On a box whose height comes from its
  content:
  - Use `@include grid-border($sides, …, $padding: …)`, never a plain
    `border`. Put it in the rule that sets the box's padding, and pass that
    padding as `$padding`. It takes the border's width back out of the
    padding.
  - For a full border on a box that **can't take focus**, you may use
    `outline: 1px solid …; outline-offset: -1px` instead. It takes no space.
    **Never on a focusable element** (button, link, input, anything with
    `tabindex`): Octet's focus ring is an outline, and one replaces the other.
  - Padding that steps with `scaled-spacing()`: use the outline if the box
    can't take focus. If it can, ask the person you're working with.
  - A box with a fixed height (a control at the shared height) needs neither:
    `box-sizing: border-box` already includes the border.
  - A `grid-border` compile warning is a bug. Fix it; don't silence it.
- **Images and video stay on the grid.** An image's height comes from its
  aspect ratio, so it almost never lands on `$grid-base`. Include
  `@include grid-media` on the wrapper (usually the `<figure>`), and set
  `style="--media-ratio: <height> / <width>"` on the wrapper in the markup,
  using the image's real pixel size. A wrapper with `grid-media` can't also
  be a subgrid: give a figure that needs subgrid and holds no media
  `container-type: normal`. It also can't take its width from its content:
  if its parent shrinks to fit (a centered flex column, say), give the parent
  a width (`align-self: stretch` or `width: 100%`), or the figure collapses
  to 0px.
- **Don't** create a second spacing file, or a new layer of spacing mixins or
  variables. Extend `_theme-spacing.scss`.

```scss
// _theme-spacing.scss: yes
.card__header,
.table-toolbar,
.table__cell {
  @include fluid-gutter(padding-inline, 16px, 24px);
}

// _theme-spacing.scss: yes (stacked form fields)
.form__field:not(:last-child) {
  @include scaled-spacing(margin-bottom, 3, 24px);
}

// _theme-spacing.scss: yes (the header owns all four sides; margin pushes
// the next block down, unless a hero follows: the hero's padding-top owns
// that space, so drop this margin-bottom)
.site-header {
  @include fluid-gutter(padding-inline, 16px, 48px);
  @include scaled-spacing(padding-block, 2, 16px);
  @include scaled-spacing(margin-bottom, 3, 32px);
}

// _site-header.scss: yes (a 40px logo link needs 8px more to reach 48px:
// 4 + 40 + 4 = 48px)
.site-header__brand {
  padding-block: gridx(0.5);
}

// _site-header.scss: no, the child is making the container's inset
.site-header__brand { padding-block: gridx(2); }

// _hero.scss: yes (the hero exception: the one padding-top between blocks)
.hero {
  @include scaled-spacing(padding-top, 4, 64px);
}

// _card.scss: no, this belongs in _theme-spacing.scss
@mixin card-gutter { … }

// _theme-spacing.scss: yes (16px padding, minus the 1px border on each side)
.callout {
  @include grid-border(all, $color: var(--border-default), $padding: gridx(2));
}

// _panel.scss: yes (not focusable, so an inset outline; takes no space)
.panel {
  outline: 1px solid var(--border-default);
  outline-offset: -1px;
}

// _card.scss: no, the border pushes every block after the card off the grid
.card { border: 1px solid var(--border-default); padding: gridx(2); }

// _form.scss: no, a vertical stack never uses gap
.form__fields { display: flex; flex-direction: column; gap: 24px; }
```

## 4. Layout

- Layout means `width` / `height`, `grid` / `flex`, alignment and position.
  Layout that has to be consistent goes in `_theme-layout.scss`, applied by
  selector:
  - page layout: the app shell, columns, reflow points
  - sizing and alignment **shared** by like components (for example, one
    control height for inputs, selects and buttons)
- Layout that belongs to **one** component alone stays in its partial.
- **A row with an image or SVG in it** (a header with a logo, a media object)
  is `display: flex; align-items: center`, set in `_theme-layout.scss`. Make
  the link or wrapper around the image `display: block`. An `inline-block`
  wrapper sits on the text baseline and leaves a descender-sized gap under the
  image, so equal padding looks uneven (measured: 8px above the logo, 16.7px
  below). Centering is alignment, not spacing; don't fix it with padding.
- **Don't** create a second layout file. Extend `_theme-layout.scss`.

```scss
// _theme-layout.scss: yes
input:not([type="checkbox"], [type="radio"]),
select,
.btn {
  block-size: gridx(5);
}
```

## 5. Units and type

- Pixels for UI and display type. Body copy (p, lists, captions) uses
  `rem(<px>)`, so it honors the reader's font-size setting.
- Headlines and display type: `fluid-font-size()`. Body copy: fixed `rem()`,
  not fluid.

### Vertical rhythm: the two-part rule

The outside of anything that stacks stays on `$grid-base`. Half-steps are
allowed only inside a box whose height is fixed on the grid. The reasoning:
[`docs/humans/vertical-rhythm.md`](../humans/vertical-rhythm.md).

- **Text in the flow** (p, li, captions, labels outside a fixed-height
  control): line-height is a multiple of `$grid-base`, such as 16px on 24px
  or 14px on 24px. Headlines: `fluid-font-size()` with `$line-height`, which
  snaps to the grid.
- **Small components** (badge, chip, tag, button, input, avatar, icon
  button): a fixed `block-size: gridx($n)`, set where section 4 says layout
  goes. Center the content with `display: flex; align-items: center` (or
  `inline-flex`). Inside, half-steps (`gridx(0.5)`, `gridx(1.5)`) are allowed
  for `padding-inline` and `gap`.
- **Content-height boxes** (card, row, panel, list item, accordion item):
  line-heights inside stay on `$grid-base`. Vertical half-steps are allowed
  only in pairs that add up to the grid, such as `padding-block: gridx(1.5)`
  (12px top + 12px bottom = 24px). A single half-step, or half-steps that
  don't pair up, puts every block after the box off the grid. If a design
  calls for one, ask the person you're working with.
- **Horizontal values** (`padding-inline`, inline `gap`) never move the
  baseline. Half-steps are allowed in any component.
- **Never nest smaller text inside a line of text** (`<p>… <small>…</small></p>`,
  or a span with a smaller `font-size`). It makes the line taller than its
  line-height. Put the size on the block element with a class.
- **A small box inside a line of text** (a badge, an icon) gets
  `vertical-align: top` and a `block-size` no taller than the line's
  line-height.
- **One badge, one button.** Before writing a second style for a small
  labeled box, look for the existing component and add a modifier.

## 6. Color

- Components use semantic custom properties only: `var(--text-primary)`,
  `var(--surface-card)`, `var(--border-subtle)`, `var(--brand)`, and so on.
- **No hex, rgb or hsl values in component partials.** To change the
  palette, override custom properties in `_brand.scss`.
- Don't add color helper functions (no `gray()`).

## 7. Runtime vs. compile-time values

- CSS custom properties for anything that can change at runtime (colors,
  theme values).
- SCSS variables only for compile-time values, such as `$breakpoints`,
  because media queries can't read `var()`.

## 8. Responsive and interaction

- Media queries: `from($bp)` / `until($bp)` with a value from the shared
  `$breakpoints` scale (default 360, 540, 720, 900, 1280, 1366, 1441px).
  Don't invent breakpoints or write raw `@media` width queries in
  components.
- Need a different scale? Configure it once, at import:
  `@use "octet-scss/abstracts" with ($breakpoints: (…))`.
- Responsive spacing: `scaled-spacing()`, never a hand-written media query
  that changes a margin or padding.
- Hover styles go inside `@include hover-only`. Never gate hover on a width
  breakpoint. Use `touch-only` for touch-specific styles.
- Prefer `overflow: clip` to `overflow: hidden`.
- Transitions: `@include transition(...)` with the motion tokens.

## 9. Naming

- BEM: `.block`, `.block__element`, `.block--modifier`. Elements don't nest
  in the name (`.card__title`, never `.card__header__title`). A modifier is
  added alongside its base class.
- State lives on attributes (`[aria-expanded]`, `[aria-current]`,
  `[data-open]`). Use an `.is-*` class only when no attribute fits.
- Never style with IDs.
- Single-purpose helpers belong in utilities (`.center`, `.no-wrap`,
  `.max-width`), not in new one-off classes.

## 10. Before adding anything new

1. Check `abstracts` first. It likely has it: `gridx`, `rem`,
   `scaled-spacing`, `fluid-gutter`, `fluid-font-size`, `from` / `until`,
   `hover-only`, `elevation`, `transition`, `focus-visible`, `sr-only`,
   `grid-border`, `grid-media`, `baseline-overlay`,
   `$radius-*`, `$z-*`, `$duration-*`. Full list in the
   [README](../../README.md#mixins--functions).
2. Add a new token or mixin only when the same value repeats across several
   components, and ask the person you're working with first.

## 11. Done checklist

- [ ] No spacing outside `_theme-spacing.scss` except one-component padding
- [ ] No `gap` on vertical stacks; stacked items use `margin-bottom`
- [ ] No `padding-top` or `margin-top` for space between blocks, except the hero's `padding-top`
- [ ] A container owns its padding on all four sides, responsively; children only add padding to reach a 48px target
- [ ] Shared sizing and alignment in `_theme-layout.scss`; like controls share one height
- [ ] No raw color values in components
- [ ] Vertical sizes from `gridx()` / `scaled-spacing()`
- [ ] Every stacked box is a multiple of `$grid-base` tall; half-steps only inside fixed-height components, in horizontal values, or in vertical pairs that add up to the grid
- [ ] No smaller text nested in a line of text; size set on the block with a class
- [ ] Small components have a fixed `block-size` on the grid; inline ones use `vertical-align: top`
- [ ] Borders on content-height boxes use `grid-border`, or an inset outline on boxes that can't take focus; no `grid-border` warnings
- [ ] Images and video sit in a `grid-media` wrapper with `--media-ratio` set
- [ ] Hover inside `hover-only`
- [ ] No raw `@media` width queries; `from()` / `until()` with `$breakpoints`
- [ ] BEM names; state on attributes; no ID selectors
- [ ] No new tokens, mixins, spacing or layout files without asking

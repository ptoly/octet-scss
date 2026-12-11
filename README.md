<img src="assets/octeteIcon.svg" alt="octet-scss" width="120">

# Octet

**An SCSS framework for 8-point vertical rhythm.** Spacing, header typography, and layout all step on the same 8px grid (by default — the base is configurable).

I built this because I kept rebuilding it. Every project opened the same way — set the grid, size the type, wire the spacing, fix the reset — so I stopped starting over. Octet is the foundation I've carried site to site for years, tightened a little each time. Sharing it was always the plan. It just took me a while to clean it up enough to admit I wrote it.

## What a vertical rhythm buys you

- **Pages that feel designed, not assembled.** Every block lands on the same rhythm, so the eye finds the next line without hunting. Long pages read easier, and the hierarchy is easier to follow.
- **Fewer decisions.** 8, 16, 24, 32. A short list of choices instead of an endless one, so time goes to the problem, not the nudging.
- **The number in Figma is the number in code.** Pixels for layout and UI, and body copy written in px too, converted to rem for the reader. An 8 in the design file is an 8 in the stylesheet, and every value is a token.
- **Small things that look right.** Eight on the outside, four on the inside: badges and buttons get finer steps without knocking the page off the grid. See [the two-part rule](docs/humans/vertical-rhythm.md).
- **Borders that don't drift.** A 1px border usually pushes everything below it off the grid. `grid-border` takes it back out of the padding, and `?grid` shows you the result.
- **An AI assistant that keeps the rhythm.** A person holds the rhythm in their head. An AI tool doesn't. Octet writes it down as [rules an agent follows to the letter](docs/ai/conventions.md), and one line in your `CLAUDE.md` or `AGENTS.md` points to them. On a real app, those rules found 21 borders knocking the layout off the grid.
- **Readers stay in control.** Body copy honors the reader's font-size setting, and its line-height snaps back onto the grid as the text grows.

Octet won't design your page. It keeps the page you designed.

## Why: pixels and an 8-point grid?

Designers think in pixels. Figma speaks pixels, Dev Mode says 24px, every handoff tool measures in pixels. Octet keeps that unit for layout, spacing, UI and headlines (see the exception below), so the number in the design file is the number in the code — no translation layer, no drift between what was drawn and what shipped. The math stays readable too: `gridx(4)` is 32px, not a decoded ratio.

Pixels make the numbers match. The 8-point grid makes them agree. One 8px base drives spacing and type together, so vertical rhythm lines up across blocks instead of by accident. Small components get a 4px half-step inside, without knocking the page off the grid: [Vertical rhythm: the two-part rule](docs/humans/vertical-rhythm.md). Consistent spacing, a readable measure, type that scales: the defaults you'd set up anyway, already set up.

**The Exception**

Reading text is the one exception. Pixels honor browser zoom, which satisfies WCAG 1.4.4, Resize Text. They don't honor a reader's default font-size setting, and people who need bigger text often change that instead. So body copy (p, lists, captions) is sized with `rem()`. You still write it in px: `rem(16px)`. Octet converts it, so the handoff number stays the same and the reader's setting still wins. Its line-height snaps back onto the grid as the text grows.

## Features

- **8pt grid** — `$grid-base` (8px) and `gridx($n)` for on-grid vertical rhythm; spacing steps stay on the baseline
- **Responsive, scalable type** — `fluid-font-size()`, a self-bounding `clamp()`, with optional grid-snapped line-height via CSS `round()`. Fluid headings are on by default in `base`
- **Reader-scalable body copy** — p, lists and captions use `rem()` (px-authored) so reading text honors the browser's font-size setting (WCAG 1.4.4)
- **Responsive layout mixins** — `from()` / `until()`, `display-grid`, `max-width`, `scaled-spacing`
- **Single-file spacing** — one breakpoint scale drives vertical rhythm, all in one place, for consistency (see more below)
- **Accessibility-ready (WCAG AA)** — focus-visible ring, `.sr-only`, skip link, reduced-motion reset, on by default
- **Motion tokens** — durations, easings, and a `transition()` mixin, turned off under reduced-motion by the reset in `base`
- **Z-index scale** — named stacking layers, no magic numbers
- **Elevation** — layered shadows, nine graduated levels
- **Modern CSS reset** — box-sizing, zeroed margins, sensible element defaults
- **Layered, opt-in CSS** — `abstracts` is pure Sass and emits nothing; `base`, `utilities` and `components` are the CSS you choose to load
- **Max-readability measure** — `$layout-readable-width` (720px) for comfortable line length

## Requirements

**Dart Sass 1.71+**, using the module system — `@use` / `@forward` (no `@import` in the source). Built against Dart Sass 1.99.

## Install

```bash
npm install octet-scss
```

Pre-1.0, a minor bump can break things (see the [changelog](CHANGELOG.md)) — pin an exact version if that matters to you:

```bash
npm install --save-exact octet-scss
```

### Point Sass at it

Sass doesn't look in `node_modules` on its own. Pick whichever matches your build:

**Node package importer** (Dart Sass 1.71+, modern API) — import with the `pkg:` prefix:

```scss
@use "pkg:octet-scss/abstracts" as *;
```

```js
// Vite — vite.config.js
import { NodePackageImporter } from "sass";

export default {
  css: {
    preprocessorOptions: {
      scss: { api: "modern-compiler", importers: [new NodePackageImporter()] },
    },
  },
};
```

```bash
# Sass CLI
sass --pkg-importer=node src/main.scss dist/main.css
```

**Load path** (works everywhere, including the legacy JS API that older webpack / Gatsby setups use) — add `node_modules` and import without the prefix:

```scss
@use "octet-scss/abstracts" as *;
```

```js
// webpack sass-loader / gatsby-plugin-sass
sassOptions: { includePaths: ["node_modules"] }   // legacy API
sassOptions: { loadPaths: ["node_modules"] }      // modern API
```

```bash
# Sass CLI
sass --load-path=node_modules src/main.scss dist/main.css
```

The examples below use the load-path form; with the importer, prefix each path with `pkg:`.

### What you can import

| Path                        | What you get                                                          |
| --------------------------- | --------------------------------------------------------------------- |
| `octet-scss/abstracts`      | The core: tokens, mixins, functions, motion, layout. Outputs no CSS     |
| `octet-scss/base`           | The CSS every page needs: reset, a11y defaults, `:root` color tokens, document defaults (page color, body font, link color), fluid headings |
| `octet-scss/utilities`      | Grid classes (`.cols-*`, `.cg-cols-*`, `.css-grid-layout`), helper classes, `html.is-locked` (optional) |
| `octet-scss/components`     | Buttons and bullet lists (optional)                                    |
| `octet-scss/starter-theme`  | The example theme as-is — better copied than imported (see below)      |
| `octet-scss`                | Everything above plus the demo sections and pages — the full showcase |

### Pick only what you need

`base` is five partials, and each one is its own import. Load the whole layer, or only the parts you want:

| Path | What you get |
| --- | --- |
| `octet-scss/base/reset` | The reset |
| `octet-scss/base/a11y` | Focus ring, skip link, `.sr-only`, reduced-motion reset |
| `octet-scss/base/colors` | The `:root` color tokens |
| `octet-scss/base/document` | Page color, body font, link color |
| `octet-scss/base/headings` | Fluid heading sizes, `h1`–`h6` and `.size-h1`–`.size-hero` |

For example, `@use "octet-scss/base/reset"; @use "octet-scss/base/a11y";` gives you the reset and accessibility defaults with no heading styles.

To change the heading sizes, set `$heading-scale` when you load `base`. List only the levels you change. Each entry is `(min-size, max-size, line-height-ratio)`:

```scss
@use "octet-scss/base" with (
  $heading-scale: (h1: (32px, 56px, 1.1), hero: (40px, 72px, 1.1))
);
```

### Load order

Load the layers in this order. Each one builds on the ones before it:

1. `abstracts`: tokens and mixins. Emits no CSS, so it's safe to `@use` from any partial
2. `base`: reset, a11y, `:root` colors, document defaults
3. `components`, your theme, your own styles
4. `utilities`: **last**, so a utility class wins over a component or theme class of the same specificity (`class="card max-width"` gets the max-width)

Sass requires `@use` at the top of a file, so in practice your entry point is a list of `@use` lines, with your own styles in partials loaded before `utilities`.

## Quick start

Drop the core into your styles, override a token or two, done:

```scss
@use "octet-scss/abstracts" as *;   // tokens, mixins, functions (no CSS)
@use "octet-scss/base";             // reset, a11y, :root colors, document defaults
@use "octet-scss/utilities";        // grid + helper classes (optional; see Load order)

:root {
  --primary-500: rebeccapurple;   // re-brand a whole ramp…
  --link: #e8dda6;                // …or nudge one semantic token
}

.card {
  padding: gridx(4);              // 32px, on the grid
  border-radius: $radius-md;      // 4px
  background: var(--surface-card);
  @include elevation(2);
}
```

That's enough to build with.

### Starting a real project

For a real site or app (your own palette, type, spacing and chrome), start from the **starter theme**. Don't import it; copy it, so you can update the framework without your changes ever conflicting. Follow the five steps in [`starter-theme/README.md`](starter-theme/README.md#quick-start), in order:

1. Copy `node_modules/octet-scss/starter-theme/` into your project
2. Repoint its imports from `../abstracts` to `octet-scss/abstracts`
3. Give it an entry point that loads the layers in the [load order](#load-order)
4. Point your app at that entry point instead of `octet-scss`
5. Brand it: copy `_theme-colors.scss` to `_brand.scss` and set your tokens

Then delete the chrome you don't need (nav, footer, the app shell rules). Keep `_theme-spacing.scss` and `_theme-layout.scss`: they're where your project's spacing and layout live (see [Layout spacing](#layout-spacing) and [Shared layout](#shared-layout)).

### Working with an AI coding assistant

[`docs/ai/conventions.md`](docs/ai/conventions.md) is the rulebook in checklist form: where styles live, spacing, units, color, naming, and what to check before adding a token. It ships with the package, so point your assistant at it with one line in your project's `CLAUDE.md`, `AGENTS.md` or equivalent:

```
Follow node_modules/octet-scss/docs/ai/conventions.md for all styles.
```

Already pointing at `node_modules/octet-scss/CONVENTIONS.md`? That file is now a one-line pointer to the new path, so it still works. Update the line when you can.

### Using Octet with other tools

Step-by-step recipes live in [`docs/humans/recipes/`](docs/humans/recipes/):

- [Keeping borders on the grid](docs/humans/recipes/grid-borders.md): `grid-border` takes a border's width back out of the padding, an inset outline does the same for boxes that can't take focus, and `baseline-overlay` shows the grid so you can check.
- [See the grid](docs/humans/recipes/grid-overlay.md): add `?grid` to any page in development to draw the 8px baseline over it, without the overlay ever reaching production.
- [Keeping images on the grid](docs/humans/recipes/grid-media.md): give each image its ratio, and `grid-media` rounds its height up to the grid so the caption after it lands on a line.
- [Radix Primitives](docs/humans/recipes/radix.md): Radix handles keyboard and focus behavior, and Octet does all the styling.
- [Storybook](docs/humans/recipes/storybook.md): the preview loads your app's stylesheet, so stories render on Octet's reset, tokens and type, with Storybook's grid overlay set to the 8px baseline.
- [Tailwind v4](docs/humans/recipes/tailwind.md): Octet owns the page, Tailwind styles the inside of components, and both read the same tokens.
- [Web font flicker (FOUT) without the layout shift](docs/humans/recipes/web-fonts.md): load the font CSS early and give the stacks a local fallback sized to match, so text doesn't move when the web font arrives.

## Docs

The docs are split by who reads them:

- [`docs/humans/`](docs/humans/): the reasoning and the how-to. Why the rules are what they are ([Vertical rhythm](docs/humans/vertical-rhythm.md)), and step-by-step [recipes](docs/humans/recipes/).
- [`docs/ai/`](docs/ai/): rules written to be followed literally, for AI assistants in projects that *use* Octet. [`conventions.md`](docs/ai/conventions.md) is the file to point yours at. Where a human doc and this file cover the same rule, the rule lives here and the human doc links to it.
- [`AGENTS.md`](AGENTS.md): instructions for AI agents working *on* Octet itself, following the [AGENTS.md](https://agents.md) convention. `CLAUDE.md` just imports it. It isn't in the npm package.

## Token & mixin reference

### SCSS tokens — `abstracts/_variables.scss`

| Token                                      | Value / notes                                                |
| ------------------------------------------ | ------------------------------------------------------------ |
| `$grid-base`                               | `8px !default` — the rhythm unit; `gridx($n)` returns `$n × 8px` |
| `$rem-base`                                | `16px !default` — the document root font-size `rem()` divides by (leave at the browser default unless you set `html { font-size }`) |
| `$body-line-ratio`                         | `1.5 !default` — body line-height as a ratio. `base` rounds it **up** to the next multiple of `$grid-base` with CSS `round()`, so body copy stays on the grid: 24px at 16px. Browsers without `round()` get the plain ratio |
| `$font-family-sans` / `$font-family-serif` | `omnes-pro, sans-serif` / `gelica, sans-serif` `!default` — the author's web fonts, not system stacks; set your own at import |
| `$radius-sm` / `-md` / `-lg` / `-xl`       | `2` / `4` / `8` / `16px`                                     |
| `$breakpoints`                             | `360 540 720 900 1280 1366 1441px` — see note below          |
| `$layout-readable-width`                   | `720px` (max-readability measure)                            |
| `$duration-fast` / `-base` / `-slow`       | `120` / `240` / `400ms`                                      |
| `$ease-standard` / `-out` / `-in`          | `cubic-bezier(…)` easings                                    |
| `$z-base … $z-toast`                       | `0, 10, 100, 200, 300, 400, 500` — named stacking layers     |
| `$layout-max-width`                        | `1640px !default` — content max width. (Rail width & reflow points are theme-owned — set in `starter-theme/_theme-layout.scss`.) |

### Color tokens (`:root` custom properties) — `abstracts/_colors.scss`, emitted by `base/_colors.scss`

The values are Sass maps in abstracts (`$primary`, `$secondary`, `$tertiary`, `$neutral`, `$semantic-colors`); `base` writes them out as custom properties.


- **Primitives** (numeric ramps): `--neutral-*`, `--primary-*`, `--secondary-*`, `--tertiary-*`
- **Semantic**: `--surface-page/-raised/-card/-elevated`, `--text-primary/-secondary/-muted/-on-brand`, `--border-subtle/-default/-strong`, `--brand/-hover/-active/-subtle`, `--accent`, `--highlight`, `--link/-hover`, `--focus-ring`, `--danger`

### Mixins & functions

| Signature                                                    | Purpose                                                      |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| `gridx($value)`                                              | `$value × $grid-base` → on-grid height / vertical length (width is fluid `clamp()`, not `gridx`) |
| `rem($px)`                                                   | px → rem against `$rem-base`; e.g. `rem(18px)` → `1.125rem`. For body copy that should honor the reader's font-size — not UI chrome |
| `scaled-spacing($properties, $breaks: 4, $max: 32px, $step: 8)` | Stepped responsive spacing that grows to `$max` across the top breakpoints |
| `fluid-gutter($property, $min: 24px, $max: 80px, $min-bp: 360px, $max-bp: 1920px)` | Fluid (clamp) horizontal spacing                             |
| `fluid-font-size($min-size: 16px, $max-size: 24px, $min-bp: 360px, $max-bp: 1440px, $line-height: null)` | Fluid `clamp()` font-size for **headline / display type**. Sets font-size only by default (leave line-height to the theme — e.g. `1` for tight display). Pass `$line-height` as a ratio to also keep line-height on `$grid-base` at every width via CSS `round()` (with a unitless fallback). Body copy (p, li, ol) stays fixed rem — not fluid. |
| `from($device)` / `until($device)`                           | `min-width` / `max-width` media queries (exact complements)  |
| `hover-only` / `touch-only`                                  | `(hover: hover) and (pointer: fine)` / `(hover: none)`       |
| `display-grid`                                               | `display: grid` + a scaled gap                               |
| `max-width`                                                  | Centered container capped at `$layout-max-width`             |
| `grid-border($sides, $width: 1px, $style: solid, $color: currentColor, $padding: null)` | Border on `top` / `bottom` / `block` / `left` / `right` / `inline` / `all`, with `$width` taken back out of the same sides' padding so the box stays on the grid. Pass the box's unbordered padding as `$padding` (shorthand); a side with none warns at compile time. See [Keeping borders on the grid](docs/humans/recipes/grid-borders.md) |
| `grid-media($fit: contain, $max-width: null, $step: $grid-base)` | Include on an image or video wrapper (usually `<figure>`). Sets each direct `img` / `video` child's height to its width × `--media-ratio`, rounded up to the grid, so blocks after it stay on the grid. Set `--media-ratio` (height / width) on the wrapper in the markup: `style="--media-ratio: 837 / 1435"`; without it the media keeps its natural height. The wrapper becomes an inline-size container: it fills its parent's width and can't also be a subgrid See [Keeping images on the grid](docs/humans/recipes/grid-media.md) |
| `baseline-overlay($step: $grid-base, $color: null, $offset: 0px, $class: "show-grid", $style: lines)` | Development aid: a line every `$step` over the page while `<html>` has `.show-grid`, or alternating `$step`-tall bands with `$style: bands`. Green by default, lighter for bands. Include once, in a dev stylesheet. See [See the grid](docs/humans/recipes/grid-overlay.md) |
| `elevation($elevation)`                                      | Layered box-shadow, nine graduated levels                    |
| `transition($properties: all, $duration: $duration-base, $easing: $ease-standard)` | Token-based transition (turned off under reduced-motion by the reset in `base`)|
| `focus-visible($color: var(--focus-ring), $width: 2px, $offset: 2px)` | Custom focus ring                                            |
| `sr-only` / `sr-only-focusable` / `skip-link`                | Screen-reader / skip-link utilities                          |
| `roundto($value, $nearest)`                                  | Round up to the nearest multiple                             |
| `inline-svg($string)`                                        | Wrap an SVG string as a `url('data:image/svg+xml,…')` background-image |
| `prepare-icon($icon, $color, $dimension)`                    | Inject size/colour into a templated SVG (`icon-width` / `icon-color` placeholders) |
| `url-encode($string)` / `str-replace($string, $search, $replace: '')` | The encoding primitives `inline-svg` is built on — public because custom icon work needs them |

`abstracts` emits no CSS. Emitted by `base`: the reset, a global `:focus-visible` ring, `.sr-only` / `.visually-hidden` / `.sr-only-focusable` / `.skip-link`, a `prefers-reduced-motion` reset, the `:root` color tokens, and document defaults (`html` color and background, `html`/`body` min-height, `body` font-family and line-height, `a` color and hover).

### Utility classes — `utilities/`

| Class                                        | Does                                                         |
| -------------------------------------------- | ------------------------------------------------------------ |
| `.cols-2` … `.cols-12` / `.cg-cols-2` … `.cg-cols-12` | Grid with N equal columns from 540px up (one column below), scaled gap. A `.cg-cols-*` nested inside gets a tighter gap |
| `.cols-auto-fit` / `.cg-cols-auto`           | Auto-fit grid: 196px minimum columns from 720px up (one column below) / 200px minimum columns at all widths |
| `.css-grid-layout`                           | Page grid: children sit in a centered `$layout-max-width` column with fluid 16–48px gutters; a child `.full-width` (or `.hero`) spans full bleed |
| `.max-width` / `.readability-width`          | Cap at `$layout-max-width` / `$layout-readable-width` (720px) |
| `.center` / `.no-wrap`                       | `text-align: center` / `white-space: nowrap`                 |
| `.unstyled`                                  | Strip a `<button>` (or other control) to bare styles while keeping it focusable |
| `html.is-locked`                             | Lock page scroll while a full-screen menu or modal is open   |

## Layout spacing

One file owns spacing that has to be consistent: `_theme-spacing.scss`. I kept inheriting projects with margins and padding scattered across dozens of partials, no two sections spaced quite the same. Pulling that spacing into a single file fixed it: the rhythm lives in one place, so it's consistent by construction and auditable at a glance.

What goes in it:

- **Block rhythm**: the spacing *between* blocks (sections, cards, lists)
- **Shared insets**: any gutter or padding that several components must match, like a card header, a toolbar and table cells sharing one horizontal inset. Apply it here, by selector, so a change in one place moves them all

What stays with its component: padding that belongs to that component alone (the inside of a button, say). Spacing between a component's children is rhythm, so it goes in the spacing file too.

Stacked items are spaced with `margin-bottom`, never `gap`. `gap` is for items side by side: grid columns, a row of buttons.

Don't start a second spacing file or a separate layer of spacing mixins and variables. Extend this one.

And it's mostly `margin-bottom`. Every block pushes the next one down, so spacing flows in one direction — top to bottom, the way you read it. One direction means margins rarely fight or double up, and "how far apart are these two blocks?" has a single answer, on the block above.

Spacing steps on the 8pt grid through `scaled-spacing()` across `$breakpoints`, so vertical rhythm stays on the baseline as the viewport grows. `starter-theme/_theme-spacing.scss` is the worked example.

## Shared layout

`_theme-layout.scss` works the same way for layout. The property decides which file a rule goes in: `margin`, `padding` and `gap` are spacing; `width`/`height`, `grid`/`flex`, alignment and position are layout. It holds the page layout (the app shell, columns, reflow points) and any sizing or alignment that like components have to share. Inputs, selects and buttons get one control height there, so a form row lines up instead of drifting a few pixels per control. Layout that belongs to one component alone stays with that component. As with spacing: one file, extended, never duplicated.

## Theming

The override model is **CSS custom properties**. Import the framework, then set your values in `:root` *after* — later declarations win, so no `!important` or Sass config needed:

```scss
@use "octet-scss/abstracts" as *;
@use "octet-scss/base";
:root { --brand: /* your brand */; --surface-page: /* your bg */; }
```

Most SCSS tokens (`$radius-*`, motion, z-index) are **compile-time and fixed**. These are `!default` and configurable at import, since projects routinely re-base them (so are the font stacks; see the table above):

```scss
@use "octet-scss/abstracts" as * with (
  $grid-base: 4px,          // default 8px — the 8pt rhythm unit
  $rem-base: 18px,          // default 16px — the root size rem() divides by
  $body-line-ratio: 1.75,   // default 1.5 — rounded up to the grid: 32px at 18px
  $breakpoints: (400px, 800px, 1200px),  // ascending px list
  $layout-max-width: 1440px // default 1640px
);
```

Set them **once**, in the file that first loads `abstracts` (your entry point). `scaled-spacing()`, `fluid-font-size()` and `from()` / `until()` all read the same `$breakpoints`, so a project changes its scale here rather than writing its own media queries.

The color maps (`$primary`, `$secondary`, `$tertiary`, `$neutral`, `$semantic-colors`) are `!default` too, so you can also set the palette at compile time. Overriding the custom properties in `:root` is usually simpler.

If you re-base `$rem-base`, also set the matching document root so the two agree — and set it as a **percentage** (not a hard px) so body copy still honors the reader's font-size preference:

```scss
html { font-size: 112.5%; }   // 18px at the 16px browser default; scales with the reader
```

A generic example theme ships in **`starter-theme/`**, including `_theme-colors.scss`, an opt-in "ember" re-brand showing both ways to re-skin (swap a ramp, or retarget individual semantic tokens). Once you've copied the theme into your project, copy `_theme-colors.scss` to `_brand.scss` and edit that. See [Starting a real project](#starting-a-real-project).

## Naming conventions

Class names follow **BEM** — Block, Element, Modifier — so a selector tells you what a thing is and where it lives:

```html
<article class="card">            <!-- block: a standalone component -->
  <h3 class="card__title">…</h3>  <!-- element: a part of the block -->
  <p  class="card__body">…</p>
</article>
<a class="btn btn--primary">…</a> <!-- block + modifier: a variant -->
```

- **Block** — a standalone component: `.card`, `.nav`, `.hero`. Multi-word blocks use a single hyphen (`.card-grid`).
- **`block__element`** — a part that only means something inside its block: `.nav__link`, `.hero__actions`, `.page__body`. Two underscores. Elements don't nest in the name — it's `.card__title`, never `.card__header__title`.
- **`block--modifier`** — a variant of a block (or element): `.btn--primary`, `.btn--ghost`. Two dashes. A modifier is *added alongside* the base class (`class="btn btn--primary"`), never on its own.

Three rules keep it honest:

1. **State lives on attributes, not classes, when a semantic one exists.** Drive styling off `[aria-current]`, `[aria-expanded]`, `[aria-disabled]`, `[data-open]` — one source of truth, no class/ARIA drift. Reserve an `.is-*` class (e.g. `.is-locked`) for purely visual state with no attribute.
2. **IDs are for anchors and JS/ARIA hooks, never for styling.** An id is nearly impossible to override later; style with a class and keep the id for `href="#…"`, `aria-controls`, and `getElementById`.
3. **Utilities are a separate layer**, not BEM: single-purpose, hyphenated, context-free — `.center`, `.no-wrap`, `.max-width`, `.readability-width`, `.unstyled`. Reach for one on markup instead of a one-off rule; anything larger is a component.

Every shipped component (`.btn`, `.card`, `.hero`, `.page`, `.article`, `.nav`, `.footer`, `.cta`) already follows this — read one as a worked example.

## Changelog

Release-by-release notes, including breaking changes and upgrade steps, are in
[CHANGELOG.md](CHANGELOG.md).

## License

MIT

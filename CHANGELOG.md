# Changelog

All notable changes to octet-scss.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). While
the project is pre-1.0, a **minor** bump may carry breaking changes — pin to an
exact version if that matters to you.

## 0.7.1 — 2026-12-12

### Docs

- New recipe, `docs/humans/recipes/grid-overlay.md` ("See the grid"): the
  `?grid` overlay setup, moved out of the borders recipe so it's findable on
  its own, plus how to read it and a table of what usually knocks a page off.
- New recipe, `docs/humans/recipes/grid-media.md`: keeping images and video on
  the grid, with the collapsed-wrapper, subgrid and framework-wrapper gotchas.
- Conventions: a `grid-media` wrapper whose parent shrinks to fit collapses to
  0px; give the parent a width.
- Tap targets are 48px everywhere: the Radix and Tailwind recipes said 44px,
  `vertical-rhythm.md` sized a button at 40px, and the starter theme's example
  control height was `gridx(5)`. Now 48px and `gridx(6)`.
- The README and the starter theme's README say "Octet", not "Octet-SCSS".

## 0.7.0 — 2026-12-09

Body text on the grid, docs split by who reads them, and the two-part
rule for when 4px half-steps are fine.

### Added

- **`grid-media($fit, $max-width, $step)`**, in `abstracts/layout`, next
  to `grid-border`. An image is as tall as its width times its aspect
  ratio, so its height almost never lands on the grid, and every block
  after it drifts. Include it on the wrapper (usually the `<figure>`) and
  set `--media-ratio` (height / width) on the wrapper in the markup. Each
  direct `img` / `video` child gets a height of its width × the ratio,
  rounded up to `$grid-base`; `object-fit` (`contain` by default, or
  `cover`) fills the extra 0–7px. Without `--media-ratio`, the media keeps
  its natural height. `$max-width` caps the width (a phone screenshot) and
  the height follows it.
  The wrapper becomes an inline-size container, which has two side
  effects: it fills its parent's width (a container can't take its width
  from its content, so a shrink-to-fit wrapper would collapse), and it
  can't also be a subgrid (containment switches subgrid off). Give a
  figure that needs subgrid and holds no media `container-type: normal`.
  No change to emitted CSS until you include it.
- **`baseline-overlay` draws bands:** `$style: bands` fills alternating
  `$step`-tall bands instead of thin lines. A block on the grid starts and
  ends on a band edge, which is much easier to see than a 1px line,
  especially on text. `$style: lines` stays the default.

### Changed

- **`baseline-overlay` is green by default**, not pink: easier on the eye
  over most designs. Bands get a lighter tint, since they cover half the
  page. Pass `$color` to choose your own. Development only.
- **Body line-height is on the grid.** `base` set `body { line-height:
  1.6667 }`, which is 26.67px at the 16px default, so every line of body
  copy drifted off the 8px baseline, and every block after a paragraph
  landed between lines. The line-height is now `$body-line-ratio` (1.5),
  rounded up to the next multiple of `$grid-base` with CSS `round()`: 24px
  at 16px. Browsers without `round()` get the plain ratio from a fallback
  declaration. Emitted CSS changes: body text sets tighter, and the `body`
  rule now has two `line-height` declarations:
  `line-height: 1.5; line-height: round(up, 1.5em, 8px);`.
- **New token: `$body-line-ratio`** (`!default`, 1.5). Set it at import
  with `@use "octet-scss/abstracts" with ($body-line-ratio: …)`. Whatever
  you set, the result is rounded up to the grid. It's in the README's token
  table and Theming example.

### Docs

- New `docs/humans/vertical-rhythm.md`: the two-part rule. Boxes that
  stack stay on `$grid-base`; half-steps are for the inside of fixed-height
  components and horizontal values. Strict 8s made small components like badges look
  swollen, and a global 4px base loosened the whole page.
- `docs/ai/conventions.md` gets the same rule in checklist form (under
  section 5), with three done-checklist items, so an AI assistant applies it from the
  start. It also covers two traps the borders recipe didn't: smaller text
  nested in a line, and a small box sitting on a text baseline. Both make a
  line taller than its line-height.
- `docs/humans/recipes/grid-borders.md` now starts with a "Find the boxes"
  step: a search for the border declarations that add height, and which
  matches to skip or convert. The recipe said how to fix a box and how to
  see the grid, but not how to find the boxes, so a project could wire up
  `?grid` and fix nothing.
- The recipe's table gave the third box's position as 160px and 164px,
  which counted 16px of page offset it never mentioned. It now measures
  from the top of the first box: 144px on the grid, 148px with plain
  borders.
- The docs are now organized by who reads them:
  - `docs/humans/` has the reasoning and the how-to:
    `vertical-rhythm.md` and `recipes/` (with its images).
  - `docs/ai/conventions.md` (was `CONVENTIONS.md`) has the rules for AI
    assistants in projects that use Octet, written to be followed
    literally.
  - `AGENTS.md` at the root has the instructions for agents working on
    Octet itself. It follows the AGENTS.md standard, so any agent finds
    it, not just Claude; `CLAUDE.md` is now one line, `@AGENTS.md`.
    Neither file ships in the package.

  Why: people want to know why a rule exists, agents need rules stated
  literally, and the two kept getting mixed in one file. Each rule now
  lives in one place: where a human doc and `docs/ai/conventions.md`
  covered the same rule, the rule stays in the conventions file, and the
  human doc explains why and links to it. `vertical-rhythm.md` and the
  grid-borders, Radix and Tailwind recipes now link to the conventions
  instead of restating them.
  `grid-border`'s compile warning and the header comment in
  `abstracts/layout/_baseline.scss` now give the recipe's new path,
  `docs/humans/recipes/grid-borders.md`.
- Tap targets in `docs/ai/conventions.md` now reach 48px, not 44px. 44px
  is the minimum (Apple's 44pt, WCAG 2.5.5), but it isn't a multiple of 8:
  a stack of 44px links put every other one 4px off the grid, and the
  rule was the source of it. 48px clears the minimum and lands on the
  grid: a 24px line plus `padding-block: gridx(1.5)`.
- `CONVENTIONS.md` stays at the root as a one-line pointer to
  `docs/ai/conventions.md`, so a project whose `CLAUDE.md` or `AGENTS.md`
  says "Follow node_modules/octet-scss/CONVENTIONS.md" still works. Point
  it at the new path when you can.

The docs changes make no change to emitted CSS.

### Upgrading

- Check pages with long runs of body copy: lines are closer together.
  The old 26.67px can't be kept, because it was off the grid. For looser
  text, set `$body-line-ratio` higher; any value above 1.5, up to 2,
  gives 32px at 16px.
- Point your assistant at `node_modules/octet-scss/docs/ai/conventions.md`.
  The old `CONVENTIONS.md` path still works, as a pointer.

## 0.6.2 — 2026-12-09

### Fixed

- `docs/recipes/grid-borders.md` said it was built and tested with Octet
  0.5.1, but `grid-border` and `baseline-overlay` arrived in 0.6.0. The
  tests ran on the 0.6.0 code before release, while the package version
  still read 0.5.1. The recipe now says so.
- The recipe's production-build check (step 3) has now been run on a real
  Vite app: the client build and the SSR prerender output had no
  `show-grid`, and no chunk for `dev.scss`. The recipe no longer says the
  check is untested.
- Step 3 now says to grep the prerender or SSR output folder as well as
  `dist/`. An app that renders on the server writes HTML and CSS there
  too, and the recipe only mentioned `dist/`.

No change to emitted CSS.

## 0.6.1 — 2026-12-08

### Fixed

- `docs/` (recipes) is now included in the published package. The README,
  CONVENTIONS.md, CHANGELOG.md and the comments in
  `abstracts/layout/_baseline.scss` (including `grid-border`'s compile
  warning) all point to `docs/recipes/`, but 0.6.0 left the folder out of
  `files` in package.json, so every one of those links was broken in an
  installed copy. No change to emitted CSS.

### Docs

- `docs/recipes/grid-borders.md` covers every `grid-border` argument, with
  `block`, `inline` and `all` examples, and what to do about each warning.
  The overlay section now loads `baseline-overlay` in development only,
  with a Vite example that keeps `.show-grid` on when something rewrites
  `<html>`'s classes, and a grep to check a production build doesn't ship
  it. The 0.6.0 version used an inline script in the `<head>`, which would
  have gone to production too. No change to emitted CSS.

## 0.6.0 — 2026-12-08

Borders that stay on the grid, an overlay that proves it, and hover styles
that let go after a tap. Plus three new recipes: web fonts without the
jump, Storybook, and keeping borders on the grid.

### Added

- **`grid-border($sides, $width, $style, $color, $padding)`**
  A 1px border adds 1px to the box, and everything below it slips off the
  baseline. This mixin draws the border and takes the same width back out
  of the padding, so the box stays on the grid.
  - Sides: `top`, `bottom`, `block`, `left`, `right`, `inline` or `all`.
  - Pass the unbordered padding as `$padding`. Sass can't see padding set
    somewhere else.
  - No padding to give on a side? You get a compile warning, not a
    negative value.

- **`baseline-overlay($step, $color, $offset, $class)`**
  Draws a line every `$grid-base` (or any `$step`) across the page while
  `<html>` has `.show-grid`. It lives in `abstracts`, so it outputs nothing
  until you include it. The recipe adds `?grid` to the URL with one line
  of script.

Both live in `abstracts/layout/_baseline.scss`. Nothing changes in the CSS
you already ship.

Found by turning the grid on and watching a one-pixel border push a whole
page off the line. It only takes one.

### Fixed

- Buttons (`.btn`, `.btn--primary`, `.btn--ghost`) used a bare `:hover`, so
  on a phone the hover color stuck after a tap until you tapped somewhere
  else. Their hover rules are now inside `hover-only`, the
  `(hover: hover) and (pointer: fine)` query Octet uses everywhere else.
  `.btn--primary:active` still applies on touch. Emitted CSS changes: the
  three `:hover` rules are now wrapped in that media query.
- The default link hover in `base` (`a:hover`, which applies
  `--link-hover`) had the same sticky-tap problem, and is now inside
  `hover-only` too. That was the last bare `:hover` in Octet. Links in the
  starter theme's nav and footer already used `hover-only`, and they still
  override it. Emitted CSS changes: `a:hover` is now wrapped in the media
  query.

### Docs

- New recipe, `docs/recipes/web-fonts.md`: web font flicker (FOUT) without
  the layout shift. Load the font CSS from the HTML head, measure a local
  fallback with a small fontTools script, and put it in the stacks at import
  (possible since 0.5.1). Says where Safari only goes halfway. From the
  author's portfolio. No change to emitted CSS.
- New recipe, `docs/recipes/storybook.md`: Storybook's preview loads the
  app's own entry stylesheet, so stories render on Octet's reset, tokens and
  type instead of bare browser defaults. Covers configuring Octet in one
  forwarding partial (a component's `.scss` that uses `octet-scss/abstracts`
  directly silently gets the defaults), the grid overlay set to 8px, and why
  the viewport tool doesn't exercise `touch-only`. Tested with Storybook 11
  and Vite 8. Listed in the README's recipes. No change to emitted CSS.
- New recipe, `docs/recipes/grid-borders.md`: keeping borders on the grid.
  Measures the drift a plain border causes, then gives two fixes:
  `grid-border` for any box, and `outline` with `outline-offset: -1px` for
  full borders on boxes that can't take focus. The outline fix stays off
  focusable elements because Octet's focus ring is an outline too: one wins
  and either the ring or the border disappears. Shows how to check with
  `baseline-overlay`. No change to emitted CSS.
- `CONVENTIONS.md` has a border rule, in section 3: borders on boxes whose
  height comes from their content use `grid-border`, or an inset outline on
  boxes that can't take focus, never on focusable ones. Without it, people
  and assistants following the checklist would write plain borders and
  drift off the grid. Also added to the done checklist and the "check
  `abstracts` first" list. No change to emitted CSS.

### Upgrading

Nothing breaks. Two things to know:

- On touch screens, `.btn`, `.btn--primary`, `.btn--ghost` and plain links
  no longer show their hover color after a tap. On a mouse or trackpad,
  nothing changes. If your theme restyles one of these hovers with a bare
  `:hover`, it still wins, but it still sticks on touch: wrap it in
  `@include hover-only { … }` to match.
- To keep bordered boxes on the grid, replace `border` + `padding` with
  `@include grid-border($sides, $padding: …)`, passing the padding the box
  had without the border. Build without `--quiet` afterwards, so you see any
  warnings it gives. Details in `docs/recipes/grid-borders.md`.

## 0.5.1 — 2026-12-07

### Fixed

- `$font-family-sans` and `$font-family-serif` couldn't be configured. They're
  now `!default`, so a project can set its own stacks with
  `@use "octet-scss/abstracts" with ($font-family-sans: …, $font-family-serif: …)`,
  like `$grid-base`, `$rem-base`, `$breakpoints` and `$layout-max-width`.
  Without that, Sass rejected the configuration, and a project had to hide
  the variables and define its own. No change to emitted CSS at the default
  stacks.

### Docs

- The README's variable table described `$font-family-sans` and
  `$font-family-serif` as system stacks. They're the author's web fonts
  (`omnes-pro, sans-serif` and `gelica, sans-serif`), now `!default`, so the
  table says that and to set your own at import. No change to emitted CSS.

## 0.5.0 — 2026-11-18

### Added

- `base/headings`: fluid heading sizes for `h1`–`h6`, `.size-h1`–`.size-h6`,
  `.size-hero` and `.smallest-heading`, driven by a `$heading-scale` map you
  can override with `@use "octet-scss/base" with (...)`. List only the levels
  you change. Each `base` partial can also be imported on its own, such as
  `octet-scss/base/reset`.
- `fluid-gutter-value()`, the `clamp()` behind `fluid-gutter()`, as a function.
  Use it where the fluid length isn't a plain property, such as a grid track.
  `fluid-gutter()` now calls it and emits the same CSS as before.
- `.full-width`: a child of `.css-grid-layout` opts out of the main column to
  full bleed, so any section can carry an edge-to-edge background. Before,
  only `.hero` could.

### Changed

- Fluid heading sizes moved from `starter-theme/_typography.scss` into `base`,
  so loading `base` alone now sizes headings. The default values are the same
  as before, and the full build's CSS is unchanged. If you load `base` without
  the starter theme, your headings change from browser-default sizes to the
  fluid scale. To keep the old look, import the `base` partials one by one and
  leave out `base/headings`. Weights and margins stay in the starter theme.

- `.css-grid-layout` side gutters are fluid, 16px to 48px, instead of a fixed
  48px minimum. At a 360px phone the old minimum left a 264px column. The
  emitted `grid-template-columns` changes; nothing else does.

### Docs

- New recipes in `docs/recipes/`: Tailwind v4 with Octet, and Radix Primitives
  with Octet. Each has a "should you use it" section, tested setup steps for
  Vite, and screenshots. Neither changes emitted CSS.
- `CONVENTIONS.md` §3 now says who owns padding. The container owns its inside
  space on all four sides, responsively, and children don't carry padding to
  make the container's insets. Tap-target padding is a separate, fixed thing.
  The space after a container stays `margin-bottom`. The old text allowed
  one-component padding but didn't say whether the container or its child
  should hold it, so a child's `padding-block` looked legal. No change to
  emitted CSS.
- `CONVENTIONS.md` §4 now says a row containing an image or SVG is a flex row
  with `align-items: center`, and the wrapper around the image is
  `display: block`. An `inline-block` wrapper left a baseline gap under a
  header logo, so symmetric padding looked uneven. No change to emitted CSS.
- `CONVENTIONS.md` §3 now names the hero as the one exception to
  `margin-bottom` for space between blocks: the hero takes `padding-top`, in
  its own partial. It's the one place a site consistently needs top padding.
  When a hero follows the header, the header drops its `margin-bottom` so the
  gap below it has one owner. No change to emitted CSS.

## 0.4.3 — 2026-10-13

### Fixed

- `$breakpoints` couldn't be configured. It's now `!default`, so a project
  can set its own scale with `@use "octet-scss/abstracts" with
  ($breakpoints: (…))`, and `scaled-spacing()`, `fluid-font-size()` and
  `from()` / `until()` all follow it. Without that, downstream code was
  writing its own media queries. No change to emitted CSS at the default
  scale.

### Docs

- Documented the configurable variables (`$grid-base`, `$rem-base`,
  `$breakpoints`, `$layout-max-width`) in the README's Theming section, and
  removed two references to a `_config.scss` file that doesn't exist.
  `CONVENTIONS.md` now says to configure the scale at import, to use
  `scaled-spacing()` for responsive spacing, and never to write raw `@media`
  width queries in components (plus a checklist item).

- Tightened the spacing rules, after a downstream project spaced stacked
  form fields with `gap` inside the component's own partial. `CONVENTIONS.md`,
  the README, the spacing file's header and `CLAUDE.md` now say: stacked items
  (sections, cards, form fields, list items) use `margin-bottom` in
  `_theme-spacing.scss`, never `gap`; `gap` is only for side-by-side items
  (grid columns, inline groups); and the one-component exception covers a
  component's own padding only, not the spacing between its children. Added
  a yes/no example and a checklist item. No change to emitted CSS.

## 0.4.2 — 2026-10-10

### Docs

- Documented what `_theme-layout.scss` is for. It was described only as the
  app shell, but it's meant to be the one layout file: page layout plus the
  sizing and alignment that like components share, such as one control
  height for inputs, selects and buttons. The file's header comment, both
  READMEs (a new "Shared layout" section) and `CONVENTIONS.md` (a new Layout
  section and checklist item) now say so, and the setup steps say to keep
  the file when trimming the starter theme. No change to emitted CSS.
- Stated the rule for choosing between the two files: the property decides.
  `margin`, `padding` and `gap` go in `_theme-spacing.scss`; `width` /
  `height`, `grid` / `flex`, alignment and position go in
  `_theme-layout.scss`. One component's styling can span both, on purpose.
  Added to `CONVENTIONS.md` and the README. No change to emitted CSS.

## 0.4.1 — 2026-10-10

### Docs

- Corrected the claim that `transition()` "self-disables" under reduced motion.
  Since 0.4.0 the `prefers-reduced-motion` reset lives in `base`, so a project
  that loads only `abstracts` keeps its transitions for reduced-motion users.
  The README and source comments now say the reset in `base` turns them off.
  The mixin is unchanged: one global reset also covers hand-written
  transitions, animations and smooth scroll, which a per-mixin media query
  would miss. No change to emitted CSS.
- Clarified what `_theme-spacing.scss` is for: all spacing that has to stay
  consistent, meaning block rhythm *and* gutters or insets shared across
  components, applied by selector. Padding unique to one component still
  co-locates with it. The README and the file's header comment now also say
  not to start a second spacing file or a parallel layer of spacing mixins,
  which a downstream project did. No change to emitted CSS.
- Made the starter-theme setup harder to miss. The main README now has a
  "Starting a real project" section listing the five copy-and-customize steps
  from `starter-theme/README.md`, instead of a single pointer sentence. Also
  fixed the Theming paragraph, which read as "copy the starter theme to
  `_brand.scss`" when it meant `_theme-colors.scss`. No change to emitted CSS.
- Added `CONVENTIONS.md`, a terse, literal rulebook for writing styles in a
  project built on octet-scss: file ownership, load order, spacing, units,
  color, naming, and a done checklist. It's written for AI coding assistants
  as much as people, and it ships in the package so a project can point its
  `CLAUDE.md` / `AGENTS.md` at `node_modules/octet-scss/CONVENTIONS.md`. The
  README links to it. No change to emitted CSS.
- Relaxed the spacing rule from "always `margin-bottom`, never `margin-top`"
  to "mostly `margin-bottom`", and dropped the specific exceptions (a caption,
  page content below the header). The direction is a consistency default, not
  a law; edge cases are the developer's call. No change to emitted CSS.

## 0.4.0 — 2026-10-09

Split the framework into four layers: `abstracts` (no CSS), `base`,
`utilities` and `starter-theme`. Until now, `@use "octet-scss/abstracts"` was
both the toolbox and a stylesheet. Loading it to borrow one mixin also wrote
out the reset, the a11y rules, every `:root` color token and about 9.5 KB of
grid classes. Now abstracts is pure Sass: it defines things and outputs
nothing. The CSS comes from layers you choose to load. Code was moved, not
rewritten. The full `octet-scss` build has the same selectors and declarations
as before, though some rules appear in a different order.

### Breaking

- `octet-scss/abstracts` no longer emits any CSS. If you relied on it for the
  reset, focus ring, `.sr-only` / `.skip-link`, reduced-motion or the `:root`
  colors, add `@use "octet-scss/base";` after it.
- The grid classes (`.cols-*`, `.cg-cols-*`, `.cols-auto-fit`,
  `.cg-cols-auto`, `.css-grid-layout`) moved out of `abstracts/layout/_css-grid.scss`
  into `utilities/_grid.scss`. The `display-grid` mixin stays in abstracts.
  Add `@use "octet-scss/utilities";` if you use the classes. Their `%cg-cols-*`
  placeholders moved with them.
- `abstracts/_reset.scss` moved to `base/_reset.scss`. Direct imports of
  `octet-scss/abstracts/reset` need the new path.
- Document essentials moved out of the starter theme into `base/_document.scss`:
  `html` color and background, `html`/`body` min-height, `body` margin,
  font-family and line-height, and `a` color plus hover. A copied starter theme
  that still has these rules will just repeat them, so nothing breaks, but you
  can delete them from your copy.
- `starter-theme/_class-utilities.scss` moved to
  `utilities/_class-utilities.scss`, together with `html.is-locked`.
  `starter-theme/_base-theme.scss` is gone, since all of its rules moved.

### Changed

- The color values in `abstracts/_colors.scss` are now Sass maps (`$primary`,
  `$secondary`, `$tertiary`, `$neutral`, `$semantic-colors`), all `!default`.
  `base/_colors.scss` emits them as the same `:root` custom properties. Runtime
  overrides in `:root` still work as before.
- The a11y rules (`:focus-visible`, `.sr-only`, `.visually-hidden`,
  `.sr-only-focusable`, `.skip-link`, reduced-motion) moved into
  `base/_a11y.scss`. The mixins stay in `abstracts/_a11y.scss`.
- `main.scss` loads the layers in this order: abstracts, base, components,
  starter-theme, sections, pages, utilities. Utilities load last on purpose:
  when a utility class and a component or theme class of the same specificity
  set the same property, the utility wins. So `class="card max-width"` gets the
  `max-width` you asked for.
- Emitted CSS: the selectors, declarations and values are the same. Base
  rules now come before components and the theme in the output, and utility
  rules come after everything else. Before, the grid classes came first and the
  class utilities sat in the middle of the theme. Wherever a utility class and a
  same-specificity class are on the same element, the utility now wins.
  `.unstyled` already beat `.btn`, and the grid classes now beat component
  `display` / `gap` values. The `a` rule is split in two: `color` and hover in
  base, `text-decoration` and `font-weight` in the theme.
- `package.json` `files` now includes `base/` and `utilities/`.

### Docs

- README: added `base` and `utilities` to the import table, and the quick start
  and theming examples now load `base`. A new "Load order" section explains the
  layer order and why utilities go last. A new "Utility classes" table lists
  what `utilities/` provides; the grid classes were not documented before.
  The theming section notes that the color maps can be configured at import.
- `starter-theme/README.md`: the `main.scss` example loads `base` and
  `utilities`, and the file table drops the files that moved.

### Upgrading

Change your entry point to:

```scss
@use "octet-scss/abstracts" as *;
@use "octet-scss/base";
// … components, your theme, your own styles …
@use "octet-scss/utilities";   // last, so utility classes win; if you use them
```

If you copied the starter theme, its `_base-theme.scss` and
`_class-utilities.scss` repeat what's now in `base` and `utilities`. Delete
them, or stop loading `utilities`.

## 0.3.1 — 2026-10-07

First release on npm. The framework is unchanged from 0.3.0. This release
changes how you get it, not what it emits. No change to emitted CSS.

### Changed

- Published as the `octet-scss` npm package. Until now the only ways in were
  cloning the repo or adding it as a git submodule. Submodules pin a commit
  rather than a version and are awkward to update, so they don't suit a shared
  framework. `npm install octet-scss` gives you a versioned dependency.
- `package.json` declares a `"sass"` entry and an `exports` map, so Dart Sass's
  Node package importer resolves `pkg:octet-scss/abstracts` and the other entry
  points. Plain `octet-scss/abstracts` also resolves when `node_modules` is on
  the load path.
- `sass >=1.71.0` is an optional peer dependency. 1.71 is the first release
  with `pkg:` imports. It's optional because load-path users can bring any
  compiler that supports the module system.
- The package ships `abstracts/`, `components/`, `starter-theme/`, the demo
  `sections/` and `pages/`, and `main.scss`. The README logo in `assets/` is
  left out.

### Docs

- README: rewrote the install section for npm. It covers `pkg:` versus the
  load path, with Vite, webpack/Gatsby and CLI setups, and a table of the
  importable entry points. The stated minimum is now Dart Sass 1.71.
- `starter-theme/README.md`: replaced the submodule wording with copying the
  theme out of `node_modules` and repointing its `../abstracts` imports to
  `octet-scss/abstracts`.

### Upgrading

Submodule users can keep the submodule, since nothing in the source moved. To
switch, remove the submodule, then `npm install octet-scss`. Next, point Sass
at `node_modules` (or use `pkg:`), and change imports like
`../octet-scss/abstracts` to `octet-scss/abstracts`.

## 0.3.0 — 2026-10-04

Framework tidy-up: dead code out, two silent bugs
fixed, and the generic SVG helpers moved somewhere consumers can reach them.

### Breaking

- The flexbox grid is gone (see **Removed**). It was documented as unused, and
  `fb-responsive-grid` could never be called at all — it referenced `from()`
  without `@use`-ing the module that defines it, so the first invocation raised
  `Undefined mixin`.
- `elevation()` accepts levels **1–9** only. Out-of-range levels now `@error`
  instead of resolving to `null` on every map and silently emitting an empty
  rule.
- `scaled-spacing()` now `@error`s when the ramp would start negative. The base
  value is `$max - (($breaks - 1) * $step)`, so too many breaks for the
  `$max`/`$step` pair previously emitted invalid CSS. The check is
  property-aware: `gap`, `padding`, sizing, `border-radius` and `font-size`
  error, while negative `margin` and offsets still pass as legitimate overlap.
- The inline-SVG helpers moved modules (see **Changed**).

### Removed

- `abstracts/layout/_css-flexbox-grid.scss`, with the `grid` / `cell` /
  `fb-responsive-grid` mixins, the `grid-gap()` function, the
  `$default-columns` / `$default-gap` variables, and the emitted `.fb-grid`,
  `.fb-cell` and `.fb-cell.spanNof12` classes. Use the CSS grid helpers
  (`display-grid`, `.cg-cols-*`, `.cols-auto-fit`) instead; for a plain wrap
  container, `display: flex; flex-wrap: wrap` is all `.fb-grid` contributed.
  Drops ~61 lines of emitted CSS from every build.
- `elevation()` levels 10–24, across all three shadow maps. Compile-time only;
  no change to emitted CSS.

### Changed

- `str-replace`, `url-encode`, `inline-svg` and `prepare-icon` moved from
  `starter-theme/_icons.scss` to `abstracts/_icons.scss`, and are forwarded
  with the rest of the core. They are generic and emit no CSS, but living in
  the theme layer meant consumers couldn't `@use` them and had to copy the
  file. `starter-theme/_icons.scss` keeps only the arrow SVG and
  `link-arrow-right`. Emitted data-URIs are byte-identical.
- The example theme `starter-theme/_theme-colors.scss` is now generic. It was a
  drifted copy of the author's own olive brand — five of nine tones identical,
  four diverged, link and highlight hexes duplicated outright. Replaced with
  "ember", in a palette unlike the indigo defaults, and restructured to show
  both re-brand routes: swap a whole ramp, or retarget individual semantic
  tokens. Single-notation hex throughout.

### Fixed

- Invalid negative gaps in the column utilities. `.cg-cols-*` asked for a gap
  across 7 breakpoints to reach 32px, putting the ramp's base at `-16px` and
  emitting `gap: -16px` and `gap: -8px` on all 11 blocks — 22 invalid
  declarations that browsers were quietly discarding. Computed gap is unchanged
  at every breakpoint.
- `--link-hover` was never applied. The token was defined, re-pointed by the
  example theme and listed in the README, but no rule read it, so links had no
  hover state. `starter-theme/_typography.scss` now uses it.

### Docs

- Removed the flexbox grid's README entries alongside the module.
- Documented `inline-svg`, `prepare-icon`, `url-encode` and `str-replace` in
  the mixin reference, now that they're part of the core.
- Dropped a `$breakpoints` note crediting a `modular-spacing` mixin that does
  not exist.
- Corrected a `starter-theme/README.md` row citing a `_links.scss` that is not
  in the directory.

### Upgrading

If you worked around the old layering by **copying** the inline-SVG helpers
into your own partial — the only way to get them before this release — that
copy now collides:

```
Error: Two forwarded modules both define a function named str-replace.
```

Delete your copy and take them from `abstracts`. Keep your own icon constants
and treatments; only the four generic functions moved.

Emitted CSS is otherwise unchanged: the elevation trim is compile-time only,
and the gap fix removes invalid declarations without altering any computed
value.

## 0.2.x — 2026-09-21

Tagged `v0.2.x`.

### Changed

- Reduced the neutral ramp to nine tones, down from a larger set that was
  unwieldy to choose from.
- Adopted BEM naming for emitted classes.
- Headline sizing uses the CSS `round()` function so line-height snaps to the
  grid as type scales fluidly, rather than stepping at breakpoints.
- Body text blocks emit `rem`, so reading copy honours the reader's browser
  font-size (WCAG 1.4.4). UI chrome stays in px.

### Fixed

- Removed an orphaned `@use`.

### Docs

- Substantial inline and README documentation passes, plus consolidation and
  cruft removal.

## 0.1.0-beta — 2026-09-18

Initial tagged release.

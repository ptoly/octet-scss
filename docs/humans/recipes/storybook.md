# Recipe: Storybook with Octet

Storybook renders each component on its own, outside your app. Without help, that means outside Octet too: no reset, no color tokens, no body type. This recipe loads the same stylesheet your app loads into Storybook's preview, so a story looks the way the component looks on the page.

This recipe was built and tested with Octet 0.5.1, Storybook 11.0, React 19, and Vite 8.

## Should you use Storybook?

**Good reasons to add it**

- **Components in every state.** A story per state (disabled, loading, long text) is easier to check than finding each one in the app.
- **A living style guide.** Designers and reviewers see Octet's tokens on real components, not in a spreadsheet.
- **Tools that fit Octet.** Storybook's grid overlay can be set to 8px, so you can check a component against the baseline by eye.

**Costs to know about**

- **Another dev server and build.** Storybook has its own config and its own dependencies to keep up to date.
- **Stories show components, not pages.** The space between blocks comes from your theme's `_theme-spacing.scss`, and it spaces blocks on a page. A component alone in a story has no neighbors, so you won't see that rhythm unless a story renders a whole section.
- **Tested with React and Vite only.** Other Storybook frameworks follow the same rules but haven't been tried.

**Skip Storybook if** your site has only a few components. A single test page that renders them all does the same job with no extra tooling.

## Rules

1. **The preview loads your app's stylesheet.** Import the same entry file your app imports. Don't write a second one for Storybook, or the two will drift.
2. **Configure Octet in one file.** If you set Octet's variables with `with (…)`, put that in one partial that forwards `octet-scss/abstracts`, and have every other file use that partial. See the first gotcha.
3. **Check hover on a real touch device or in DevTools.** Storybook's viewport tool changes the width, not the pointer. See the second gotcha.

## What you end up with

- Every story renders on Octet's reset, `:root` color tokens, body type and headings.
- A component's own `.scss` file can `@use` Octet's mixins and functions, and Vite compiles it.
- A grid overlay on the 8px baseline, one click away in the toolbar.

## Setup with Vite (React + TypeScript)

These steps assume a Vite + React project that already uses Octet, as in the [Radix recipe](radix.md). Every path below is relative to the project folder, `my-vite-app`.

### Step 1. Install Storybook

From inside `my-vite-app`, run:

```sh
npm install -D storybook @storybook/react-vite
```

(`npm create storybook@latest` sets up the same thing with an interactive prompt. The steps below were tested with the plain install.)

### Step 2. Configure Octet in one file

Skip this step if you don't set any of Octet's variables.

Create `my-vite-app/src/styles/_octet.scss`:

```scss
// Octet's tokens and mixins, configured once. Every partial uses this file,
// never "octet-scss/abstracts" directly.
@forward "octet-scss/abstracts" with (
  $font-family-sans: (system-ui, sans-serif)
);
```

Put your own settings inside `with (…)`. Any `!default` variable from the README's variable table works here.

### Step 3. Check your entry stylesheet

Your app loads one stylesheet, for example `my-vite-app/src/styles/main.scss`. If you made `_octet.scss` in step 2, it must load before any other Octet module:

```scss
@use "octet";                    // your configured abstracts, first
@use "octet-scss/base";          // reset, a11y, :root colors, document defaults
@use "octet-scss/components";    // optional
@use "octet-scss/utilities";     // last, so utilities win
```

If you copied the starter theme, your entry is the theme's `main.scss` from step 3 of [its quick start](../../../starter-theme/README.md#quick-start). Use that one.

### Step 4. Create `my-vite-app/.storybook/main.ts`

```ts
import type { StorybookConfig } from '@storybook/react-vite'

const config: StorybookConfig = {
  framework: '@storybook/react-vite',
  stories: ['../src/**/*.stories.@(ts|tsx)'],
}

export default config
```

Storybook reads your existing `vite.config.ts`, so Sass needs no extra setup. Vite finds `octet-scss` in `node_modules` on its own, without the `pkg:` prefix.

### Step 5. Create `my-vite-app/.storybook/preview.ts`

```ts
import type { Preview } from '@storybook/react-vite'
import '../src/styles/main.scss'

const preview: Preview = {
  parameters: {
    layout: 'padded',
    backgrounds: {
      // Storybook's grid overlay, on Octet's 8px baseline.
      grid: { cellSize: 8, cellAmount: 1, opacity: 0.4 },
    },
  },
}

export default preview
```

The import line is the rule from above: the preview loads the same file as your app. Change the path if your entry lives somewhere else.

`layout: 'padded'` puts 16px around each story, which lines up with the 8px grid. Use `layout: 'fullscreen'` on a story that renders a whole section or page, so Octet's own gutters do the work.

### Step 6. Write a story

A component with its own styles, `my-vite-app/src/components/Card.scss`:

```scss
@use "../styles/octet" as *;

.card {
  padding: gridx(3);
  border: 1px solid var(--border-default);
  border-radius: $radius-lg;
  background-color: var(--surface-card);

  @include hover-only {
    &:hover { border-color: var(--brand); }
  }
}
```

If you skipped step 2, use `@use "octet-scss/abstracts" as *;` instead.

The component, `my-vite-app/src/components/Card.tsx`:

```tsx
import './Card.scss'

export function Card({ title, children }: { title: string; children: React.ReactNode }) {
  return (
    <article className="card">
      <h3>{title}</h3>
      <p>{children}</p>
    </article>
  )
}
```

Its story, `my-vite-app/src/components/Card.stories.tsx`:

```tsx
import type { Meta, StoryObj } from '@storybook/react-vite'
import { Card } from './Card'

const meta = { component: Card } satisfies Meta<typeof Card>
export default meta

export const Default: StoryObj<typeof meta> = {
  args: { title: 'A card', children: 'Body copy in Octet type, on Octet surfaces.' },
}
```

### Step 7. Add the scripts and run it

In `my-vite-app/package.json`, add two lines to `"scripts"`:

```json
"storybook": "storybook dev -p 6006",
"build-storybook": "storybook build"
```

Then run:

```sh
npm run storybook
```

Open `http://localhost:6006` and pick **Card → Default**. You should see a dark card with 24px padding on a near-black page, with the heading and body copy in your sans stack. If you do, it's working.

To see the 8px grid, click the grid button in the toolbar. It's drawn behind the story, so it shows around a component, not over it.

## Gotchas

### Configure Octet once, or a partial gets the defaults

Vite compiles each `.scss` file a component imports on its own. If `Card.scss` uses `octet-scss/abstracts` directly, it gets Octet's default values, not the ones in your `with (…)`, and Sass doesn't warn you. With the default font stack, `$font-family-sans` comes out as `omnes-pro, sans-serif` instead of your stack.

The fix is step 2: one partial forwards Octet with your settings, and every file uses that partial. This isn't specific to Storybook, but stories are where you notice it, because each one shows a single component.

### The viewport tool doesn't make the pointer a touch

Octet's `hover-only` mixin uses `(hover: hover) and (pointer: fine)`, not a width. Storybook's viewport tool only resizes the preview. At its 320px mobile size, with a mouse, hover styles still apply, and `touch-only` styles don't. To check touch styles, use your browser's device emulation with touch turned on (Chrome DevTools' device toolbar), or open Storybook on a phone.

### Stories don't show block spacing

Octet's reset sets the margins on `p`, `ul`, `ol` and `figure` to zero. Your theme adds spacing back: paragraph margins in its `_typography.scss`, the space between blocks in `_theme-spacing.scss`. A component in a story has nothing above or below it, so what you see is mostly the component's own padding. If spacing between blocks is what you're checking, write a story that renders a whole section with `layout: 'fullscreen'`.

## Troubleshooting

**A story has no Octet styles: white page, browser fonts.** The import in `.storybook/preview.ts` is missing, or its path is wrong. It's relative to the `.storybook` folder.

**Fonts or colors differ between Storybook and the app.** Check that `.storybook/preview.ts` imports the same entry file as your app's `main.tsx`. Then check that every partial uses your `_octet.scss`, not `octet-scss/abstracts` (see the first gotcha).

**`Can't find stylesheet to import`.** Use the plain name, `"octet-scss/abstracts"`. The `pkg:` prefix only works with the Sass command line.

**`This module was already loaded, so it can't be configured using "with"`.** Something loaded `octet-scss/abstracts` before your `_octet.scss`. Make `@use "octet";` the first line of your entry stylesheet.

## Status

Tested with Octet 0.5.1 (installed from the packed tarball), Storybook 11.0 with `@storybook/react-vite`, React 19, and Vite 8: a static build checked in Chrome, and a dev-server smoke test. In Chrome, the story's body used the configured font stack, the card had 24px padding on Octet's surfaces, the grid overlay drew at 8px, and at the 320px viewport `(hover: hover) and (pointer: fine)` still matched. Storybook's docs pages (autodocs), other frameworks, and webpack builds haven't been tried.

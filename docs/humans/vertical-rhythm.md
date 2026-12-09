# Vertical rhythm: the two-part rule

Octet keeps a page on an 8px rhythm. Every block starts on a multiple of 8, so the eye finds the next line without hunting.

Held strictly, 8 is too coarse for small things. A badge with 8px of padding looks swollen. With 4px it looks right, and lands off the grid. Setting `$grid-base` to 4px doesn't solve it either: the whole page loosens to 4, and the rhythm gets harder to see.

So Octet uses two rules: one for the outside of a thing, one for the inside. This page explains why they work. The rules themselves, in checklist form, are in [the conventions](../ai/conventions.md#vertical-rhythm-the-two-part-rule).

## Rule 1: the outside stays on the 8

Anything that stacks has an outside height that's a multiple of `$grid-base`. A block's top is the sum of every height above it, so one height that's off by a few pixels moves everything after it, and the eye feels it before it can say why.

Five kinds of thing add height, and each has its tool: `gridx()` and `scaled-spacing()` for the space between blocks, line-heights on the grid for text (body copy is 16px on 24), `grid-border` for borders ([why borders need it](recipes/grid-borders.md)), a fixed `block-size` for small components (a badge is 24px, a button 40px), and `grid-media` for images and video. An image is as tall as its aspect ratio makes it, so `grid-media` rounds its height up to the grid; you give it the ratio. The [conventions](../ai/conventions.md#vertical-rhythm-the-two-part-rule) list which to use where.

## Rule 2: inside a fixed height, use 4s

Once a component's outside height is fixed on the grid, nothing inside it can move the page. So inside, half-steps are fine: `gridx(0.5)` is 4px, `gridx(1.5)` is 12px.

That's where small things need the finer step: a badge's side padding, the gap between an icon and its label, the inset of a chip. Centering the content with flex means the text's line-height stops mattering too, because the box decides the height.

Material Design draws the same line: [components on an 8dp grid; icons, type and elements within components on a 4dp grid](https://material.io/design/layout/spacing-methods.html).

Side-to-side spacing never moves the baseline, which is why half-steps are allowed in any component's inline padding and gaps.

## Where it breaks: boxes sized by their content

A card or an accordion row has no fixed height. It's as tall as what's inside it, so every line-height and gap inside it adds up to its height.

That's why line-heights inside these boxes stay on the grid. One 28px line in a card puts the card 4px off. Two of them land back on, until the text wraps to three.

It's also why half-steps only work here in pairs. An accordion row with 12px of padding top and bottom centers a 24px title in a 48px row. The text sits 4px off the overlay's lines, but 12 + 12 = 24, so the row lands on the grid however many lines the title wraps to. A single 12px, with nothing to pair it, doesn't. The rule is in [the conventions](../ai/conventions.md#vertical-rhythm-the-two-part-rule).

## Three traps

**1. Smaller text inside a line.** `<p>Source: <small>EPA</small></p>` looks harmless. The `<small>` inherits the paragraph's 24px line-height but centers it on a smaller font, so the two line boxes don't line up, and the line grows to 25px. Putting the size on the block (a class on the `<p>`, so the whole line is 14px on 24) avoids the second line box.

**2. A small box in a line of text.** An inline-block badge sits on the text's baseline and hangs below the line, so the line grows to hold it. Aligning it to the top of the line, at a height no taller than the line, keeps it inside.

**3. Borders.** A 1px border on a box with no fixed height adds 1px to it. See [the recipe](recipes/grid-borders.md).

The fix for each trap is in [the conventions](../ai/conventions.md#vertical-rhythm-the-two-part-rule).

## Check it

Open the page with `?grid` (see [the overlay](recipes/grid-borders.md#checking-it-the-baseline-overlay)). In DevTools, a box that follows the rules has a height that's a multiple of `$grid-base`, and its top sits on a line.

Eight on the outside, four on the inside. The page never knows.

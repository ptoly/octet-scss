# Recipe: Keeping images on the grid

An image is as tall as its width times its shape. A 1920 × 498 photo shown 865px wide is 224.36px tall. That's not a multiple of 8, so the caption under it starts 0.36px off the grid, and so does everything after it. Most images are off by more. Video works the same way.

`grid-media` rounds the height up to the next multiple of `$grid-base`, so the block after the image lands back on the grid. The extra 0 to 7px is filled by `object-fit`: a sliver of background with `contain`, a slight crop with `cover`.

The rule itself is in [the conventions](../../ai/conventions.md#3-spacing) under "Images and video stay on the grid". This recipe explains how, and what to watch for.

Added in Octet 0.7.0.

## Should you do this?

**Do it for** images and video in the flow of a page: figures in an article, a hero image, a screenshot with a caption under it.

**Skip it for** images inside a box with a fixed height (a thumbnail in a 48px row, an avatar in a 40px circle). The box already sets the height. Skip decorative backgrounds too: they don't push anything down.

**Costs to know about**

- **You give it the ratio.** CSS can't read an image's shape before it loads, so you write it into the markup once per image.
- **The wrapper becomes a size container.** That has two side effects, covered under Gotchas: it can't be a subgrid, and it can't take its width from its content.
- **Up to 7px of fill.** With `contain`, a thin band of the wrapper's background shows under the image. On a dark page with a light photo, you may see it.

## Step 1. Include the mixin on the wrapper

The wrapper is the element around the image, usually the `<figure>`:

```scss
@use "octet-scss/abstracts" as *;

figure {
  @include grid-media;
}
```

It applies to the wrapper's direct `img` and `video` children, and to `picture > img`. The options:

```scss
@include grid-media;                       // contain: the whole image shows
@include grid-media($fit: cover);          // fills the box, crops up to 7px
@include grid-media($max-width: 412px);    // a phone screenshot: cap the width, the height follows
```

The full signature is `grid-media($fit: contain, $max-width: null, $step: $grid-base)`.

## Step 2. Give each image its ratio

Set `--media-ratio` on the wrapper, as height / width, from the image file's real pixel size:

```html
<figure style="--media-ratio: 498 / 1920">
  <img src="mural.jpg" alt="…" width="1920" height="498">
  <figcaption>Focus-group synthesis in Mural.</figcaption>
</figure>
```

Without `--media-ratio`, the image keeps its natural height. Nothing breaks; it's just off the grid. That makes it safe to include the mixin on every figure and add ratios one image at a time.

To find the size: your CMS's media library shows it, or open the file and check its dimensions. Use the file's size, not the size it displays at.

## Step 3. Check it

Open the page with `?grid` (see [See the grid](grid-overlay.md)). The block after the image should have its top edge on a line. In DevTools, the image's height should be a multiple of `$grid-base`.

## Gotchas

### The image collapses to nothing

A size container can't take its width from its content. If the wrapper's parent shrinks to fit what's inside it, as a centered flex column does, the parent and the wrapper both end up 0px wide, and the image disappears.

`grid-media` sets `inline-size: 100%` on the wrapper so it fills its parent. That's not enough when the parent is also sized by its content. Give the parent a width:

```scss
// A centered column of blocks, where one block holds only a figure
.page-column > .hero {
  align-self: stretch;
}
```

This happened on the author's portfolio: a case study's hero was an `<article>` holding only a figure, inside a centered flex column. When every figure got `grid-media`, every hero disappeared. Stretching that one article fixed it. Check every template that has a figure on its own.

### No subgrid on the wrapper

Container layout turns subgrid off. If a figure uses `grid-template-rows: subgrid` and holds no image, set `container-type: normal` on it. If it needs both, put the image in an inner wrapper and include `grid-media` there.

### Wrappers your framework adds

Some frameworks wrap images in their own element, so the `img` isn't a direct child of the figure. Gatsby's image component does. Size the framework's wrapper instead; its image already fills it:

```scss
figure {
  @include grid-media;

  > .gatsby-image-wrapper {
    width: 100%;
    height: round(up, 100cqi * var(--media-ratio), $grid-base);
  }
}
```

### Browsers without `round()`

The rounding uses CSS `round()`. A browser without it ignores the height and shows the image at its natural height, off the grid but otherwise fine. Check current support on caniuse.com.

## Status

Used on the author's portfolio (Gatsby 5, Octet 0.7.0) on the Octet case study's figures, checked in Chrome with `?grid`: each image's height came out a multiple of 8 and the caption under it started on a line. The collapsed-hero, subgrid and Gatsby-wrapper gotchas above all came from that site. Video and `picture` follow the same rule but haven't been tested on their own.

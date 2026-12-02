# Lumos Tips & Tricks

A collection of handy snippets and notes for working with Lumos.

---

## Responsive Sizing

Use this `calc()` pattern to scale values across breakpoints using Lumos's responsive tokens. It blends a larger spacing value for large/medium screens and a smaller one for small/xsmall.

```css
calc(
  var(--_spacing---space--7) * max(var(--_responsive---large), var(--_responsive---medium)) +
  var(--_spacing---space--4) * max(var(--_responsive---small), var(--_responsive---xsmall))
)
```

**How it works:** The `--_responsive---*` variables resolve to `1` on their active breakpoint and `0` on all others, so `max(large, medium)` is `1` on large/medium and `0` on small/xsmall — effectively giving you a responsive multiplier without media queries.

### Affecting a Single Breakpoint

Same pattern, but isolating just one breakpoint (`large`) with its own value while everything else (`medium`/`small`/`xsmall`) shares another.

```css
calc(
  var(--_spacing---space--7) * var(--_responsive---large) +
  var(--_spacing---space--4) * max(var(--_responsive---medium), var(--_responsive---small), var(--_responsive---xsmall))
)
```

---

## Breakout Edge Space

Calculates the space between the edge of the viewport and the edge of the max-width container — useful for breakout layouts (elements that need to span past the container to the screen edge, or to that midpoint).

```css
max(var(--site--margin), calc((100vw - var(--site--viewport-max) * 1rem) / 2))
```

**How it works:** `(100vw - viewport-max) / 2` is the gap on one side once the viewport is wider than the container. Below that width the value goes negative, so it's wrapped in `max()` with `--site--margin` to fall back to the standard page margin instead.

---

## Color State Calc

Blends between two theme colors based on an on/off trigger variable — useful for hover or active states without extra classes.

```css
color-mix(
  in srgb,
  var(--_theme---button-primary--background) calc(100% * var(--_trigger---on)),
  var(--_theme---button-primary--background-hover) calc(100% * var(--_trigger---off))
)
```

---

## Responsive Flex Direction

Sets `flex-direction` to `column` at a given breakpoint and stays `row` above it. Apply only the line for the breakpoint you want to collapse at.

```css
flex-direction: var(--column-xsmall, row);
flex-direction: var(--column-small, row);
flex-direction: var(--column-medium, row);
flex-direction: var(--column-large, row);
```

---

## Last Child (Collection List & Non-Collection List)

Targets the last item's inner element whether the items live in a Webflow collection list or are plain sibling elements — one selector that handles both. Useful for things like removing the bottom border on the last item in a list.

```css
.item_wrap:is(.w-dyn-item:last-child > *, :not(.w-dyn-item) > :last-child) > .item_inner {
  border: unset;
}
```

**How it works:** In a collection list, each `.item_wrap` is nested inside its own `.w-dyn-item`, so it's always the only child of that wrapper and a plain `.item_wrap:last-child` would match every item. The first selector instead checks `:last-child` on the `.w-dyn-item` itself and matches the wrap inside it. The second selector covers non-collection use: `.item_wrap` as the last child of any parent that isn't a `.w-dyn-item`. Swap `.item_wrap` for the repeated item wrapper and `.item_inner` for whatever inside it you want to style.

**Caveats:**

- `.item_wrap` must be a **direct child** of `.w-dyn-item`. If something sits between them (e.g. a link block), the second selector matches every item, not just the last.
- Outside a collection list, the wrap must be the very last child of its parent. A trailing sibling (a button, a paragraph) means nothing matches.
- The `>` before `.item_inner` keeps the rule from leaking into nested collection lists. Use a descendant selector only if `.item_inner` isn't a direct child of the wrap.
- Items hidden with `display: none` (e.g. filtering scripts) still count as last child, so the last *visible* item can keep its border. Webflow's conditional visibility removes the element, so it isn't affected.
- **Simpler alternative:** if the wrap doesn't need to be its own element, put the class on the Collection Item itself. Then `.item_wrap:last-child > .item_inner` works for both cases with no `:is()`.

---

## Utility Classes

### Component Element

| Class                                       | Description                                                                 |
| ------------------------------------------- | --------------------------------------------------------------------------- |
| `u-layout-wrapper`                          | Outer wrapper for a layout section                                          |
| `u-layout`                                  | Main layout container                                                       |
| `u-layout-column-1`                         | First column in a layout                                                    |
| `u-layout-column-2`                         | Second column in a layout                                                   |
| `u-grid-wrapper`                            | Outer wrapper for a grid                                                    |
| `u-grid`                                    | Grid container                                                              |
| `u-content-wrapper`                         | Wraps content within a section                                              |
| `u-background-slot`                         | Slot for background elements (images, video, etc.)                          |
| `u-video`                                   | Video element                                                               |
| `u-image-wrapper`                           | Wraps an image element                                                      |
| `u-image`                                   | Image element                                                               |
| `u-iframe-wrapper`                          | Wraps an iframe                                                             |
| `u-iframe`                                  | Iframe element                                                              |
| `u-overlay`                                 | Overlay layer (e.g. for backgrounds or modals)                              |
| `u-eyebrow-{wrapper\|layout\|marker\|text}` | Eyebrow label parts: wrapper, layout, marker, and text                      |
| `u-text`                                    | Generic text element                                                        |
| `u-heading`                                 | Heading element                                                             |
| `u-button-wrapper`                          | Wraps one or more buttons                                                   |
| `u-section`                                 | Top-level section container                                                 |
| `u-section-spacer`                          | Adds spacing between sections                                               |
| `u-container-{small\|full}`                 | Content container — `small` is constrained width, `full` spans edge-to-edge |
| `u-svg`                                     | SVG element                                                                 |
| `u-icon`                                    | Icon element                                                                |
| `u-embed-{css\|js}`                         | Embed slot for custom CSS or JS                                             |

### Color

| Class                                   | Description                                                                                              |
| --------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `u-theme-{inherit\|light\|dark\|brand}` | Sets the color theme context — `inherit` follows parent, `light`/`dark`/`brand` force a specific palette |
| `u-heading-accent`                      | Applies the accent color to a heading                                                                    |

### Typography

| Class                                                                | Description                                                          |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `u-text-style-{display\|h1\|h2\|h3\|h4\|h5\|h6\|large\|main\|small}` | Applies a named type scale style regardless of the HTML element used |
| `u-rich-text`                                                        | Styles a block of rich text / WYSIWYG content                        |
| `u-line-height-{small\|medium\|large\|huge}`                         | Overrides line height with a named token                             |
| `u-letter-spacing-{tight\|normal}`                                   | Overrides letter spacing                                             |
| `u-sr-only`                                                          | Visually hidden but accessible to screen readers                     |
